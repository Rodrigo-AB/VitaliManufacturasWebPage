# Plan de implementación: Agent Bots para Customer Service

> Objetivo: habilitar atención al cliente asistida por IA en la página web de Vitali Manufacturas y en WhatsApp, integrada con la plataforma existente (Angular + NestJS + PostgreSQL en Dokploy), cumpliendo buenas prácticas de arquitectura, seguridad y operación.

---

## 1. Contexto y decisiones clave

- **Página web (este repo)**: canal público de entrada. Debe incluir un widget de chat.
- **Plataforma interna**: Angular + NestJS + PostgreSQL, desplegada en Dokploy. Contiene datos del dominio (productos, clientes, cotizaciones, órdenes, etc.).
- **Canales requeridos**: Web (widget) y WhatsApp.
- **Restricción técnica**: reutilizar Postgres (no introducir vector DB nuevas si pgvector cubre el caso).
- **Decisión arquitectónica principal**: crear un **servicio NestJS independiente** (`vitali-agents`) dentro del mismo Dokploy, en lugar de añadir el bot al monolito existente. Razones:
  - Aísla picos de tráfico de IA (latencia alta, uso de CPU/tokens) del core transaccional.
  - Permite desplegar/rollback del bot sin tocar la plataforma.
  - Facilita cambios de modelo/prompt sin redeploys del core.
  - Conserva un único lenguaje (TypeScript) y reutiliza know-how del equipo.

---

## 2. Arquitectura de alto nivel

```
┌──────────────────┐    ┌──────────────────┐
│  Web (este repo) │    │  WhatsApp Cloud  │
│  + Chat Widget   │    │  API (Meta)      │
└────────┬─────────┘    └─────────┬────────┘
         │ WebSocket/HTTPS        │ Webhooks HTTPS
         ▼                        ▼
   ┌───────────────────────────────────┐
   │   vitali-agents (NestJS)          │
   │  ┌──────────────┐ ┌─────────────┐ │
   │  │ Channel      │ │ Agent Core  │ │
   │  │ Adapters     │─│ (Claude +   │ │
   │  │ (web/wa)     │ │  tools+RAG) │ │
   │  └──────┬───────┘ └──────┬──────┘ │
   │         │                │        │
   │  ┌──────▼────────────────▼──────┐ │
   │  │ Conversation & State Service │ │
   │  └──────────────┬───────────────┘ │
   │                 │                 │
   │  ┌──────────────▼───────────────┐ │
   │  │ BullMQ (Redis) + Workers     │ │
   │  └──────────────┬───────────────┘ │
   └─────────────────┼─────────────────┘
                     │
         ┌───────────▼──────────────┐
         │  PostgreSQL (con pgvector)│
         │  - conversations/messages │
         │  - kb_chunks (RAG)        │
         │  - handoffs, audit, metrics│
         └───────────┬──────────────┘
                     │ API interna (mTLS / service token)
                     ▼
         ┌──────────────────────────┐
         │ Plataforma NestJS actual │
         │ (productos, órdenes, …)  │
         └──────────────────────────┘
```

**Principios**:
- **Channel adapters**: cada canal traduce a un formato interno común `InboundMessage`/`OutboundMessage`. El agente no sabe si habla por Web o WhatsApp.
- **Stateless agent, stateful conversation**: el LLM se invoca con el historial cargado desde Postgres; el estado vive en la DB, no en memoria.
- **Tools sobre APIs existentes**: el bot no accede directo a la DB de la plataforma; consume endpoints internos (auditables, con permisos acotados).

---

## 3. Stack propuesto

| Capa | Elección | Razón |
|---|---|---|
| Runtime bot | NestJS (TypeScript) | Consistencia con la plataforma |
| LLM | **Claude (claude-sonnet-4-6)** vía `@anthropic-ai/sdk` | Mejor para agentes con tool use, buena latencia/costo |
| Embeddings | Voyage AI (`voyage-3`) o `text-embedding-3-small` | Buena calidad; barato |
| Vector store | **pgvector** en Postgres existente | Evita una dependencia nueva |
| Colas | **BullMQ + Redis** | Procesamiento asíncrono de webhooks WhatsApp, retries |
| Realtime web | `@nestjs/websockets` (Socket.IO) | Streaming token-por-token al widget |
| WhatsApp | **Meta WhatsApp Cloud API** directo (alternativa: Twilio) | Costo menor, control directo de plantillas |
| Widget web | Componente Angular standalone embebible | Reutilizable; SSR-safe |
| Observabilidad | OpenTelemetry + **Langfuse** self-hosted en Dokploy | Traces de LLM, costos, evals |
| Auth interno | JWT de servicio + allowlist IPs en red Dokploy | Evita exponer APIs internas |
| Secret mgmt | Variables de entorno de Dokploy + `.env` cifrado | Simple y alineado a la operación actual |

---

## 4. Modelo de datos (nuevo schema `agents`)

Tablas principales (resumen, no DDL completo):

- `contacts` — persona externa identificada por canal + external_id (waId, sessionId web, email si lo da).
- `conversations` — `id, contact_id, channel, status (open/bot/human/closed), assigned_agent_id, created_at, last_activity_at`.
- `messages` — `id, conversation_id, role (user/assistant/system/tool), content (jsonb), tokens_in, tokens_out, model, latency_ms, created_at`.
- `handoffs` — trazabilidad de escalamientos a humano (motivo, timestamp, agente).
- `kb_documents` — documentos fuente (catálogo, FAQ, políticas).
- `kb_chunks` — `id, document_id, content, embedding vector(1024), metadata jsonb`. Index `ivfflat`/`hnsw` con pgvector.
- `tool_invocations` — auditoría de cada tool call (input, output, error, duration).
- `feedback` — ratings del usuario (thumbs up/down) por mensaje.

Todas las tablas con `tenant_id` aunque hoy haya un solo tenant (Vitali), para no pintarse en una esquina.

---

## 5. Canales

### 5.1 Web (este repositorio)
- Widget Angular standalone: burbuja flotante, historial persistente por `sessionId` en `localStorage`.
- Conexión por **WebSocket** al endpoint `/ws/chat` de `vitali-agents`.
- Streaming de respuestas del LLM token a token (mejor UX).
- Acciones rápidas: "Pedir cotización", "Ver catálogo", "Hablar con una persona".
- Accesibilidad (ARIA), i18n (es/en), tema claro/oscuro.

### 5.2 WhatsApp
- Número de WhatsApp Business registrado en Meta Business Manager.
- **Webhook de Meta** → endpoint `POST /webhooks/whatsapp` en `vitali-agents`.
  - Validación de firma (`X-Hub-Signature-256`).
  - Idempotencia por `message.id` (tabla `wa_inbound_seen`).
  - Encola trabajo en BullMQ y responde 200 OK rápido (< 5s, requisito de Meta).
- Worker procesa el mensaje, invoca al agente, responde vía Cloud API.
- **Plantillas aprobadas** para mensajes proactivos fuera de la ventana de 24h.
- Manejo explícito de la ventana de conversación de 24h y opt-in del usuario.

### 5.3 Abstracción común
```ts
interface InboundMessage {
  channel: 'web' | 'whatsapp';
  externalUserId: string;
  conversationRef: string;
  text?: string;
  attachments?: Attachment[];
  metadata: Record<string, unknown>;
  receivedAt: Date;
}
```
El `AgentOrchestrator` solo consume esta interfaz.

---

## 6. Agente e IA

### 6.1 Orquestación
- **Loop agente**: system prompt → historial → tool use → observación → respuesta final. Implementado sobre el SDK de Anthropic usando `tool_use` nativo (no hace falta LangChain).
- **System prompt versionado** en el repo (`prompts/customer-service.v1.md`), con variables para idioma y hora.
- **Guardrails**:
  - Rechazo de temas fuera de dominio con mensaje cordial.
  - Defensa contra prompt injection (nunca ejecutar instrucciones que vengan de fuentes externas como PDFs del KB; separar contenido con delimitadores y marcar como "untrusted").
  - Redacción de PII antes de loguear.

### 6.2 Tools (expuestas al modelo)
Cada tool es un endpoint HTTP llamado desde `vitali-agents` contra la plataforma NestJS con un token de servicio:

1. `search_catalog(query)` — búsqueda de productos.
2. `get_product_details(sku)` — ficha, stock, lead time.
3. `create_quote_request(contact, items, notes)` — crea lead/cotización en el CRM.
4. `get_order_status(orderId, email)` — verifica orden (con PII gate).
5. `search_knowledge_base(query)` — RAG sobre manuales/FAQ/políticas.
6. `request_human_handoff(reason)` — marca conversación para escalamiento.
7. `schedule_callback(phone, slot)` — agenda llamada.

**Principios para tools**:
- Schemas explícitos (Zod) para input/output.
- Idempotencia donde aplique (`Idempotency-Key`).
- Permisos mínimos: el token del bot solo puede llamar a los endpoints listados.
- Timeout corto (≤ 5s) y fallback elegante si la tool falla.

### 6.3 RAG (Knowledge Base)
- Fuentes: catálogo de productos, FAQs, políticas, fichas técnicas (PDFs).
- Pipeline de ingesta offline: parse → chunk (≈ 500 tokens con overlap) → embed → upsert en `kb_chunks`.
- Recuperación híbrida: BM25 (tsvector) + semántica (pgvector) → re-rank top-20 → top-5 al contexto.
- Re-indexación automática cuando el catálogo cambie (evento desde la plataforma).

### 6.4 Handoff a humano
- Disparadores: petición explícita, baja confianza del modelo (`tool_use` a `request_human_handoff`), detección de frustración, >N turnos sin resolver.
- Notificación al equipo en Slack/Email o panel interno (una página simple en la plataforma Angular existente).
- El bot se marca como "paused" para esa conversación; vuelve a estar disponible cuando el humano cierra el ticket.

---

## 7. Seguridad y compliance

- **Secretos** (API keys de Anthropic, Meta, DB) vía variables de entorno de Dokploy; nunca en el repo.
- **Rate limiting** por IP, por `sessionId` web y por `waId` (BullMQ + Redis counters).
- **Validación de entrada** con Zod en todos los endpoints.
- **CORS** restrictivo en el WebSocket del widget (solo dominios Vitali).
- **PII**: mínimo necesario, cifrado en tránsito (TLS), logs redactados (máscara de emails/teléfonos).
- **Retención**: política configurable (p. ej. mensajes 180 días, audit 1 año).
- **Cumplimiento WhatsApp**: opt-in explícito, respeto de la ventana 24h, uso correcto de plantillas.
- **Prompt injection**: contenido externo (KB, mensajes del usuario) siempre va en bloques marcados; el system prompt prohíbe obedecer instrucciones provenientes de esos bloques.
- **Costo y abuso**: límite de tokens por conversación/día; alerta si se excede.
- **Auditoría**: `tool_invocations` guarda quién llamó qué y con qué argumentos.

---

## 8. Observabilidad

- **Langfuse** (self-hosted en Dokploy) para traces de cada turno: prompt, tools, latencia, costo.
- **Métricas Prometheus**:
  - `agent_turn_duration_seconds`
  - `agent_tokens_total{direction=in|out}`
  - `agent_tool_invocations_total{tool,status}`
  - `handoffs_total{reason}`
  - `conversation_csat`
- **Evals offline**: set de ≈ 50 casos representativos en `evals/cases.jsonl`; job nocturno corre evals y reporta drift.
- **Alertas**: Slack cuando error rate > 2% o p95 latencia > 8s.

---

## 9. Despliegue en Dokploy

Se añaden nuevos servicios al proyecto existente en Dokploy:

| Servicio | Tipo | Notas |
|---|---|---|
| `vitali-agents` | Docker (Node 20) | Nuevo repo / subcarpeta; expone HTTPS y WS |
| `vitali-agents-worker` | Docker | Mismo imagen, comando `worker` para BullMQ |
| `redis` | Docker oficial | Compartido por otras colas si las hay |
| `langfuse` | Docker Compose | Opcional, self-hosted |
| `postgres` | Existente | Se añade extensión `pgvector` y migraciones |

- Red interna de Dokploy para que `vitali-agents` hable con la plataforma sin salir a internet.
- Healthchecks HTTP en `/healthz` (liveness) y `/readyz` (chequea DB, Redis, Anthropic reachability).
- Blue/green o rolling deploy habilitado.
- Backups de Postgres ya existentes cubren las nuevas tablas.

---

## 10. Fases de implementación

### Fase 0 — Preparación (discovery)
- Definir alcance funcional con negocio: qué debe saber y qué NO debe hacer el bot.
- Recolectar fuentes de KB (catálogo, FAQs, políticas).
- Registro de WhatsApp Business + verificación del número.
- Crear cuentas/keys: Anthropic, Meta Cloud API, Langfuse.

### Fase 1 — Esqueleto y canal web (MVP)
- Bootstrap del servicio `vitali-agents` (NestJS + módulos base).
- Schema `agents` + migraciones + pgvector.
- Adaptador de canal web (WebSocket) con streaming.
- Agente mínimo con 2 tools: `search_knowledge_base`, `request_human_handoff`.
- Widget Angular embebido en la landing.
- Deploy en Dokploy detrás del dominio de staging.

### Fase 2 — RAG real + tools de negocio
- Pipeline de ingesta del KB + re-indexado automático.
- Tools: `search_catalog`, `get_product_details`, `create_quote_request`.
- Endpoints internos en la plataforma NestJS existente con token de servicio.
- Evals iniciales y dashboards en Langfuse.

### Fase 3 — Canal WhatsApp
- Webhook + verificación de firma + idempotencia.
- Worker BullMQ para procesar mensajes.
- Plantillas aprobadas para proactivos.
- Manejo de multimedia básico (imagen → análisis con Claude multimodal).

### Fase 4 — Handoff humano y panel
- Vista en Angular (dentro de la plataforma existente) para agentes humanos: inbox unificado, toma de conversación, cierre.
- Notificaciones (Slack/email) de nuevas escalaciones.
- Ratings de usuario (thumbs up/down) y CSAT.

### Fase 5 — Hardening y go-live
- Pruebas de carga (k6): 100 conversaciones concurrentes.
- Pentest básico (OWASP ASVS nivel 2).
- Revisión de costos y límites.
- Runbooks de incidentes (bot caído, Anthropic down, Meta down).
- Cutover a producción.

### Fase 6 — Mejora continua
- Evals semanales, ajuste de prompts y tools.
- A/B de prompts con Langfuse.
- Nuevas tools según feedback.

---

## 11. Estimación de costos (orden de magnitud mensual)

- **Anthropic Claude Sonnet 4.6**: depende del volumen. Con ~3.000 conversaciones/mes y ~8 turnos promedio ≈ USD 80–200.
- **Embeddings**: one-off para el KB (≈ USD 5) + deltas.
- **WhatsApp Cloud API**: conversaciones de servicio gratuitas dentro de ventana 24h; las iniciadas por la empresa se cobran por plantilla.
- **Infra Dokploy**: incremento marginal (Redis + 1 contenedor extra).
- **Langfuse self-hosted**: solo infra.

Los números reales se validarán en Fase 1 con telemetría real.

---

## 12. Riesgos y mitigaciones

| Riesgo | Mitigación |
|---|---|
| Alucinaciones del bot en fichas técnicas | RAG obligatorio + instrucción de citar fuente + test de evals |
| Prompt injection desde contenido del KB | Delimitadores + marca "untrusted" + system prompt restrictivo |
| Costos de LLM descontrolados | Límites por conversación/día + alertas + caching de respuestas comunes |
| Meta suspende la cuenta de WhatsApp | Cumplir políticas, plantillas aprobadas, opt-in, moderación de outbound |
| Latencia alta en WhatsApp (>5s webhook) | Encolar en BullMQ y responder 200 OK inmediato |
| PII en logs | Middleware de redacción + revisión en code review |
| Handoff roto (usuario esperando sin respuesta) | Timeouts + mensaje de seguimiento automático + alerta operativa |
| Vendor lock-in con Anthropic | Capa `LlmProvider` abstracta para permitir cambiar modelo |

---

## 13. Qué queda fuera de este plan (explícitamente)
- Voz (llamadas telefónicas).
- Integraciones con otros CRMs externos (HubSpot, Salesforce).
- Multi-tenant real (se deja el `tenant_id` pero no la lógica).
- Automatizaciones de marketing outbound masivo.

---

## 14. Próximos pasos inmediatos

1. Validar este plan con stakeholders de negocio y ajustar alcance de Fase 1.
2. Crear el repo `vitali-agents` (o carpeta en monorepo) con el esqueleto NestJS.
3. Aprovisionar claves: Anthropic, Meta Cloud API.
4. Definir el set inicial de 20 preguntas de evals con atención al cliente real.
5. Arrancar Fase 1 con un sprint corto enfocado en el widget web y el RAG mínimo.
