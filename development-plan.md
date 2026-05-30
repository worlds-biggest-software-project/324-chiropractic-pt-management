# Chiropractic/PT Management — Phased Development Plan

> Project: 324-chiropractic-pt-management · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the three `data-model-suggestion-*.md` files. The database design adopts **Data Model Suggestion 1 (Entity-Centric Normalized Relational)** as the canonical schema, because the clinical→billing pipeline (encounter → procedures → claim → ERA) demands database-enforced referential integrity and structured outcome/procedure rows for MIPS and payer reporting. It selectively borrows JSONB columns from **Suggestion 2** for variable clinical content (SOAP section bodies, outcome instrument responses, EDI raw payloads) where structure varies by discipline or instrument. The immutable `audit_log` concept from **Suggestion 3** is incorporated as an append-only HIPAA audit trail rather than full event sourcing, keeping the operational model simpler while satisfying the audit requirement.

---

## Core Requirements Summary

- **What it does**: An AI-native, open-source, multi-tenant practice management platform for chiropractic and physical therapy clinics, covering scheduling, SOAP/clinical documentation (with AI scribe), insurance billing (X12 837P/835), outcome measures, home exercise programs, and a public REST + FHIR R4 API.
- **Users**: Solo chiropractors, multi-provider chiro clinics, outpatient PT clinics, multi-discipline wellness centres, hospital-employed PT departments. Roles: clinician, front desk, billing, admin, plus patient (portal).
- **Key differentiators**: Open foundation with a first-class public API (most incumbents have none); AI-first documentation, real-time CPT/ICD-10 compliance checking *before* submission, predictive non-adherence detection, automated prior-auth rationale drafting; native HL7 FHIR R4 export (a gap in chiro-specific EHRs).
- **MVP scope** (features.md "Must-have"): scheduling + reminders + online booking; SOAP documentation with chiro/PT templates; AI scribe (post-encounter voice→SOAP); insurance billing with clearinghouse submission + claim scrubbing; patient portal (intake, consent, messaging); HIPAA-compliant infra with RBAC.
- **v1.1 scope** ("Should-have"): outcome measures (NDI/ODI/PROMIS/DASH) with benchmarking; HEP delivery with video + adherence; prior-auth automation with AI rationale; real-time coding compliance assistant; MIPS/QPP export; public REST API + OpenAPI 3.1.
- **Backlog** ("Nice-to-have"): telehealth (1:1 + group); predictive non-adherence + outreach; HL7 FHIR R4 export; AI scheduling optimisation; multi-location analytics; supplement protocols.
- **Deployment**: HIPAA-compliant cloud (single-clinic SaaS) and self-hosted, both via Docker. Multi-tenant by `practice_id`.
- **Integration surface**: clearinghouse (X12 837P/835/270-271/278) via an adapter; LLM provider (AI scribe, coding, rationale); SMS/email (reminders); payment processor (Stripe); object storage (documents, exercise video); FHIR R4 export.

**Standards the build must implement** (from `standards.md`): HIPAA (encryption at rest/in transit, RBAC, audit logging), TLS 1.3, OAuth 2.0 + OIDC, ICD-10-CM, CPT/HCPCS (AMA-licensed — see IP note), ANSI X12 837P/835/270-271/278, HL7 FHIR R4 + SMART on FHIR, USCDI v3 export, ACA/FCLB SOAP structure, Medicare LCD validation, MIPS/QPP export, PROMIS/NDI/ODI/DASH instruments, 21st Century Cures Act information-blocking (FHIR export).

> **CPT licensing note**: CPT code *descriptors* are AMA-copyrighted and require a commercial licence. The platform stores and references CPT *code numbers* and accepts descriptors loaded by the licensee; it ships with placeholder/empty descriptor data and a loader, never embedding AMA descriptor text in the repository. This is enforced in Phase 4.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Language | TypeScript (Node 22 LTS) | API + web UI + integrations are the bulk of the work; one language across server, FHIR mappers, and a React portal reduces context switching. Strong typing matters for X12/FHIR wire formats and clinical safety. |
| Runtime/API framework | NestJS 10 (Express adapter) | Modular DI structure maps cleanly to bounded contexts (scheduling, clinical, billing, outcomes, HEP). First-class OpenAPI 3.1 generation via `@nestjs/swagger`, guards for RBAC, and interceptors for audit logging — all required here. |
| Database | PostgreSQL 16 | The normalized schema (Suggestion 1) needs relational integrity, partial indexes, partitioned audit log, and `JSONB` + `GIN` for variable clinical content. Postgres provides all of this; row-level multi-tenancy via `practice_id`. |
| ORM / migrations | Prisma 5 + raw SQL migrations for partitioning/RLS | Prisma gives typed query access and generated types; partition tables, `GIN` indexes, and check constraints that Prisma cannot express are applied via `prisma migrate`'s SQL files. |
| Task queue | BullMQ on Redis 7 | Async workloads: AI scribe transcription, claim scrubbing + EDI submission, reminder sending, ERA polling, adherence scoring. BullMQ gives retries, scheduled/repeatable jobs (reminders, recall), and dead-letter handling. |
| Cache / sessions | Redis 7 | Shared with BullMQ; caches eligibility responses and rate-limit counters. |
| AI / LLM | Provider-abstracted `LlmClient` interface; default Anthropic Claude (messages API) | All AI features (scribe, coding compliance, prior-auth rationale, adherence narrative) go through one interface so providers are swappable and self-hosters can point at a local model. Structured output enforced via JSON schema + validation. |
| Speech-to-text | Pluggable `TranscriptionClient`; default Deepgram, with a local Whisper option for self-host | Scribe needs audio→text before LLM structuring; abstraction keeps PHI-handling flexible and self-host-capable. |
| Frontend | React 18 + Vite + TanStack Query + Tailwind + shadcn/ui | Two SPAs (clinician/admin console and patient portal) consuming the same REST API. shadcn/Tailwind for fast, accessible clinical UI. TanStack Query for server-state caching. |
| Auth | OAuth 2.0 + OIDC via a self-hostable IdP (Keycloak) for staff; JWT access tokens; SMART on FHIR app-launch for third-party FHIR access | SMART on FHIR is mandated for patient API access; Keycloak provides OIDC, SSO, and is self-hostable for HIPAA control. |
| Payments | Stripe (cards + terminal) behind a `PaymentGateway` interface | Transparent pricing, terminal SDK for in-office, swappable for self-host. |
| SMS / email | Twilio (SMS) + Postmark/SES (email) behind a `Notifier` interface | Reminders, portal invites, secure-message notifications. |
| Object storage | S3-compatible (AWS S3 / MinIO for self-host) behind a `BlobStore` interface | Document imaging, consent PDFs, exercise videos, audio uploads. Server-side encryption for PHI. |
| EDI | `node-x12` for X12 parse/serialize, wrapped in `ClearinghouseAdapter` | 837P/835/270-271/278 generation and parsing; adapter isolates clearinghouse-specific quirks (TriZetto/Change-style). |
| FHIR | `@medplum/fhirtypes` types + custom resource mappers | Map internal entities → FHIR R4 (Patient, Practitioner, Encounter, Condition, Procedure, Observation, CarePlan, Appointment). |
| Testing | Vitest (unit + integration) + Supertest (HTTP) + Playwright (E2E web) + Testcontainers (Postgres/Redis) | Vitest is fast and TS-native; Testcontainers spins real Postgres/Redis for integration; Playwright covers portal/console flows. |
| Code quality | ESLint (typescript-eslint) + Prettier + `tsc --noEmit` strict | Standard TS toolchain; `strict: true` for clinical-safety typing. |
| Package manager / monorepo | pnpm workspaces + Turborepo | Monorepo: `apps/api`, `apps/console`, `apps/portal`, `packages/*` (shared types, fhir, edi, ai). pnpm for efficient installs; Turborepo for task caching. |
| Containerisation | Docker + docker-compose (dev) | Self-host parity; compose brings up api, postgres, redis, keycloak, minio, mailhog for local dev. |
| Observability | pino structured logs + OpenTelemetry traces | Audit-grade structured logging (no PHI in logs); traces across queue jobs and EDI calls. |

### Project Structure

```
chiropractic-pt-management/
├── package.json                      # pnpm workspace root
├── pnpm-workspace.yaml
├── turbo.json
├── docker-compose.yml                # api, postgres, redis, keycloak, minio, mailhog
├── Dockerfile                        # multi-stage build for apps/api
├── .env.example
├── tsconfig.base.json
├── apps/
│   ├── api/                          # NestJS application
│   │   ├── src/
│   │   │   ├── main.ts               # bootstrap, OpenAPI, TLS, helmet
│   │   │   ├── app.module.ts
│   │   │   ├── common/               # guards, interceptors, filters, decorators
│   │   │   │   ├── auth/             # JwtAuthGuard, RolesGuard, @Roles, @CurrentUser
│   │   │   │   ├── tenancy/          # PracticeContext, TenantGuard
│   │   │   │   ├── audit/            # AuditInterceptor → audit_log
│   │   │   │   └── errors/          # exception filters, problem+json
│   │   │   ├── modules/
│   │   │   │   ├── practices/
│   │   │   │   ├── providers/
│   │   │   │   ├── patients/
│   │   │   │   ├── insurance/
│   │   │   │   ├── scheduling/
│   │   │   │   ├── encounters/       # SOAP, diagnoses
│   │   │   │   ├── treatment-plans/
│   │   │   │   ├── procedures/
│   │   │   │   ├── billing/          # claims, claim-lines, EDI, ERA
│   │   │   │   ├── payments/
│   │   │   │   ├── outcomes/
│   │   │   │   ├── hep/              # exercises, programs, adherence
│   │   │   │   ├── ai/              # scribe, coding, prior-auth, adherence
│   │   │   │   ├── portal/           # patient-facing endpoints
│   │   │   │   ├── fhir/             # FHIR R4 read/export endpoints
│   │   │   │   ├── reporting/        # MIPS/QPP, analytics
│   │   │   │   └── notifications/
│   │   │   ├── queue/                # BullMQ processors
│   │   │   ├── integrations/         # external clients (impl of interfaces)
│   │   │   │   ├── llm/
│   │   │   │   ├── transcription/
│   │   │   │   ├── clearinghouse/
│   │   │   │   ├── payments/
│   │   │   │   ├── notifier/
│   │   │   │   └── blob/
│   │   │   └── prisma/
│   │   │       ├── schema.prisma
│   │   │       └── migrations/       # includes raw-SQL partition/GIN/RLS files
│   │   └── test/                     # integration + e2e (Supertest, Testcontainers)
│   ├── console/                      # React clinician/admin SPA
│   └── portal/                       # React patient SPA
├── packages/
│   ├── shared-types/                 # DTOs, enums, zod schemas shared client/server
│   ├── edi/                          # X12 837P/835/270-271/278 build + parse
│   ├── fhir/                         # entity ↔ FHIR R4 mappers
│   ├── ai-prompts/                   # prompt templates + JSON schemas
│   └── outcome-instruments/          # NDI/ODI/PROMIS/DASH definitions + scorers
└── tests/
    └── fixtures/                     # sample audio, sample 835 files, FHIR bundles
```

The structure is grouped by bounded context, not by phase. Each phase fills in modules/packages additively.

---

## Phase 1: Foundation — Monorepo, Tenancy, Auth, Audit

### Purpose
Establish the runnable skeleton: monorepo tooling, Docker dev stack, Postgres schema baseline for tenancy and identity, authentication, role-based access control, multi-tenant request context, and the HIPAA audit log. After this phase the API boots, a user can authenticate, RBAC is enforced, every mutating request is audited, and the OpenAPI spec is served. Nothing clinical exists yet, but the safety and isolation rails that everything else depends on are in place.

### Tasks

#### 1.1 — Monorepo & dev infrastructure

**What**: pnpm + Turborepo monorepo with a booting NestJS `apps/api`, Docker compose dev stack, and CI scaffolding.

**Design**:
- `pnpm-workspace.yaml` includes `apps/*` and `packages/*`. `turbo.json` defines `build`, `lint`, `test`, `typecheck` pipelines.
- `docker-compose.yml` services: `api`, `postgres:16`, `redis:7`, `keycloak:25`, `minio`, `mailhog`. Healthchecks on postgres/redis; api depends_on healthy.
- `apps/api` NestJS bootstrap (`main.ts`): enable `helmet`, CORS allowlist from env, global `ValidationPipe({ whitelist: true, transform: true })`, global exception filter emitting `application/problem+json`, `@nestjs/swagger` serving OpenAPI 3.1 at `/api/docs` and raw spec at `/api/openapi.json`.
- Config via `@nestjs/config` with a typed, zod-validated `AppConfig` (fail fast on missing env).
- Env vars (`.env.example`): `DATABASE_URL`, `REDIS_URL`, `OIDC_ISSUER`, `OIDC_AUDIENCE`, `JWT_PUBLIC_JWKS_URL`, `BLOB_ENDPOINT`, `BLOB_BUCKET`, `CORS_ORIGINS`, `LOG_LEVEL`, `NODE_ENV`.

```ts
// packages/shared-types/src/config.ts
export const appConfigSchema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']),
  DATABASE_URL: z.string().url(),
  REDIS_URL: z.string().url(),
  OIDC_ISSUER: z.string().url(),
  OIDC_AUDIENCE: z.string(),
  JWT_PUBLIC_JWKS_URL: z.string().url(),
  CORS_ORIGINS: z.string().transform((s) => s.split(',')),
  LOG_LEVEL: z.enum(['debug', 'info', 'warn', 'error']).default('info'),
});
export type AppConfig = z.infer<typeof appConfigSchema>;
```

**Testing**:
- `Unit: appConfigSchema with valid env → parsed AppConfig with CORS_ORIGINS as array.`
- `Unit: appConfigSchema missing DATABASE_URL → ZodError naming DATABASE_URL.`
- `Integration: GET /health → 200 {status:"ok"} after compose up (Testcontainers postgres+redis).`
- `Integration: GET /api/openapi.json → 200, valid OpenAPI 3.1 document (validate with openapi schema validator).`
- `E2E (CI): pnpm build && pnpm lint && pnpm typecheck all pass.`

#### 1.2 — Tenancy & identity schema baseline

**What**: Prisma schema and migrations for `practices`, `locations`, `providers`, `provider_locations`, plus a `users` mapping to the OIDC subject.

**Design**: Use Suggestion 1's DDL for `practices`, `locations`, `providers`, `provider_locations` verbatim. Add a `users` linkage so an OIDC subject maps to a provider row:

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    oidc_subject TEXT NOT NULL UNIQUE,
    provider_id UUID REFERENCES providers(id) ON DELETE SET NULL,
    is_patient BOOLEAN NOT NULL DEFAULT FALSE,
    patient_id UUID,            -- set for portal users (FK added in Phase 2)
    last_login_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```
- `provider.role` drives RBAC (`chiropractor`, `physical_therapist`, ..., `billing`, `admin`, `receptionist`).
- Enforce tenancy: every tenant-scoped table carries `practice_id`. Apply Postgres Row-Level Security on `patients`, `appointments`, `encounters`, `claims`, etc. (added as tables arrive) keyed off a `app.current_practice` session GUC set per request.

**Testing**:
- `Unit: provider role enum rejects unknown role at DTO validation.`
- `Integration: create practice → row persisted; slug uniqueness violation → 409.`
- `Integration (RLS): query patients with session practice A cannot read practice B's rows (added once patients exist; assert here with seed providers).`

#### 1.3 — Authentication (OIDC + JWT)

**What**: Validate OIDC-issued JWTs, resolve the user, attach `CurrentUser` to the request.

**Design**:
- `JwtAuthGuard` fetches JWKS from `JWT_PUBLIC_JWKS_URL` (cached), verifies signature, `iss`, `aud`, `exp`. Resolves `users` by `oidc_subject`; 401 if unknown.
- `@CurrentUser()` param decorator yields `{ userId, providerId, practiceId, role, isPatient, patientId }`.
- Keycloak realm config committed under `infra/keycloak/realm-export.json` with roles and a `chiro-pt` client.

```ts
export interface CurrentUser {
  userId: string; providerId?: string; practiceId?: string;
  role?: ProviderRole; isPatient: boolean; patientId?: string;
}
```

**Testing**:
- `Unit (mocked JWKS): valid token → CurrentUser resolved.`
- `Unit: expired token → 401.`
- `Unit: token with unknown subject → 401.`
- `Integration: protected route without Authorization header → 401.`

#### 1.4 — RBAC, tenant context, and audit interceptor

**What**: `RolesGuard`, `TenantGuard` (sets the RLS GUC), and an `AuditInterceptor` that writes immutable `audit_log` rows for all mutating requests.

**Design**:
- `@Roles('admin','billing')` metadata + `RolesGuard` checks `currentUser.role`.
- `TenantGuard` sets `SET LOCAL app.current_practice = $practiceId` on the Prisma transaction/connection for the request lifetime; rejects cross-tenant `practice_id` in body/params.
- `audit_log` from Suggestion 1 (partitioned by `created_at`). `AuditInterceptor` records `{action: METHOD+route, resource_type, resource_id, user_id, practice_id, ip_address, details: {changedFields}}`. Never log PHI values — log field names and IDs only.
- Audit writes are best-effort-but-mandatory: a failed audit write fails the request (HIPAA integrity).

```ts
interface AuditEntry {
  practiceId: string; userId: string; action: string;
  resourceType: string; resourceId: string;
  details?: Record<string, unknown>; ipAddress?: string;
}
```

**Testing**:
- `Unit: RolesGuard denies receptionist on @Roles('billing') route → 403.`
- `Integration: POST creating a resource → audit_log row with action, resource_type, resource_id, no PHI values in details.`
- `Integration: audit write failure (simulated) → request returns 500, no resource persisted (transaction rolled back).`
- `Integration (RLS): TenantGuard set practice A; attempt to mutate practice B resource → 403/empty.`

---

## Phase 2: Patient & Provider Core

### Purpose
Implement the patient and insurance domain — the records every clinical and billing workflow references. After this phase the platform can register patients, manage demographics and medical history, attach insurance coverage, and expose patient/provider CRUD with full tenancy, RBAC, and audit coverage. This is the data backbone for scheduling, encounters, and claims.

### Tasks

#### 2.1 — Patients domain

**What**: CRUD for patients with demographics, contact, medical history, and the FK back from `users.patient_id`.

**Design**: Adopt Suggestion 1's `patients` table. Use arrays for `allergies`/`medications`/`medical_history` (Suggestion 1) for queryability. Add FK `users.patient_id → patients(id)`.

Endpoints (all under `/practices/:practiceId`, tenancy-guarded):
- `POST /patients` → 201 `Patient`
- `GET /patients?query=&page=&pageSize=` → paginated; search by name/MRN/DOB
- `GET /patients/:id` → `Patient`
- `PATCH /patients/:id` → updated `Patient`
- `DELETE /patients/:id` → soft delete (`is_active=false`), 204

```ts
class CreatePatientDto {
  @IsString() firstName!: string;
  @IsString() lastName!: string;
  @IsDateString() dateOfBirth!: string;
  @IsIn(['male','female','other','unknown']) @IsOptional() sex?: string;
  @IsEmail() @IsOptional() email?: string;
  @IsString() @IsOptional() phone?: string;
  @IsArray() @IsOptional() allergies?: string[];
  // ...address, emergency contact, referring provider
}
```
- MRN auto-generated per practice (sequence) if not supplied; `UNIQUE(practice_id, mrn)`.

**Testing**:
- `Unit: CreatePatientDto invalid dateOfBirth → ValidationError naming dateOfBirth.`
- `Integration: POST /patients → 201, MRN auto-assigned, audit row written.`
- `Integration: GET /patients?query=smith → only matching tenant patients returned.`
- `Integration (RLS): practice B token cannot GET practice A patient → 404.`
- `Integration: DELETE → is_active=false, still retrievable by id for billing history.`

#### 2.2 — Insurance domain

**What**: `insurance_plans`, `patient_insurances` CRUD with priority and visit tracking.

**Design**: Adopt Suggestion 1's `insurance_plans` and `patient_insurances`. Store money as `BIGINT` cents (`copay_cents`). `priority` in (`primary`,`secondary`,`tertiary`); enforce one active `primary` per patient.

Endpoints: `POST/GET /patients/:id/insurances`, `PATCH/DELETE /insurances/:id`, `GET /insurance-plans` (practice payer list).

**Testing**:
- `Unit: copay stored as cents; DTO rejects negative copay.`
- `Integration: adding a second primary insurance → 409 (one primary rule).`
- `Integration: visits_authorised/visits_used round-trip correctly.`

#### 2.3 — Provider management

**What**: Provider CRUD + provider-location assignment (admin only).

**Design**: Suggestion 1 `providers` + `provider_locations`. Creating a provider optionally provisions a Keycloak user and links `users.provider_id`. `@Roles('admin')` on create/update/deactivate.

**Testing**:
- `Unit: provider with discipline not in enum → ValidationError.`
- `Integration: non-admin creating provider → 403.`
- `Integration: assign provider to location → provider_locations row; appears in location roster.`

---

## Phase 3: Scheduling & Reminders

### Purpose
Deliver the front-office heartbeat: a multi-provider, multi-location calendar with appointment lifecycle, online booking, and automated SMS/email reminders. This is an MVP table-stakes feature and the trigger surface for encounters (a completed appointment opens an encounter) and for the no-show prediction signal used later.

### Tasks

#### 3.1 — Appointments domain

**What**: Appointment CRUD with conflict detection and lifecycle states.

**Design**: Suggestion 1 `appointments` table; states `scheduled → confirmed → checked_in → in_treatment → completed | cancelled | no_show`. Enforce no double-booking of a provider via an exclusion check on `(provider_id, [scheduled_start, scheduled_end))` overlap (Postgres `tstzrange` + `EXCLUDE USING gist`).

```sql
ALTER TABLE appointments
  ADD CONSTRAINT no_provider_overlap
  EXCLUDE USING gist (
    provider_id WITH =,
    tstzrange(scheduled_start, scheduled_end) WITH &&
  ) WHERE (status NOT IN ('cancelled','no_show'));
```
Endpoints: `POST /appointments`, `GET /appointments?providerId=&locationId=&from=&to=`, `PATCH /appointments/:id` (reschedule/status), `POST /appointments/:id/check-in`.

**Testing**:
- `Integration: booking overlapping provider slot → 409.`
- `Integration: cancel then rebook same slot → succeeds.`
- `Integration: GET range query returns only appointments within window for tenant.`
- `Unit: invalid state transition (completed → scheduled) → 422.`

#### 3.2 — Online booking (portal)

**What**: Public/patient-authenticated booking against published provider availability.

**Design**: `availability_rules` table (provider working hours + slot length); a `GET /portal/availability?providerId=&date=` computes open slots by subtracting booked appointments. `POST /portal/appointments` books with patient identity from the portal token.

```sql
CREATE TABLE availability_rules (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  provider_id UUID NOT NULL REFERENCES providers(id) ON DELETE CASCADE,
  location_id UUID NOT NULL REFERENCES locations(id),
  weekday SMALLINT NOT NULL CHECK (weekday BETWEEN 0 AND 6),
  start_time TIME NOT NULL,
  end_time TIME NOT NULL,
  slot_minutes INT NOT NULL DEFAULT 15
);
```

**Testing**:
- `Unit: slot computation subtracts booked appointments from availability window.`
- `Integration (portal token): book open slot → 201; book taken slot → 409.`
- `Integration: patient cannot view another patient's appointments.`

#### 3.3 — Reminders & waitlist (queue)

**What**: Scheduled SMS/email reminders, waitlist auto-fill on cancellation.

**Design**: BullMQ repeatable job scans appointments 24h/2h out, enqueues `reminder.send` jobs through the `Notifier` interface. Cancellation emits `appointment.cancelled` → waitlist processor offers the slot to the next waitlisted patient. `Notifier` is mocked in tests.

```ts
interface Notifier {
  sendSms(to: string, body: string): Promise<{ id: string }>;
  sendEmail(to: string, subject: string, html: string): Promise<{ id: string }>;
}
```

**Testing**:
- `Integration (mocked Notifier): appointment 24h out → reminder.send enqueued once (idempotent on re-scan).`
- `Integration: cancellation with waitlist entry → offer notification sent to next patient.`
- `Unit: reminder body template renders patient name, time, location.`

---

## Phase 4: Clinical Documentation & SOAP (core value)

### Purpose
Build the clinical heart of the product: discipline-aware SOAP encounters, diagnoses with ICD-10, CPT-coded procedures, and treatment plans with measurable goals — all structured for downstream billing, outcomes, and compliance. This ships the documentation workflow that defines the product before any AI is layered on.

### Tasks

#### 4.1 — Code-set reference data & loaders

**What**: ICD-10-CM and CPT/HCPCS reference tables with a licensee-supplied loader (no AMA descriptors committed).

**Design**:
```sql
CREATE TABLE icd10_codes ( code TEXT PRIMARY KEY, description TEXT NOT NULL, billable BOOLEAN NOT NULL DEFAULT TRUE );
CREATE TABLE cpt_codes ( code TEXT PRIMARY KEY, descriptor TEXT, category TEXT, requires_time BOOLEAN NOT NULL DEFAULT FALSE );
```
- ICD-10-CM is public-domain → ship a loader from the CDC release file.
- CPT: ship **codes only** with `descriptor = NULL`; a CLI `pnpm load:cpt --file licensee.csv` populates descriptors at deploy time by the licensee. Repo contains no descriptor text. Document the AMA licence requirement in `docs/CPT-LICENSING.md`.
- `requires_time=true` for timed PT codes (97110, 97140, 97112, 97530) to drive 8-minute-rule logic in billing.

**Testing**:
- `Unit: CPT loader populates descriptor for matching code; unknown code → reported, not inserted.`
- `Integration: GET /codes/icd10?q=M54 → matches; GET /codes/cpt returns codes even when descriptor null.`
- `Test (repo guard): grep build step asserts no committed file contains AMA descriptor sample text.`

#### 4.2 — Encounters & SOAP notes

**What**: Encounter lifecycle with structured + free-text SOAP, discipline-specific fields, signing/locking.

**Design**: Base on Suggestion 1 `encounters`, but store SOAP section bodies in a `soap JSONB` column (borrowed from Suggestion 2) to accommodate discipline templates, while keeping discipline-flag columns (`regions_adjusted TEXT[]`, `technique`, `therapeutic_minutes`, `units_billed`) relational for reporting. `encounter_diagnoses` per Suggestion 1.

States: `in_progress → completed → locked` (with `addendum` after lock). Locking is irreversible; addenda append. Signing requires the encounter to have at least one diagnosis and a non-empty assessment/plan.

```ts
interface SoapNote {
  subjective: string;
  objective: Record<string, unknown>; // template-driven (rom, palpation, special_tests…)
  assessment: string;
  plan: string;
}
```
Endpoints: `POST /appointments/:id/encounter` (open), `PATCH /encounters/:id` (edit while in_progress), `POST /encounters/:id/diagnoses`, `POST /encounters/:id/sign` (locks), `POST /encounters/:id/addendum`.

SOAP templates live in `practices.settings.soap_templates` (Suggestion 2 pattern); the API validates submitted `soap.objective` keys against the selected template.

**Testing**:
- `Unit: sign encounter with no diagnosis → 422 "diagnosis required".`
- `Integration: edit a locked encounter → 409; addendum on locked encounter → 201.`
- `Integration: chiro encounter persists regions_adjusted + technique; PT encounter persists therapeutic_minutes.`
- `Integration: SOAP objective key not in template → 422.`

#### 4.3 — Procedures & treatment plans

**What**: CPT-coded `procedures_performed` per encounter and `treatment_plans` + `treatment_goals` with outcome-linked targets.

**Design**: Suggestion 1 DDL for `procedures_performed`, `treatment_plans`, `treatment_goals`. Validate `cpt_code` exists in `cpt_codes`. For `requires_time` CPTs, require `minutes`; compute billable `units` via the Medicare 8-minute rule:

```
units(minutes) = floor((minutes + 7) / 15)   // 8–22→1, 23–37→2, 38–52→3 …
```
`treatment_goals` reference an `outcome_measure` abbreviation with `baseline_score`/`target_score`/`current_score` (Suggestion 1) to support Medicare LCD progress documentation.

**Testing**:
- `Unit: 8-minute rule — 22 min → 1 unit, 23 min → 2 units, 53 min → 4 units.`
- `Unit: timed CPT submitted without minutes → 422.`
- `Integration: add procedure with unknown CPT → 422.`
- `Integration: create treatment plan with goal linked to NDI baseline/target → persisted and retrievable.`

---

## Phase 5: AI Scribe & Clinical AI Assist

### Purpose
Deliver the AI-native differentiator: convert recorded encounter audio into a structured, ACA/FCLB-conformant draft SOAP note, and provide a real-time coding compliance check that flags insufficient documentation before a claim is built. This is the feature that distinguishes the platform from documentation-after-the-fact incumbents.

### Tasks

#### 5.1 — Provider abstractions: LLM & transcription

**What**: `LlmClient` and `TranscriptionClient` interfaces with default implementations and a deterministic fake for tests.

**Design**:
```ts
interface LlmClient {
  completeJson<T>(opts: {
    system: string; user: string; schema: JsonSchema; maxTokens?: number;
  }): Promise<{ data: T; raw: string; model: string }>;
}
interface TranscriptionClient {
  transcribe(audio: Blob, opts?: { language?: string }): Promise<{ text: string; segments?: Segment[] }>;
}
```
- LLM output validated against the JSON schema; on validation failure, one repair retry, then error.
- All AI calls and results persisted to `ai_analyses` (Suggestion 1) with `model_version` for auditability.
- PHI handling: audio + transcript stored encrypted in `BlobStore`; configurable retention.

**Testing**:
- `Unit (fake LLM): completeJson returns schema-valid object; malformed → repair attempted → success.`
- `Unit: malformed twice → throws LlmValidationError.`
- `Unit (fake transcription): audio fixture → expected transcript text.`

#### 5.2 — AI scribe pipeline

**What**: Async pipeline audio → transcript → structured SOAP draft attached to an encounter.

**Design**: `POST /encounters/:id/scribe` accepts an audio upload reference; enqueues `scribe.process`. Processor: transcribe → LLM structure with the encounter's discipline template → write draft into `encounter.soap` (status stays `in_progress`; provider must review and sign). Record `ai_analyses(type='soap_draft')`.

Prompt template (`packages/ai-prompts/soap.ts`), system message excerpt:
```
You are a clinical scribe for a {{discipline}} encounter. Convert the transcript into a
SOAP note conforming to ACA/FCLB structure. Output ONLY JSON matching the provided schema.
Do not invent findings not present in the transcript. Use clinical terminology. For
chiropractic, populate regions_adjusted and technique only if explicitly stated.
```
Output JSON schema mirrors `SoapNote` + `suggestedDiagnoses: {icd10, description}[]` + `suggestedProcedures: {cpt, units, minutes?}[]`.

**Testing**:
- `Integration (fake LLM + transcription): POST scribe → job completes → encounter.soap populated, ai_analyses row written.`
- `Unit: prompt builder injects discipline and template sections.`
- `Integration: scribe never auto-signs; encounter remains in_progress.`
- `E2E (console, Playwright): record→upload→draft appears in SOAP editor for review.`

#### 5.3 — Real-time coding compliance assistant

**What**: Pre-submission check that documented SOAP + diagnoses support each billed CPT, flagging gaps (OWASP-style "fail before submit").

**Design**: `POST /encounters/:id/coding-check` runs deterministic rules first, then an LLM rationale pass:
- Rules: every procedure CPT has ≥1 linked ICD-10; chiro CMT (98940–98943) requires a documented spinal region in `regions_adjusted`; timed PT codes require `minutes` and pass the 8-minute rule; Medicare LCD checks (active/corrective care language present for chiro).
- LLM pass returns `{ findings: {severity, cptCode, message, suggestion}[] }` validated against schema.
- Result persisted as `ai_analyses(type='coding_suggestion')` and returned; `severity in (error|warning|info)`. `error` blocks claim creation in Phase 6.

**Testing**:
- `Unit: CMT code with no region documented → error finding.`
- `Unit: procedure with no diagnosis → error finding.`
- `Unit: clean encounter → no error findings.`
- `Integration (fake LLM): coding-check returns merged rule + LLM findings; persisted to ai_analyses.`

---

## Phase 6: Billing & Revenue Cycle (X12 837P/835)

### Purpose
Turn documented, code-checked encounters into submittable insurance claims and reconcile payer responses. This implements the federally mandated EDI pipeline (X12 837P out, 835 in), claim scrubbing gated by the Phase 5 compliance check, and payment posting — the revenue engine clinics depend on.

### Tasks

#### 6.1 — Claims model & scrubbing

**What**: `claims` + `claim_lines` built from an encounter's procedures, with a `scrubbed` gate.

**Design**: Suggestion 1 `claims`/`claim_lines`. `POST /encounters/:id/claim` assembles a draft claim from `procedures_performed` + `encounter_diagnoses` + primary `patient_insurances`. `POST /claims/:id/scrub` runs the Phase 5 coding-check; if any `error` findings exist, status stays `draft` and the errors are returned; otherwise status → `scrubbed`. State machine: `draft → scrubbed → submitted → accepted|rejected → paid|partially_paid|denied → appealed | voided`.

**Testing**:
- `Integration: build claim from encounter → claim_lines mirror procedures with linked ICD-10.`
- `Integration: scrub a claim with error finding → stays draft, errors returned.`
- `Integration: scrub a clean claim → status scrubbed.`
- `Unit: invalid transition submitted→draft → 422.`

#### 6.2 — X12 837P generation

**What**: Serialize a scrubbed claim to a valid ANSI X12 837P transaction.

**Design**: `packages/edi/src/x12-837p.ts` builds ISA/GS/ST envelopes and 2000/2300/2400 loops from a typed `Claim837Input`. Money in cents → X12 decimal dollars. Validate required loops (billing provider NPI, subscriber, claim, service lines). `POST /claims/:id/submit` generates the 837P, calls `ClearinghouseAdapter.submitClaim`, stores the control numbers, sets status `submitted`.

```ts
interface ClearinghouseAdapter {
  checkEligibility(req: EligibilityRequest): Promise<EligibilityResponse>; // 270/271
  submitClaim(x12_837p: string): Promise<{ controlNumber: string; ack?: string }>;
  fetchRemittances(): Promise<string[]>; // raw 835 payloads
  submitPriorAuth(x12_278: string): Promise<{ referenceId: string }>; // Phase 8
}
```

**Testing**:
- `Unit: Claim837Input → 837P string parses back via node-x12 to equivalent structure.`
- `Unit: missing billing NPI → EdiBuildError naming the loop.`
- `Integration (mocked adapter): submit → status submitted, control number stored, audit row written.`

#### 6.3 — X12 835 ERA parsing & payment posting

**What**: Ingest payer 835 remittances, reconcile to claims, post payments.

**Design**: Repeatable `era.poll` job calls `fetchRemittances`; `packages/edi/src/x12-835.ts` parses each 835 into `{claimControlNumber, lines:[{cpt, allowed, paid, adjustments}], patientResponsibility}`. Matches claim by control number, updates `claims`/`claim_lines` amounts, sets status (`paid`/`partially_paid`/`denied` with `denial_code`/`denial_reason`), and creates a `payments` row (`payment_method='insurance_payment'`). Unmatched 835s flagged for manual review.

**Testing**:
- `Fixture: sample 835 file → parsed structure matches expected (committed fixture).`
- `Integration: 835 matching a submitted claim → claim paid, payment row created.`
- `Integration: 835 with denial segment → status denied, denial_code populated.`
- `Integration: 835 with no matching claim → flagged unmatched, no crash.`

#### 6.4 — Payments & patient billing

**What**: Patient payments (in-office + online) via `PaymentGateway`.

**Design**: Suggestion 1 `payments`. `POST /patients/:id/payments` charges via Stripe (`PaymentGateway` interface) for card, or records cash/check. Statement balance = sum(charges) − sum(payments). Gateway mocked in tests.

**Testing**:
- `Unit: balance computation across charges and payments.`
- `Integration (mocked gateway): card payment success → payment row; gateway decline → 402, no row.`

---

## Phase 7: Outcome Measures & Patient Portal

### Purpose
Add standardised patient-reported outcome instruments with automated scoring and longitudinal trending (required by value-based contracts and MIPS), and build the patient portal for intake, consent, secure messaging, and outcome questionnaires. Completes the MVP+v1.1 patient-engagement surface.

### Tasks

#### 7.1 — Outcome instruments & scoring

**What**: NDI, ODI, PROMIS-PF/PI, DASH, VAS, NPRS as data-driven instruments with scorers.

**Design**: Suggestion 1 `outcome_instruments` (+ seed insert) and `outcome_assessments` (responses in `JSONB`). `packages/outcome-instruments` defines each instrument's items and a `score(responses): number` function (e.g., NDI = sum/50×100; ODI similar). MCID stored for clinically-significant-change flags. Trending endpoint returns score-over-time per instrument.

```ts
interface OutcomeInstrument {
  abbreviation: 'NDI'|'ODI'|'DASH'|'PROMIS-PF'|'PROMIS-PI'|'VAS'|'NPRS';
  items: { id: string; prompt: string; min: number; max: number }[];
  score(responses: number[]): number;
  higherIsBetter: boolean; mcid: number;
}
```
Endpoints: `GET /outcome-instruments`, `POST /patients/:id/outcomes` (records + scores), `GET /patients/:id/outcomes/trend?instrument=NDI`.

**Testing**:
- `Unit: NDI all-zero responses → score 0; max responses → 100.`
- `Unit: ODI scorer matches a published worked example.`
- `Unit: improvement ≥ MCID flagged clinically_significant=true.`
- `Integration: trend endpoint returns chronological scores for instrument.`

#### 7.2 — Patient portal (intake, consent, messaging)

**What**: Patient-authenticated portal endpoints + React `apps/portal`.

**Design**: `portal` module scopes all queries to the token's `patientId`. Intake forms persisted to patient record; consent captured as a signed PDF in `BlobStore` with timestamp + IP (`consents` table). Secure messaging: `messages` table (patient↔practice thread); new message triggers `Notifier`. Outcome questionnaires delivered to the portal and posted back to 7.1.

```sql
CREATE TABLE consents ( id UUID PRIMARY KEY DEFAULT gen_random_uuid(), patient_id UUID NOT NULL REFERENCES patients(id), type TEXT NOT NULL, document_url TEXT NOT NULL, signed_at TIMESTAMPTZ NOT NULL DEFAULT now(), ip_address INET );
CREATE TABLE messages ( id UUID PRIMARY KEY DEFAULT gen_random_uuid(), practice_id UUID NOT NULL, patient_id UUID NOT NULL, sender TEXT NOT NULL CHECK (sender IN ('patient','provider')), body TEXT NOT NULL, read_at TIMESTAMPTZ, created_at TIMESTAMPTZ NOT NULL DEFAULT now() );
```

**Testing**:
- `Integration (portal token): patient reads only own record; cross-patient access → 404.`
- `Integration: consent signing stores PDF + IP + timestamp.`
- `Integration (mocked Notifier): new patient message notifies practice.`
- `E2E (Playwright): patient completes NDI in portal → score appears in clinician console trend.`

---

## Phase 8: Prior Authorisation, Eligibility & Adherence AI

### Purpose
Automate the high-denial-risk administrative workflows: real-time eligibility (270/271), prior-authorisation submission with AI-drafted clinical rationale (X12 278, forward-compatible with the CMS 2026 FHIR PA mandate), and predictive non-adherence detection with automated outreach. These are the differentiating AI-augmentation features from the research.

### Tasks

#### 8.1 — Eligibility verification (270/271)

**What**: Real-time benefit checks before scheduling/treatment.

**Design**: `POST /patient-insurances/:id/eligibility` builds a 270 via `packages/edi`, calls `ClearinghouseAdapter.checkEligibility`, parses 271 into `eligibility_checks` (Suggestion 1) with coverage/copay/visit-limit data. Cached in Redis (configurable TTL).

**Testing**:
- `Unit: 271 parse → active coverage, copay cents, visits remaining.`
- `Integration (mocked adapter): eligibility check persists result and caches it.`

#### 8.2 — Prior authorisation with AI rationale

**What**: PA lifecycle with AI-generated clinical rationale and X12 278 submission.

**Design**: Suggestion 1 `prior_authorisations`. `POST /patients/:id/prior-auth` collects target CPT/ICD codes + treatment plan; LLM drafts `clinical_rationale` from encounters/notes (`ai_analyses type='prior_auth_rationale'`); staff review, then `POST /prior-auth/:id/submit` builds 278 and calls the adapter. Lifecycle `pending → submitted → approved|denied|expired`; approval decrements against `visits_authorised`. Architecture isolates the EDI vs FHIR-PA submission path behind the adapter so the CMS-2026 FHIR (Da Vinci) path can be added without schema change.

**Testing**:
- `Integration (fake LLM): generate rationale → draft persisted, references diagnoses.`
- `Integration (mocked adapter): submit PA → status submitted, reference stored.`
- `Unit: approval sets visits_authorised and status approved.`

#### 8.3 — Predictive non-adherence detection

**What**: Risk score from attendance + outcome trajectory + communication signals, with outreach triggers.

**Design**: `adherence.score` repeatable job computes a per-patient risk score from: no-show/cancellation rate, outcome plateau (no MCID improvement over N visits), declining `exercise_adherence`, and message non-response. Deterministic feature computation; optional LLM narrative summary. Persists `ai_analyses(type='adherence_risk', score)`. Score above threshold enqueues an outreach `Notifier` message and surfaces an at-risk list in the console.

```ts
interface AdherenceFeatures {
  noShowRate: number; cancellationRate: number;
  visitsSinceImprovement: number; hepCompletionRate: number;
  messageResponseRate: number;
}
function riskScore(f: AdherenceFeatures): number; // 0..1
```

**Testing**:
- `Unit: high no-show + plateau + low HEP → high risk score.`
- `Unit: engaged improving patient → low score.`
- `Integration (mocked Notifier): score above threshold → outreach enqueued, at-risk list includes patient.`

---

## Phase 9: Home Exercise Programs & AI Personalisation

### Purpose
Deliver HEP creation and patient delivery with a video library, adherence logging, and AI-personalised program generation from diagnosis and progress — closing the between-visits engagement loop that feeds the adherence model in Phase 8.

### Tasks

#### 9.1 — Exercise library & program assignment

**What**: Practice exercise library, patient program assignment, portal delivery.

**Design**: Suggestion 1 `exercises`, `exercise_programs`, `exercise_program_items`, `exercise_adherence`. Videos/images in `BlobStore`. `POST /patients/:id/hep` assigns a program; portal renders exercises with video and accepts daily completion logs (`exercise_adherence`).

**Testing**:
- `Integration: assign HEP → program + items persisted; portal lists items with video URLs.`
- `Integration (portal): log completion → exercise_adherence row; feeds adherence features.`

#### 9.2 — AI-personalised exercise generation

**What**: LLM proposes a HEP from the patient's diagnosis, functional limitations, and outcome trajectory.

**Design**: `POST /patients/:id/hep/suggest` sends diagnoses + latest outcomes + available library exercises to the LLM; returns ranked exercises with sets/reps/frequency constrained to the practice library (no invented exercises). Provider edits and accepts before assignment. Persists `ai_analyses(type='hep_suggestion')`.

**Testing**:
- `Unit (fake LLM): suggestion only references exercises in the supplied library.`
- `Integration: suggest → editable draft; accept → creates program.`

---

## Phase 10: Public API, FHIR R4 & MIPS Reporting

### Purpose
Fulfil the standards-and-interoperability promise that differentiates this platform: a documented public REST API (OpenAPI 3.1), HL7 FHIR R4 export with SMART on FHIR access (21st Century Cures Act compliance), and MIPS/QPP reporting export. This makes the platform open and audit-ready.

### Tasks

#### 10.1 — Public REST API & API keys

**What**: Versioned, documented public API surface with token-scoped third-party access.

**Design**: Stabilise `/api/v1/*` routes; ensure every endpoint is annotated for OpenAPI 3.1 with request/response schemas and examples. `api_keys` table (hashed, scoped, per-practice); `SMART on FHIR` OAuth scopes for FHIR endpoints. Rate limiting via Redis. Publish `apps/api`'s `/api/openapi.json` as the canonical spec.

**Testing**:
- `Integration: openapi.json validates against OpenAPI 3.1 schema; every route present.`
- `Integration: request with scope patient/*.read cannot write → 403.`
- `Integration: rate limit exceeded → 429.`

#### 10.2 — FHIR R4 mappers & endpoints

**What**: Read/export FHIR R4 resources from internal entities.

**Design**: `packages/fhir` maps Patient, Practitioner, Appointment, Encounter, Condition (from diagnoses), Procedure, Observation (from outcomes), CarePlan (from treatment plans). `GET /fhir/R4/Patient/:id`, `GET /fhir/R4/Encounter?patient=`, and `GET /fhir/R4/$export` (bulk, USCDI v3 dataset) under SMART on FHIR scopes. JSON output validated against FHIR R4 StructureDefinitions.

**Testing**:
- `Unit: patient entity → FHIR Patient validates against R4 profile.`
- `Unit: outcome assessment → FHIR Observation with LOINC/instrument coding.`
- `Integration: GET /fhir/R4/Encounter?patient=:id returns a valid FHIR Bundle.`
- `Integration: $export produces USCDI v3 resource set.`

#### 10.3 — MIPS/QPP reporting export

**What**: Collect quality-measure data and export in a MIPS-acceptable format.

**Design**: `reporting` module aggregates outcome-measure completion, functional-improvement rates, and applicable quality measures per provider/period. `GET /reporting/mips?year=&providerId=` exports QRDA III (or claims-based CSV) for upload to QPP. Driven off `outcome_assessments`, `encounters`, `procedures_performed`.

**Testing**:
- `Unit: MIPS aggregation computes measure numerator/denominator from seeded encounters.`
- `Integration: export endpoint returns well-formed QRDA III / CSV for a period.`

---

## Phase 11: Telehealth, Analytics & Hardening

### Purpose
Round out backlog features and prepare for production: telehealth video visits, multi-location financial/provider analytics dashboards, AI scheduling optimisation, and security/HIPAA hardening (encryption, retention, penetration-test fixes, load testing).

### Tasks

#### 11.1 — Telehealth (1:1 and group)

**What**: Video visits tied to telehealth appointments.

**Design**: `VideoProvider` interface (default: a WebRTC SFU such as LiveKit, self-hostable). Telehealth appointments generate a room + signed join tokens for provider and patient(s); group sessions allow multiple patient tokens. Visit recording optional and PHI-encrypted.

**Testing**:
- `Unit: join token scoped to appointment and role.`
- `Integration (mocked VideoProvider): telehealth appointment → room created, tokens issued to participants.`

#### 11.2 — Analytics & AI scheduling optimisation

**What**: Multi-location dashboards and recall/open-slot fill suggestions.

**Design**: Read-model aggregation endpoints (visits/provider, payer mix, clean-claim rate, outcome improvement, PA approval rate). AI recall: suggests patients due for recall and fills open slots using no-show scores from Phase 3/8.

**Testing**:
- `Integration: analytics endpoint returns KPI aggregates for date range/location.`
- `Unit: recall suggestion ranks patients by care-plan gap and no-show risk.`

#### 11.3 — Security & HIPAA hardening

**What**: Encryption-at-rest verification, PHI retention policies, rate limiting, dependency/secret scanning, load test.

**Design**: Confirm TLS 1.3 only; column/disk encryption for PHI; configurable retention + purge jobs for audio/transcripts; ensure no PHI in logs/traces; CSP and security headers on SPAs; OWASP ASVS checklist; k6 load test of scheduling and billing endpoints; SBOM + dependency audit in CI.

**Testing**:
- `Integration: TLS < 1.3 rejected.`
- `Integration: retention purge removes expired audio/transcripts but keeps signed encounters.`
- `Security: automated scan (npm audit / trivy) gate in CI; no high-severity findings.`
- `Load (k6): scheduling + claim build sustain target RPS within latency budget.`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation (tenancy, auth, RBAC, audit)        ─── required by everything
    │
Phase 2: Patient & Provider Core                        ─── requires 1
    │
    ├── Phase 3: Scheduling & Reminders                 ─── requires 2
    │       │
    │       └── Phase 4: Clinical Documentation & SOAP  ─── requires 2,3
    │               │
    │               ├── Phase 5: AI Scribe & Clinical AI   ── requires 4
    │               │       │
    │               │       └── Phase 6: Billing (837P/835) ── requires 4,5
    │               │
    │               ├── Phase 7: Outcomes & Patient Portal  ── requires 3,4 (parallel w/ 5,6)
    │               │
    │               └── Phase 9: Home Exercise Programs     ── requires 4,7
    │
    ├── Phase 8: Prior Auth / Eligibility / Adherence AI ── requires 6 (PA/elig) + 7,9 (adherence)
    │
    └── Phase 10: Public API / FHIR R4 / MIPS            ── requires 2–7 (maps existing entities)
            │
            └── Phase 11: Telehealth / Analytics / Hardening ── requires most; final
```

**Parallelism opportunities:**
- After Phase 4: **Phase 5 (AI scribe/coding)** and **Phase 7 (outcomes/portal)** can be built concurrently by separate developers.
- **Phase 6 (billing)** depends on Phase 5's coding-check but is otherwise independent of Phase 7/9.
- **Phase 9 (HEP)** can proceed alongside Phase 6 once Phase 7 lands.
- **Phase 10 (API/FHIR)** mappers can be written incrementally as each domain (2–7, 9) completes; only the bulk $export needs them all.
- Within Phase 8, eligibility (8.1) and PA (8.2) follow billing; adherence (8.3) follows outcomes + HEP.

---

## Definition of Done (per phase)

A phase is complete only when all of the following hold:

1. **All tasks implemented** as specified (endpoints, DTOs, data structures, queue jobs).
2. **Unit + integration tests pass** (`pnpm test`), including the named scenarios in each task; integration tests run against Testcontainers Postgres/Redis.
3. **Lint & format pass** (`pnpm lint`, Prettier check).
4. **Type check passes** (`pnpm typecheck`, `tsc --strict --noEmit`) with no errors.
5. **Docker build succeeds** (`docker compose build`) and `docker compose up` brings the stack healthy.
6. **Feature works end-to-end** — verified by an E2E/integration test or a documented manual run via console/portal.
7. **New config options documented** in `.env.example` and `docs/`.
8. **New/changed API endpoints appear in the generated OpenAPI 3.1 spec** with schemas and examples; spec validates.
9. **Prisma migrations created** and `prisma migrate deploy` applies cleanly on an empty DB; raw-SQL migrations (partitions, GIN, RLS, exclusion constraints) included.
10. **Audit coverage**: every new mutating endpoint writes an `audit_log` row and logs contain no PHI values.
11. **RBAC + tenancy**: new endpoints enforce `@Roles` and tenant isolation; cross-tenant access tests pass.
12. **AI/EDI/payment/notifier integrations** are exercised through their interfaces with fakes/mocks; no test calls a live external service.

---

## Notes & Open Items

- **CPT licensing** (`standards.md`): the repository ships CPT code numbers only; descriptors are loaded by the licensee. `docs/CPT-LICENSING.md` must state the AMA-licence requirement. Enforced in Phase 4.1 with a repo guard test.
- **ANSI X12 spec access**: full normative X12 specs require an ASC X12 subscription; the `packages/edi` implementation is built from CMS/clearinghouse public companion guides and validated against committed sample transactions. Real clearinghouse certification is an operational step outside this plan.
- **CMS-2026 FHIR Prior Auth (Da Vinci CRD/DTR)**: Phase 8 isolates submission behind `ClearinghouseAdapter` so the FHIR-native PA path can replace/augment X12 278 without schema change. `TODO`: add a `FhirPaAdapter` when target payers expose Da Vinci endpoints.
- **PROMIS item banks**: free for clinical use (healthmeasures.net); ship as data in `packages/outcome-instruments`. NDI/ODI are public-domain.
- **BAA / hosting**: HIPAA compliance requires signed BAAs with the LLM, transcription, SMS/email, payment, and hosting vendors — operational prerequisites noted for self-host and SaaS deployment docs.
```