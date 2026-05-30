# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: Chiropractic/PT Management · Created: 2026-05-25

## Philosophy

Chiropractic and physical therapy practices face a unique compliance challenge: Medicare LCDs require documentation proving active, corrective care with measurable functional improvement. Payers can retroactively audit and recoup payments if clinical notes don't establish medical necessity at the time of service. An event-sourced architecture makes every clinical decision — every SOAP note section, every outcome score, every treatment plan modification, every prior auth submission — an immutable event that can be replayed to reconstruct the exact state of documentation at any point in time.

This is particularly valuable for the prior authorisation workflow: CMS's 2026 mandate requires payers to respond to PA requests electronically. The event stream captures the entire PA lifecycle (requested → clinical rationale attached → submitted → approved/denied → visits used) as traceable events, enabling appeal documentation that proves the clinical basis for treatment. Similarly, treatment plan goal tracking becomes a series of goal.set, goal.measured, and goal.met events that create an irrefutable record of functional improvement.

For multi-discipline clinics, the event stream enables real-time analytics projections: visits per provider, procedure mix by discipline, outcome improvement rates, prior auth approval rates, and patient adherence scores — all computed from event projections without impacting the operational database.

**Best for:** Practices subject to frequent payer audits, Medicare-heavy patient populations requiring LCD-compliant documentation, multi-discipline clinics needing cross-provider treatment coordination, and organisations wanting event-driven automation (auto-charge capture, recall scheduling, adherence alerts).

**Trade-offs:**
- **Pro:** Complete, immutable audit trail — payer audit defense by construction
- **Pro:** Treatment plan modifications tracked with full history
- **Pro:** Prior auth lifecycle fully traceable for appeal documentation
- **Pro:** Outcome improvement demonstrated event-by-event for LCD compliance
- **Pro:** Exercise adherence tracked as events for predictive non-adherence
- **Pro:** Temporal queries ("what was the treatment plan on the audit date?") are natural
- **Con:** Read models must be maintained and rebuilt when projections change
- **Con:** Higher write amplification per visit
- **Con:** Team must understand CQRS pattern
- **Con:** Event schema evolution requires versioning

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ICD-10-CM | Diagnosis codes in encounter events |
| CPT / HCPCS | Procedure codes in procedure events |
| ANSI X12 837P | Claim submission events reference EDI transaction IDs |
| ANSI X12 835 | ERA receipt events parse 835 remittance |
| ANSI X12 270/271 | Eligibility events store inquiry/response |
| ANSI X12 278 | Prior auth events reference 278 transactions |
| HL7 FHIR R4 | Read models project to FHIR resources |
| HIPAA | Immutable event store satisfies audit trail requirement |
| PROMIS / NDI / ODI | Outcome score events with instrument metadata |
| ACA/FCLB SOAP | SOAP section events follow documentation standards |
| Medicare LCD | Treatment plan and goal events demonstrate medical necessity |
| CloudEvents v1.0 | Event envelope spec |
| ISO 8601 | All timestamps as TIMESTAMPTZ |

---

## Event Store

```sql
CREATE TABLE event_store (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type TEXT NOT NULL,
    stream_id UUID NOT NULL,
    event_type TEXT NOT NULL,
    event_data JSONB NOT NULL,
    metadata JSONB NOT NULL DEFAULT '{}',
    sequence_number BIGINT NOT NULL,
    ce_source TEXT NOT NULL DEFAULT '/chiro-pt-platform',
    ce_specversion TEXT NOT NULL DEFAULT '1.0',
    created_by UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_type, stream_id, sequence_number)
) PARTITION BY RANGE (created_at);

CREATE TABLE event_store_2026_h1 PARTITION OF event_store
    FOR VALUES FROM ('2026-01-01') TO ('2026-07-01');
CREATE TABLE event_store_2026_h2 PARTITION OF event_store
    FOR VALUES FROM ('2026-07-01') TO ('2027-01-01');

CREATE INDEX idx_events_stream ON event_store(stream_type, stream_id, sequence_number);
CREATE INDEX idx_events_type ON event_store(event_type, created_at DESC);
CREATE INDEX idx_events_creator ON event_store(created_by, created_at DESC);
CREATE INDEX idx_events_data ON event_store USING GIN (event_data jsonb_path_ops);
```

---

## Event Type Registry

```sql
CREATE TABLE event_types (
    event_type TEXT PRIMARY KEY,
    stream_type TEXT NOT NULL,
    description TEXT NOT NULL,
    schema_version INT NOT NULL DEFAULT 1,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

INSERT INTO event_types (event_type, stream_type, description) VALUES
-- Patient stream
('patient.registered', 'patient', 'New patient registration'),
('patient.demographics_updated', 'patient', 'Demographics changed'),
('patient.insurance_added', 'patient', 'Insurance coverage added'),
('patient.insurance_updated', 'patient', 'Insurance modified'),
('patient.insurance_removed', 'patient', 'Insurance terminated'),
('patient.history_updated', 'patient', 'Medical history updated'),
('patient.allergy_added', 'patient', 'Allergy recorded'),
('patient.medication_updated', 'patient', 'Medications updated'),
('patient.deactivated', 'patient', 'Patient deactivated'),

-- Appointment stream
('appointment.scheduled', 'appointment', 'Appointment created'),
('appointment.confirmed', 'appointment', 'Patient confirmed'),
('appointment.checked_in', 'appointment', 'Patient checked in'),
('appointment.roomed', 'appointment', 'Patient in treatment room'),
('appointment.completed', 'appointment', 'Appointment completed'),
('appointment.cancelled', 'appointment', 'Cancelled'),
('appointment.no_show', 'appointment', 'No show'),
('appointment.rescheduled', 'appointment', 'Rescheduled'),

-- Encounter stream
('encounter.started', 'encounter', 'Encounter opened'),
('encounter.subjective_documented', 'encounter', 'Subjective section completed'),
('encounter.objective_documented', 'encounter', 'Objective findings documented'),
('encounter.vitals_recorded', 'encounter', 'Vital signs recorded'),
('encounter.rom_measured', 'encounter', 'Range of motion measured'),
('encounter.strength_tested', 'encounter', 'Strength grades recorded'),
('encounter.special_test_performed', 'encounter', 'Special test performed'),
('encounter.palpation_documented', 'encounter', 'Palpation findings recorded'),
('encounter.adjustment_performed', 'encounter', 'Chiropractic adjustment with regions'),
('encounter.procedure_performed', 'encounter', 'CPT-coded procedure completed'),
('encounter.assessment_documented', 'encounter', 'Assessment written'),
('encounter.plan_documented', 'encounter', 'Plan written'),
('encounter.note_amended', 'encounter', 'Note amended with reason'),
('encounter.signed', 'encounter', 'Signed by provider'),
('encounter.locked', 'encounter', 'Locked'),
('encounter.addendum_added', 'encounter', 'Addendum to locked encounter'),

-- Treatment plan stream
('treatment_plan.created', 'treatment_plan', 'Plan created with frequency and duration'),
('treatment_plan.goal_added', 'treatment_plan', 'Goal added with baseline and target'),
('treatment_plan.goal_measured', 'treatment_plan', 'Goal progress measured'),
('treatment_plan.goal_met', 'treatment_plan', 'Goal achieved'),
('treatment_plan.goal_modified', 'treatment_plan', 'Goal modified with reason'),
('treatment_plan.frequency_changed', 'treatment_plan', 'Visit frequency changed'),
('treatment_plan.visit_completed', 'treatment_plan', 'Treatment visit counted'),
('treatment_plan.re_evaluated', 'treatment_plan', 'Plan re-evaluation documented'),
('treatment_plan.completed', 'treatment_plan', 'Plan completed'),
('treatment_plan.discontinued', 'treatment_plan', 'Plan discontinued with reason'),

-- Outcome stream
('outcome.administered', 'outcome', 'Outcome measure administered'),
('outcome.scored', 'outcome', 'Score calculated'),
('outcome.mcid_achieved', 'outcome', 'MCID threshold crossed — clinically significant improvement'),
('outcome.foto_submitted', 'outcome', 'FOTO data submitted for benchmarking'),

-- Exercise stream
('exercise.program_assigned', 'exercise', 'HEP assigned to patient'),
('exercise.program_updated', 'exercise', 'HEP exercises modified'),
('exercise.completed', 'exercise', 'Patient completed daily exercises'),
('exercise.partially_completed', 'exercise', 'Patient completed some exercises'),
('exercise.skipped', 'exercise', 'Patient did not exercise today'),
('exercise.pain_reported', 'exercise', 'Patient reported pain during exercise'),
('exercise.non_adherence_flagged', 'exercise', 'Non-adherence threshold triggered'),
('exercise.program_discontinued', 'exercise', 'HEP discontinued'),

-- Prior auth stream
('prior_auth.requested', 'prior_auth', 'PA request initiated'),
('prior_auth.rationale_generated', 'prior_auth', 'AI clinical rationale attached'),
('prior_auth.submitted', 'prior_auth', 'PA submitted via X12 278'),
('prior_auth.approved', 'prior_auth', 'PA approved with visits'),
('prior_auth.denied', 'prior_auth', 'PA denied with reason'),
('prior_auth.appealed', 'prior_auth', 'PA appeal submitted'),
('prior_auth.visits_exhausted', 'prior_auth', 'Authorised visits used up'),
('prior_auth.expired', 'prior_auth', 'PA expired'),

-- Claim stream
('claim.drafted', 'claim', 'Claim drafted'),
('claim.scrubbed', 'claim', 'AI coding compliance check passed'),
('claim.scrub_failed', 'claim', 'Coding issue flagged — needs review'),
('claim.submitted', 'claim', 'Submitted via EDI 837P'),
('claim.accepted', 'claim', 'Payer accepted'),
('claim.rejected', 'claim', 'EDI rejection'),
('claim.adjudicated', 'claim', 'Adjudicated'),
('claim.paid', 'claim', 'Full payment'),
('claim.partially_paid', 'claim', 'Partial payment'),
('claim.denied', 'claim', 'Denied with reason'),
('claim.appealed', 'claim', 'Appeal submitted'),
('claim.appeal_decided', 'claim', 'Appeal decided'),
('claim.voided', 'claim', 'Voided'),
('claim.era_received', 'claim', 'ERA 835 received'),

-- Payment stream
('payment.collected', 'payment', 'Patient payment collected'),
('payment.refunded', 'payment', 'Refund issued'),
('payment.insurance_posted', 'payment', 'Insurance payment from ERA'),

-- Eligibility stream
('eligibility.checked', 'eligibility', 'Eligibility verified via 270/271'),
('eligibility.active', 'eligibility', 'Active coverage confirmed'),
('eligibility.inactive', 'eligibility', 'Coverage not active'),

-- Access stream (HIPAA)
('access.chart_viewed', 'access', 'Patient chart viewed'),
('access.phi_exported', 'access', 'PHI exported'),
('access.break_glass', 'access', 'Emergency access');
```

---

## Stream Snapshots & Projection Checkpoints

```sql
CREATE TABLE stream_snapshots (
    stream_type TEXT NOT NULL,
    stream_id UUID NOT NULL,
    snapshot_data JSONB NOT NULL,
    last_sequence_number BIGINT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_type, stream_id)
);

CREATE TABLE projection_checkpoints (
    projection_name TEXT PRIMARY KEY,
    last_event_id UUID NOT NULL,
    last_event_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Read Model: Patients

```sql
CREATE TABLE rm_patients (
    id UUID PRIMARY KEY,
    practice_id UUID NOT NULL,
    mrn TEXT NOT NULL,
    first_name TEXT NOT NULL,
    last_name TEXT NOT NULL,
    date_of_birth DATE NOT NULL,
    sex TEXT,
    contact JSONB NOT NULL DEFAULT '{}',
    medical_history JSONB NOT NULL DEFAULT '{}',
    active_insurance JSONB NOT NULL DEFAULT '[]',
    active_treatment_plan JSONB,
    active_exercise_program JSONB,
    last_visit_date DATE,
    total_visits INT DEFAULT 0,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (practice_id, mrn)
);

CREATE INDEX idx_rm_patients_practice ON rm_patients(practice_id);
CREATE INDEX idx_rm_patients_name ON rm_patients(practice_id, last_name, first_name);
```

---

## Read Model: Encounters

```sql
CREATE TABLE rm_encounters (
    id UUID PRIMARY KEY,
    appointment_id UUID,
    patient_id UUID NOT NULL,
    provider_id UUID NOT NULL,
    location_id UUID NOT NULL,
    encounter_type TEXT NOT NULL,
    discipline TEXT NOT NULL,
    status TEXT NOT NULL,
    soap JSONB NOT NULL DEFAULT '{}',
    diagnoses JSONB NOT NULL DEFAULT '[]',
    procedures JSONB NOT NULL DEFAULT '[]',
    outcomes JSONB NOT NULL DEFAULT '[]',
    amendments JSONB NOT NULL DEFAULT '[]',
    signed_by UUID,
    signed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_enc_patient ON rm_encounters(patient_id, created_at DESC);
CREATE INDEX idx_rm_enc_provider ON rm_encounters(provider_id, created_at DESC);
```

---

## Read Model: Treatment Plan Progress

```sql
CREATE TABLE rm_treatment_plan_progress (
    id UUID PRIMARY KEY,
    patient_id UUID NOT NULL,
    provider_id UUID NOT NULL,
    discipline TEXT NOT NULL,
    status TEXT NOT NULL,
    frequency TEXT,
    total_visits_planned INT,
    visits_completed INT DEFAULT 0,
    goals JSONB NOT NULL DEFAULT '[]',
    -- goals example:
    -- [
    --   {"description": "Reduce neck pain VAS from 7 to 4", "measure": "VAS",
    --    "baseline": 7, "target": 4, "current": 4, "status": "met",
    --    "history": [
    --      {"date": "2026-04-01", "score": 7, "event": "goal.set"},
    --      {"date": "2026-04-15", "score": 6, "event": "goal.measured"},
    --      {"date": "2026-05-01", "score": 5, "event": "goal.measured"},
    --      {"date": "2026-05-25", "score": 4, "event": "goal.met"}
    --    ]}
    -- ]
    prior_auth JSONB,
    timeline JSONB NOT NULL DEFAULT '[]',
    start_date DATE NOT NULL,
    end_date DATE,
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_tp_patient ON rm_treatment_plan_progress(patient_id);
CREATE INDEX idx_rm_tp_status ON rm_treatment_plan_progress(status)
    WHERE status = 'active';
```

---

## Read Model: Outcome Trends

```sql
CREATE TABLE rm_outcome_trends (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID NOT NULL,
    instrument TEXT NOT NULL,
    measurements JSONB NOT NULL DEFAULT '[]',
    -- measurements example:
    -- [
    --   {"date": "2026-04-01", "score": 42, "type": "intake"},
    --   {"date": "2026-05-01", "score": 34, "type": "progress"},
    --   {"date": "2026-05-25", "score": 28, "type": "progress", "mcid_achieved": true}
    -- ]
    baseline REAL,
    current REAL,
    improvement REAL,
    mcid_achieved BOOLEAN DEFAULT FALSE,
    trend_direction TEXT CHECK (trend_direction IN ('improving', 'stable', 'worsening', 'insufficient_data')),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (patient_id, instrument)
);

CREATE INDEX idx_rm_outcomes_patient ON rm_outcome_trends(patient_id);
```

---

## Read Model: Exercise Adherence

```sql
CREATE TABLE rm_exercise_adherence (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID NOT NULL UNIQUE,
    program_name TEXT,
    exercises JSONB NOT NULL DEFAULT '[]',
    daily_log JSONB NOT NULL DEFAULT '[]',
    -- daily_log example:
    -- [
    --   {"date": "2026-05-23", "completed": 2, "total": 2, "pain": 3},
    --   {"date": "2026-05-24", "completed": 2, "total": 2, "pain": 4},
    --   {"date": "2026-05-25", "completed": 0, "total": 2, "pain": null}
    -- ]
    adherence_rate_7d REAL,
    adherence_rate_30d REAL,
    risk_level TEXT CHECK (risk_level IN ('low', 'moderate', 'high')),
    last_completed_at TIMESTAMPTZ,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_adherence ON rm_exercise_adherence(risk_level)
    WHERE risk_level IN ('moderate', 'high');
```

---

## Read Model: Claims Lifecycle

```sql
CREATE TABLE rm_claims_lifecycle (
    id UUID PRIMARY KEY,
    encounter_id UUID NOT NULL,
    patient_id UUID NOT NULL,
    patient_name TEXT NOT NULL,
    location_id UUID NOT NULL,
    payer_name TEXT NOT NULL,
    claim_number TEXT,
    status TEXT NOT NULL,
    service_lines JSONB NOT NULL DEFAULT '[]',
    total_charge_cents BIGINT NOT NULL DEFAULT 0,
    allowed_cents BIGINT,
    paid_cents BIGINT,
    patient_responsibility_cents BIGINT,
    denial JSONB,
    timeline JSONB NOT NULL DEFAULT '[]',
    submitted_at TIMESTAMPTZ,
    adjudicated_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_claims_patient ON rm_claims_lifecycle(patient_id, created_at DESC);
CREATE INDEX idx_rm_claims_status ON rm_claims_lifecycle(status)
    WHERE status NOT IN ('paid', 'voided');
```

---

## Example Queries

### Treatment plan goal history from events

```sql
SELECT event_type, event_data, created_at
FROM event_store
WHERE stream_type = 'treatment_plan'
  AND stream_id = 'plan-uuid'
  AND event_type LIKE 'treatment_plan.goal%'
ORDER BY sequence_number;
```

### Outcome improvement for LCD compliance

```sql
SELECT instrument, baseline, current, improvement,
       mcid_achieved, trend_direction
FROM rm_outcome_trends
WHERE patient_id = 'patient-uuid';
```

### Non-adherent patients needing outreach

```sql
SELECT p.id, p.first_name, p.last_name,
       a.adherence_rate_7d, a.last_completed_at
FROM rm_exercise_adherence a
JOIN rm_patients p ON p.id = a.patient_id
WHERE a.risk_level = 'high'
  AND p.is_active = TRUE
ORDER BY a.last_completed_at;
```

### Prior auth lifecycle

```sql
SELECT event_type, event_data, created_by, created_at
FROM event_store
WHERE stream_type = 'prior_auth'
  AND stream_id = 'auth-uuid'
ORDER BY sequence_number;
```

---

## Event-Driven Automation Patterns

### Auto-Charge Capture

When `encounter.procedure_performed` fires, the charge projection drafts a claim with CPT-coded service lines and applies the practice's fee schedule.

### Prior Auth Visit Tracking

When `treatment_plan.visit_completed` fires, the prior auth projection increments `visits_used`. When approaching the authorised limit, it emits `prior_auth.visits_exhausted` which triggers a re-authorisation workflow.

### Non-Adherence Detection

When `exercise.skipped` events accumulate beyond a threshold (e.g., 3 consecutive days), the adherence projection emits `exercise.non_adherence_flagged`, which triggers automated outreach and updates the patient's risk level in `rm_exercise_adherence`.

### Outcome-Driven Re-Evaluation

When `outcome.scored` fires and the score hasn't improved toward the treatment plan goal, the projection can flag a re-evaluation recommendation, supporting LCD compliance documentation.

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Infrastructure | 3 | event_store (partitioned), event_types, stream_snapshots |
| Projection Infrastructure | 1 | projection_checkpoints |
| Read Model: Patients | 1 | rm_patients |
| Read Model: Encounters | 1 | rm_encounters |
| Read Model: Treatment Plans | 1 | rm_treatment_plan_progress |
| Read Model: Outcomes | 1 | rm_outcome_trends |
| Read Model: Exercise Adherence | 1 | rm_exercise_adherence |
| Read Model: Claims | 1 | rm_claims_lifecycle |
| **Total** | **10** | 4 infrastructure + 6 read models |

---

## Key Design Decisions

1. **Treatment plan goals as events** — Every goal addition, measurement, modification, and achievement is an event. The `rm_treatment_plan_progress` read model includes per-goal `history` arrays showing the measurement trajectory. This creates an irrefutable record of functional improvement for Medicare LCD compliance and payer audit defense.

2. **Outcome MCID tracking** — When an `outcome.scored` event crosses the MCID threshold for an instrument, an `outcome.mcid_achieved` event fires automatically. The `rm_outcome_trends` read model flags `mcid_achieved = TRUE`. This is the quantitative evidence that treatment produced clinically significant improvement.

3. **Exercise adherence as events** — Daily exercise completion, skipping, and pain reports are events. The `rm_exercise_adherence` read model computes 7-day and 30-day adherence rates and classifies risk levels. The `exercise.non_adherence_flagged` event triggers automated outreach.

4. **Prior auth lifecycle as events** — PA request, AI rationale generation, submission, approval/denial, and visit consumption are all events. For appeals, the event stream provides the complete documentation chain: clinical rationale, submission details, and the treatment outcomes that justify continued care.

5. **Claim scrubbing as events** — `claim.scrubbed` and `claim.scrub_failed` events track the AI coding compliance check. When scrubbing fails, the event data includes specific issues (e.g., "AT modifier missing for active treatment claim"), enabling targeted correction before submission.

6. **SOAP note sections as granular events** — Each SOAP section (subjective, objective, assessment, plan) and clinical test (ROM, strength, special tests, palpation) is a separate event. This enables real-time note assembly in the UI as the provider works through the encounter, and provides section-level audit trails.

7. **HIPAA access events** — Chart views and PHI exports are separate `access` stream events queried directly from the event store for compliance audits.

8. **Chiropractic adjustments as typed events** — `encounter.adjustment_performed` events carry regions adjusted, technique used, and any modifiers. This supports the AT modifier documentation requirement for Medicare chiropractic claims.
