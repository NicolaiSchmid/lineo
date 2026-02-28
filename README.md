# Lineo

Open-source, API-first funnel builder with immutable versioned schemas, answer-based branching, and multi-tenant administration.

## Why Lineo

Lineo is designed for teams that want funnels/forms as programmable infrastructure:

- Define funnel schemas via API
- Publish to stable URLs (`/{tenant}/{slug}`)
- Update via PATCH while preserving full history
- Route users dynamically based on their answers
- Keep analytics standardized (BYO PostHog)
- Sync qualified leads to Meta

The key model is immutable versioning:

- A funnel slug is stable
- Every update creates a new immutable **frame/version**
- Each version has its own dataset
- Historical submissions always remain tied to the exact version schema used at submission time

---

## Core Product Goals

- **API-first:** all critical operations exposed through oRPC
- **MCP parity:** same core functionality accessible through MCP tools
- **Multi-tenant:** strict tenant isolation and scoped access
- **Immutable versioning:** no in-place schema mutation
- **Branching engine:** answer-based progression through steps
- **BYO analytics:** customer-owned PostHog key, standardized events
- **Outbound lead sync:** Meta lead delivery with mapping/retries

---

## Stack (Planned)

- **App framework:** T3-style TypeScript stack
- **Frontend/Admin:** Next.js + TypeScript
- **API contract:** oRPC
- **Auth (admin):** Convex Auth
- **Database:** Postgres (schema via Prisma/Drizzle)
- **Jobs/queues:** async worker pipeline for integrations and retries
- **MCP server:** tools with scope parity to oRPC endpoints

---

## High-Level Architecture

1. **Admin App**
   - Tenant admins manage funnels, versions, rules, integrations
2. **oRPC API**
   - Create/update/publish funnels, inspect datasets/submissions, configure integrations
3. **Public Runtime**
   - Serves funnel at `/{tenant}/{slug}` using latest published version
4. **Branching Engine**
   - Evaluates rules against answers and resolves next step
5. **Integration Worker**
   - Handles Meta sync delivery, retries, dead-letter queues
6. **MCP Layer**
   - Mirrors oRPC operations for AI/tool-driven workflows

---

## Multi-Tenancy Model

- `tenants`
- `users`
- `memberships` (role-based)
- Tenant-scoped access control on every API and MCP call
- Optional custom domains later; V1 uses `/{tenant}/{slug}` routing

---

## Data Model (V1)

- `funnels`
  - Stable identity per tenant + slug
- `funnel_versions`
  - Immutable schema snapshot + rules + style tokens
- `datasets`
  - 1:1 with `funnel_versions`
- `submissions`
  - Answers and metadata bound to dataset/version
- `submission_events`
  - Progress and interaction events
- `integration_configs`
  - PostHog and Meta credentials/config
- `integration_jobs` / `integration_attempts`
  - Delivery workflow, retries, status
- `oauth_clients`, `oauth_tokens`, `oauth_audits`
  - API security + observability

---

## Versioning Rules

- `POST` create funnel -> creates v1 + dataset v1
- `PATCH` update funnel -> **always** creates a new immutable version + dataset
- Slug remains stable; runtime resolves to latest published version
- Existing submissions remain pinned to the original version/dataset forever

---

## Branching Engine (V1)

### Supported logic

- Comparators: `eq`, `neq`, `lt`, `lte`, `gt`, `gte`, `in`, `contains`, `exists`
- Grouping: `all` (AND), `any` (OR), nested groups
- Action: `nextStepId`
- Deterministic evaluation: first matching rule wins
- Required fallback route

### Example

If salary is below 5, route to step B; otherwise step A.

```json
{
  "rules": [
    {
      "when": { "op": "lt", "field": "salary", "value": 5 },
      "then": { "nextStepId": "step_b" }
    }
  ],
  "fallback": { "nextStepId": "step_a" }
}
```

---

## Theming and Customization (tweakcn-style, generalized)

Lineo will support generalized design tokens, stored with each version:

- Color roles (`bg`, `fg`, `primary`, `accent`, `border`, etc.)
- Typography (font family, scale, line-height)
- Spacing/radius/shadows/motion
- Component-level overrides (buttons, inputs, cards, progress)

Tokens are injected at runtime as CSS variables to produce version-stable rendering.

---

## API Surface (oRPC, V1)

### Admin

- `funnel.create`
- `funnel.update` (immutable new version)
- `funnel.publishVersion`
- `funnel.getBySlug`
- `funnel.listVersions`
- `dataset.list`
- `submission.listByDataset`
- `integration.posthog.configure`
- `integration.meta.configure`

### Public

- `public.resolveFunnel(tenant, slug)`
- `public.submitAnswers(versionId, payload)`

---

## MCP Surface (V1 parity)

- `create_funnel`
- `update_funnel`
- `publish_funnel`
- `resolve_funnel`
- `simulate_branching`
- `list_datasets`
- `query_submissions`
- `configure_posthog`
- `configure_meta_sync`

Same authorization scopes as oRPC to prevent policy drift.

---

## Auth and OAuth Strategy

### Main administration auth

- Convex Auth for users in Lineo admin

### Protected API access

OAuth with Dynamic Client Registration:

- `client_credentials` for machine-to-machine
- `authorization_code + PKCE` for user-delegated clients

Planned scopes:

- `funnels:read`
- `funnels:write`
- `submissions:read`
- `integrations:write`
- `mcp:invoke`

---

## PostHog Integration (BYO, Client-Side)

Customers bring their own PostHog project key and host.

Lineo frontend emits standardized events while preserving customer-side features like session recording/autocapture.

### Standard event taxonomy

- `funnel_viewed`
- `step_viewed`
- `answer_changed`
- `branch_taken`
- `submission_started`
- `submission_completed`
- `submission_abandoned`
- `validation_error`

### Event properties

- `tenant_slug`
- `funnel_slug`
- `version_id`
- `step_id`
- timing/progression metadata
- branch metadata

Privacy defaults: avoid sending raw PII in analytics event properties unless explicitly mapped.

---

## Meta Lead Sync (Outbound, V1)

- Per-tenant connector setup
- Field mapping from submission schema to Meta fields
- Async delivery pipeline
- Idempotency per submission/connector
- Retry + dead-letter strategy
- Admin replay/inspection for failed syncs

---

## EU-First Data Controls

- EU-region storage by default
- Retention policy controls per tenant
- Data export/delete workflows
- Audit logs for auth and integration operations
- Encrypted transport + encrypted at rest

---

## Delivery Phases

### Phase 0 - Specifications

- Funnel schema contract
- Branching JSON DSL
- Event taxonomy
- OAuth scope model

### Phase 1 - Foundation

- Multi-tenancy
- Convex Auth
- RBAC and tenant isolation

### Phase 2 - Funnel Runtime

- Funnel + version + dataset model
- Public runtime rendering at `/{tenant}/{slug}`
- Submission persistence

### Phase 3 - Branching

- Rule evaluation engine
- Trace/debug metadata
- Publish flow hardening

### Phase 4 - API Security + MCP

- OAuth DCR
- Token scopes and audits
- MCP/oRPC parity

### Phase 5 - Analytics

- Client-side BYO PostHog
- Standardized event SDK/contract

### Phase 6 - Meta Sync

- Outbound connector
- Retries, DLQ, replay UX

### Phase 7 - Hardening

- Compliance controls
- Load/perf testing
- OSS docs/examples/templates

---

## Open Questions Before Build

- Should V1 branching include only `nextStepId`, or also terminal actions (e.g. early success/reject/end)?
- Should V1 include custom domains or defer to post-V1?
- Which starter templates should ship in OSS (lead-gen, qualification, onboarding, application)?

---

## License (Planned)

TBD (likely MIT or Apache-2.0 for open-source adoption).
