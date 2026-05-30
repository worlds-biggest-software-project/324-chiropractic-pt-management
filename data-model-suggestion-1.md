# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Chiropractic/PT Management · Created: 2026-05-25

## Philosophy

A chiropractic/PT practice management platform spans clinical documentation, outcomes tracking, scheduling, insurance billing, and home exercise programs. The clinical workflow follows a structured path: patients are scheduled for evaluation or treatment visits, providers document encounters using SOAP notes, outcomes measures are administered at intake and discharge, treatment plans define goals and planned interventions, procedures are coded with CPT codes (98940–98943 for chiropractic manipulation, 97110–97542 for PT), insurance claims are submitted via X12 837P, and remittances arrive via X12 835. A normalized relational model gives each concept its own table with database-enforced referential integrity.

This mirrors the dual-discipline nature of the platform: chiropractic visits center on spinal manipulation with region-specific documentation, while PT visits center on timed therapeutic procedures with functional outcome tracking. Both share scheduling, billing, and patient management infrastructure. Standardised outcome measures (PROMIS, NDI, Oswestry, DASH, FOTO) are first-class entities with scored results linked to encounters, enabling longitudinal outcome trending that satisfies MIPS/QPP reporting and payer documentation requirements.

**Best for:** Multi-discipline clinics (chiro + PT + OT) requiring strict relational integrity across the evaluation → treatment plan → procedure → claim pipeline, with built-in outcomes tracking for MIPS reporting and payer compliance.

**Trade-offs:**
- **Pro:** Database-enforced clinical and billing pipeline integrity
- **Pro:** Outcome measures as structured entities enable benchmarking and MIPS export
- **Pro:** Treatment plans with goals and interventions support care plan documentation
- **Pro:** Exercise library with patient assignments enables HEP tracking
- **Pro:** CPT-coded procedures linked directly to claim lines
- **Con:** 26+ tables — complex for a solo chiropractor
- **Con:** High join count for "full patient history" views
- **Con:** SOAP note structure varies by discipline but shares a table
- **Con:** Outcome measure instruments vary in structure

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ICD-10-CM | Diagnosis codes on encounters and claims (M/S codes) |
| CPT / HCPCS | Procedure codes on procedures_performed and claim_lines |
| ANSI X12 837P | Claims table maps to 837P transaction segments |
| ANSI X12 835 | ERA parsing maps to claim_lines adjudication columns |
| ANSI X12 270/271 | Eligibility verification results stored on eligibility_checks |
| ANSI X12 278 | Prior authorisation requests and responses |
| HL7 FHIR R4 | Patient, Encounter, Procedure, CarePlan, Observation resources |
| SMART on FHIR | OAuth 2.0 API access |
| USCDI v3 | Patient demographics, problems, medications, notes |
| HIPAA | Audit log, access controls, encryption |
| PROMIS / NDI / ODI / DASH | Outcome measure instruments with scored results |
| FOTO | Functional outcomes benchmarking |
| ACA/FCLB SOAP Standards | SOAP note structure on encounters |
| Medicare LCD | Treatment plan documentation alignment |
| NPI | Provider and practice identifiers |
| ISO 8601 | All timestamps as TIMESTAMPTZ |

---

## Practice, Locations & Providers

```sql
CREATE TABLE practices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    slug TEXT NOT NULL UNIQUE,
    tax_id TEXT,
    npi TEXT,
    timezone TEXT NOT NULL DEFAULT 'UTC',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE locations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    practice_id UUID NOT NULL REFERENCES practices(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    address_line1 TEXT NOT NULL,
    address_line2 TEXT,
    city TEXT NOT NULL,
    state TEXT NOT NULL,
    postal_code TEXT NOT NULL,
    country TEXT NOT NULL DEFAULT 'US',
    phone TEXT,
    fax TEXT,
    place_of_service_code TEXT NOT NULL DEFAULT '11',
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_locations_practice ON locations(practice_id);

CREATE TABLE providers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    practice_id UUID NOT NULL REFERENCES practices(id) ON DELETE CASCADE,
    email TEXT NOT NULL UNIQUE,
    name TEXT NOT NULL,
    role TEXT NOT NULL CHECK (role IN (
        'chiropractor', 'physical_therapist', 'occupational_therapist',
        'slp', 'massage_therapist', 'assistant', 'aide',
        'receptionist', 'billing', 'admin'
    )),
    discipline TEXT CHECK (discipline IN (
        'chiropractic', 'pt', 'ot', 'slp', 'massage', 'multi'
    )),
    npi TEXT,
    license_number TEXT,
    license_state TEXT,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_providers_practice ON providers(practice_id);

CREATE TABLE provider_locations (
    provider_id UUID NOT NULL REFERENCES providers(id) ON DELETE CASCADE,
    location_id UUID NOT NULL REFERENCES locations(id) ON DELETE CASCADE,
    PRIMARY KEY (provider_id, location_id)
);
```

---

## Patients

```sql
CREATE TABLE patients (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    practice_id UUID NOT NULL REFERENCES practices(id) ON DELETE CASCADE,
    mrn TEXT NOT NULL,
    first_name TEXT NOT NULL,
    last_name TEXT NOT NULL,
    date_of_birth DATE NOT NULL,
    sex TEXT CHECK (sex IN ('male', 'female', 'other', 'unknown')),
    email TEXT,
    phone TEXT,
    phone_secondary TEXT,
    address_line1 TEXT,
    address_line2 TEXT,
    city TEXT,
    state TEXT,
    postal_code TEXT,
    country TEXT NOT NULL DEFAULT 'US',
    preferred_language TEXT DEFAULT 'en',
    emergency_contact_name TEXT,
    emergency_contact_phone TEXT,
    allergies TEXT[],
    medications TEXT[],
    medical_history TEXT[],
    referring_provider TEXT,
    referring_npi TEXT,
    preferred_provider_id UUID REFERENCES providers(id),
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (practice_id, mrn)
);

CREATE INDEX idx_patients_practice ON patients(practice_id);
CREATE INDEX idx_patients_name ON patients(practice_id, last_name, first_name);
CREATE INDEX idx_patients_dob ON patients(practice_id, date_of_birth);
```

---

## Insurance

```sql
CREATE TABLE insurance_plans (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    practice_id UUID NOT NULL REFERENCES practices(id) ON DELETE CASCADE,
    payer_name TEXT NOT NULL,
    payer_id TEXT NOT NULL,
    plan_type TEXT NOT NULL DEFAULT 'medical' CHECK (plan_type IN ('medical', 'workers_comp', 'auto', 'medicare', 'medicaid')),
    edi_payer_id TEXT,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE patient_insurances (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID NOT NULL REFERENCES patients(id) ON DELETE CASCADE,
    plan_id UUID NOT NULL REFERENCES insurance_plans(id),
    priority TEXT NOT NULL DEFAULT 'primary' CHECK (priority IN ('primary', 'secondary', 'tertiary')),
    subscriber_id TEXT NOT NULL,
    subscriber_name TEXT,
    group_number TEXT,
    effective_date DATE,
    termination_date DATE,
    copay_cents BIGINT,
    visits_authorised INT,
    visits_used INT DEFAULT 0,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_patient_insurance ON patient_insurances(patient_id);

CREATE TABLE eligibility_checks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_insurance_id UUID NOT NULL REFERENCES patient_insurances(id),
    checked_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    status TEXT NOT NULL CHECK (status IN ('active', 'inactive', 'error')),
    response_data JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_eligibility ON eligibility_checks(patient_insurance_id, checked_at DESC);

CREATE TABLE prior_authorisations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_insurance_id UUID NOT NULL REFERENCES patient_insurances(id),
    patient_id UUID NOT NULL REFERENCES patients(id),
    auth_number TEXT,
    status TEXT NOT NULL DEFAULT 'pending' CHECK (status IN (
        'pending', 'submitted', 'approved', 'denied', 'expired'
    )),
    visits_authorised INT,
    visits_used INT DEFAULT 0,
    start_date DATE,
    end_date DATE,
    cpt_codes TEXT[],
    icd10_codes TEXT[],
    clinical_rationale TEXT,
    submitted_at TIMESTAMPTZ,
    decided_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_prior_auth_patient ON prior_authorisations(patient_id);
CREATE INDEX idx_prior_auth_status ON prior_authorisations(status)
    WHERE status IN ('pending', 'submitted', 'approved');
```

---

## Scheduling

```sql
CREATE TABLE appointments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    location_id UUID NOT NULL REFERENCES locations(id),
    patient_id UUID NOT NULL REFERENCES patients(id),
    provider_id UUID NOT NULL REFERENCES providers(id),
    appointment_type TEXT NOT NULL DEFAULT 'treatment' CHECK (appointment_type IN (
        'initial_eval', 'treatment', 're_eval', 'discharge',
        'consultation', 'telehealth', 'follow_up'
    )),
    discipline TEXT NOT NULL DEFAULT 'chiropractic' CHECK (discipline IN (
        'chiropractic', 'pt', 'ot', 'slp', 'massage', 'multi'
    )),
    status TEXT NOT NULL DEFAULT 'scheduled' CHECK (status IN (
        'scheduled', 'confirmed', 'checked_in', 'in_treatment',
        'completed', 'cancelled', 'no_show'
    )),
    scheduled_start TIMESTAMPTZ NOT NULL,
    scheduled_end TIMESTAMPTZ NOT NULL,
    actual_start TIMESTAMPTZ,
    actual_end TIMESTAMPTZ,
    reason TEXT,
    notes TEXT,
    no_show_score REAL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_appts_location ON appointments(location_id, scheduled_start);
CREATE INDEX idx_appts_provider ON appointments(provider_id, scheduled_start);
CREATE INDEX idx_appts_patient ON appointments(patient_id, scheduled_start DESC);
```

---

## Encounters & SOAP Notes

```sql
CREATE TABLE encounters (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    appointment_id UUID REFERENCES appointments(id),
    patient_id UUID NOT NULL REFERENCES patients(id),
    provider_id UUID NOT NULL REFERENCES providers(id),
    location_id UUID NOT NULL REFERENCES locations(id),
    encounter_type TEXT NOT NULL DEFAULT 'treatment' CHECK (encounter_type IN (
        'initial_eval', 'treatment', 're_eval', 'discharge',
        'consultation', 'telehealth'
    )),
    discipline TEXT NOT NULL DEFAULT 'chiropractic',
    status TEXT NOT NULL DEFAULT 'in_progress' CHECK (status IN (
        'in_progress', 'completed', 'addendum', 'locked'
    )),
    -- SOAP structure
    subjective TEXT,
    objective TEXT,
    assessment TEXT,
    plan TEXT,
    -- Chiropractic-specific
    regions_adjusted TEXT[],
    technique TEXT,
    -- PT-specific
    therapeutic_minutes INT,
    units_billed INT,
    signed_by UUID REFERENCES providers(id),
    signed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_encounters_patient ON encounters(patient_id, created_at DESC);
CREATE INDEX idx_encounters_provider ON encounters(provider_id, created_at DESC);

CREATE TABLE encounter_diagnoses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    encounter_id UUID NOT NULL REFERENCES encounters(id) ON DELETE CASCADE,
    icd10_code TEXT NOT NULL,
    description TEXT NOT NULL,
    is_primary BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_enc_diagnoses ON encounter_diagnoses(encounter_id);
```

---

## Treatment Plans

```sql
CREATE TABLE treatment_plans (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID NOT NULL REFERENCES patients(id),
    provider_id UUID NOT NULL REFERENCES providers(id),
    discipline TEXT NOT NULL DEFAULT 'chiropractic',
    status TEXT NOT NULL DEFAULT 'active' CHECK (status IN (
        'active', 'completed', 'discontinued', 'expired'
    )),
    start_date DATE NOT NULL,
    end_date DATE,
    frequency TEXT,
    total_visits_planned INT,
    visits_completed INT DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tp_patient ON treatment_plans(patient_id);

CREATE TABLE treatment_goals (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    treatment_plan_id UUID NOT NULL REFERENCES treatment_plans(id) ON DELETE CASCADE,
    goal_type TEXT NOT NULL CHECK (goal_type IN (
        'short_term', 'long_term', 'functional'
    )),
    description TEXT NOT NULL,
    target_date DATE,
    status TEXT NOT NULL DEFAULT 'in_progress' CHECK (status IN (
        'in_progress', 'met', 'not_met', 'modified', 'discontinued'
    )),
    outcome_measure TEXT,
    baseline_score REAL,
    target_score REAL,
    current_score REAL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_goals_plan ON treatment_goals(treatment_plan_id);
```

---

## Procedures & Billing Codes

```sql
CREATE TABLE procedures_performed (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    encounter_id UUID NOT NULL REFERENCES encounters(id),
    patient_id UUID NOT NULL REFERENCES patients(id),
    provider_id UUID NOT NULL REFERENCES providers(id),
    cpt_code TEXT NOT NULL,
    modifier TEXT[],
    description TEXT NOT NULL,
    units INT NOT NULL DEFAULT 1,
    minutes INT,
    fee_cents BIGINT NOT NULL,
    notes TEXT,
    performed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_procedures_encounter ON procedures_performed(encounter_id);
CREATE INDEX idx_procedures_patient ON procedures_performed(patient_id, performed_at DESC);
CREATE INDEX idx_procedures_cpt ON procedures_performed(cpt_code);
```

---

## Outcome Measures

```sql
CREATE TABLE outcome_instruments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL UNIQUE,
    abbreviation TEXT NOT NULL UNIQUE,
    category TEXT NOT NULL CHECK (category IN (
        'functional', 'pain', 'disability', 'quality_of_life', 'general'
    )),
    score_range_min REAL NOT NULL DEFAULT 0,
    score_range_max REAL NOT NULL,
    higher_is_better BOOLEAN NOT NULL DEFAULT FALSE,
    mcid REAL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

INSERT INTO outcome_instruments (name, abbreviation, category, score_range_max, higher_is_better, mcid) VALUES
('Neck Disability Index', 'NDI', 'disability', 100, FALSE, 5),
('Oswestry Disability Index', 'ODI', 'disability', 100, FALSE, 6),
('DASH', 'DASH', 'disability', 100, FALSE, 10),
('PROMIS Physical Function', 'PROMIS-PF', 'functional', 100, TRUE, 4),
('PROMIS Pain Interference', 'PROMIS-PI', 'pain', 100, FALSE, 3),
('Visual Analog Scale', 'VAS', 'pain', 10, FALSE, 1.5),
('Numeric Pain Rating Scale', 'NPRS', 'pain', 10, FALSE, 2);

CREATE TABLE outcome_assessments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID NOT NULL REFERENCES patients(id),
    encounter_id UUID REFERENCES encounters(id),
    instrument_id UUID NOT NULL REFERENCES outcome_instruments(id),
    assessment_type TEXT NOT NULL CHECK (assessment_type IN (
        'intake', 'progress', 'discharge', 'follow_up'
    )),
    score REAL NOT NULL,
    responses JSONB,
    administered_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_outcomes_patient ON outcome_assessments(patient_id, administered_at DESC);
CREATE INDEX idx_outcomes_instrument ON outcome_assessments(instrument_id);
```

---

## Home Exercise Programs

```sql
CREATE TABLE exercises (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    practice_id UUID NOT NULL REFERENCES practices(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    category TEXT NOT NULL CHECK (category IN (
        'stretching', 'strengthening', 'balance', 'mobility',
        'core', 'cardio', 'functional', 'postural'
    )),
    body_region TEXT NOT NULL,
    instructions TEXT NOT NULL,
    video_url TEXT,
    image_url TEXT,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_exercises_practice ON exercises(practice_id);

CREATE TABLE exercise_programs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID NOT NULL REFERENCES patients(id),
    provider_id UUID NOT NULL REFERENCES providers(id),
    encounter_id UUID REFERENCES encounters(id),
    name TEXT NOT NULL DEFAULT 'Home Exercise Program',
    status TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'completed', 'discontinued')),
    instructions TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_hep_patient ON exercise_programs(patient_id);

CREATE TABLE exercise_program_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    program_id UUID NOT NULL REFERENCES exercise_programs(id) ON DELETE CASCADE,
    exercise_id UUID NOT NULL REFERENCES exercises(id),
    sets INT,
    reps INT,
    hold_seconds INT,
    frequency TEXT,
    notes TEXT,
    sort_order INT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_hep_items ON exercise_program_items(program_id);

CREATE TABLE exercise_adherence (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    program_id UUID NOT NULL REFERENCES exercise_programs(id),
    patient_id UUID NOT NULL REFERENCES patients(id),
    completed_date DATE NOT NULL,
    exercises_completed INT NOT NULL,
    exercises_total INT NOT NULL,
    pain_level INT CHECK (pain_level BETWEEN 0 AND 10),
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_adherence_program ON exercise_adherence(program_id, completed_date DESC);
```

---

## Insurance Claims

```sql
CREATE TABLE claims (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    encounter_id UUID NOT NULL REFERENCES encounters(id),
    patient_id UUID NOT NULL REFERENCES patients(id),
    insurance_id UUID NOT NULL REFERENCES patient_insurances(id),
    location_id UUID NOT NULL REFERENCES locations(id),
    claim_number TEXT,
    status TEXT NOT NULL DEFAULT 'draft' CHECK (status IN (
        'draft', 'scrubbed', 'submitted', 'accepted', 'rejected',
        'denied', 'paid', 'partially_paid', 'appealed', 'voided'
    )),
    total_charge_cents BIGINT NOT NULL DEFAULT 0,
    allowed_cents BIGINT,
    paid_cents BIGINT,
    patient_responsibility_cents BIGINT,
    denial_reason TEXT,
    denial_code TEXT,
    submitted_at TIMESTAMPTZ,
    adjudicated_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_claims_encounter ON claims(encounter_id);
CREATE INDEX idx_claims_patient ON claims(patient_id, created_at DESC);
CREATE INDEX idx_claims_status ON claims(status) WHERE status NOT IN ('paid', 'voided');

CREATE TABLE claim_lines (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    claim_id UUID NOT NULL REFERENCES claims(id) ON DELETE CASCADE,
    procedure_id UUID NOT NULL REFERENCES procedures_performed(id),
    line_number INT NOT NULL,
    cpt_code TEXT NOT NULL,
    modifier TEXT[],
    icd10_codes TEXT[] NOT NULL,
    description TEXT NOT NULL,
    units INT NOT NULL DEFAULT 1,
    charge_cents BIGINT NOT NULL,
    allowed_cents BIGINT,
    paid_cents BIGINT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_claim_lines ON claim_lines(claim_id);
```

---

## Payments & Audit

```sql
CREATE TABLE payments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID NOT NULL REFERENCES patients(id),
    location_id UUID NOT NULL REFERENCES locations(id),
    amount_cents BIGINT NOT NULL,
    payment_method TEXT NOT NULL CHECK (payment_method IN (
        'cash', 'credit_card', 'debit_card', 'check',
        'insurance_payment', 'account_credit'
    )),
    reference_number TEXT,
    claim_id UUID REFERENCES claims(id),
    processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_payments_patient ON payments(patient_id, created_at DESC);

CREATE TABLE audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    practice_id UUID NOT NULL,
    user_id UUID NOT NULL,
    action TEXT NOT NULL,
    resource_type TEXT NOT NULL,
    resource_id UUID NOT NULL,
    details JSONB,
    ip_address INET,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE TABLE audit_log_2026_h1 PARTITION OF audit_log
    FOR VALUES FROM ('2026-01-01') TO ('2026-07-01');
CREATE TABLE audit_log_2026_h2 PARTITION OF audit_log
    FOR VALUES FROM ('2026-07-01') TO ('2027-01-01');

CREATE INDEX idx_audit_practice ON audit_log(practice_id, created_at DESC);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id);

CREATE TABLE ai_analyses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    encounter_id UUID REFERENCES encounters(id),
    patient_id UUID REFERENCES patients(id),
    analysis_type TEXT NOT NULL CHECK (analysis_type IN (
        'soap_draft', 'coding_suggestion', 'prior_auth_rationale',
        'no_show_prediction', 'adherence_risk', 'lcd_compliance'
    )),
    content TEXT NOT NULL,
    score REAL,
    details JSONB,
    model_version TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_encounter ON ai_analyses(encounter_id);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Practice & Providers | 4 | practices, locations, providers, provider_locations |
| Patients | 1 | patients |
| Insurance | 4 | insurance_plans, patient_insurances, eligibility_checks, prior_authorisations |
| Scheduling | 1 | appointments |
| Encounters | 2 | encounters, encounter_diagnoses |
| Treatment Plans | 2 | treatment_plans, treatment_goals |
| Procedures | 1 | procedures_performed |
| Outcome Measures | 2 | outcome_instruments, outcome_assessments |
| Exercise Programs | 4 | exercises, exercise_programs, exercise_program_items, exercise_adherence |
| Claims | 2 | claims, claim_lines |
| Payments & Audit | 3 | payments, audit_log (partitioned), ai_analyses |
| **Total** | **26** | |

---

## Key Design Decisions

1. **Discipline-aware encounters** — `encounters.discipline` distinguishes chiropractic from PT/OT encounters. Chiropractic-specific fields (`regions_adjusted`, `technique`) and PT-specific fields (`therapeutic_minutes`, `units_billed`) coexist on the encounter table with nullable discipline-specific columns.

2. **Treatment plans with measurable goals** — `treatment_goals` links goals to outcome measure instruments with baseline, target, and current scores. This supports Medicare LCD documentation requirements showing measurable progress and functional improvement.

3. **Prior authorisation as a first-class entity** — `prior_authorisations` tracks the auth lifecycle (pending → submitted → approved/denied) with visit counts and CPT/ICD codes. The AI generates clinical rationale for the submission, reducing manual staff work.

4. **Outcome instruments as reference data** — `outcome_instruments` stores metadata for each standardised measure (NDI, ODI, PROMIS, VAS) including score ranges, direction, and MCID (minimal clinically important difference). `outcome_assessments` stores scored results linked to encounters for longitudinal trending.

5. **Exercise library and adherence tracking** — A reusable `exercises` library with video/image assets, `exercise_programs` assigned to patients, and `exercise_adherence` tracking daily completion rates. This supports predictive non-adherence detection.

6. **CPT-coded procedures with timed units** — `procedures_performed` stores CPT codes, modifiers, units, and minutes. PT billing requires accurate time tracking for timed codes (8-minute rule); the `minutes` column supports this.

7. **Claim scrubbing status** — The claims table includes a `scrubbed` status between `draft` and `submitted`, representing the step where the AI coding compliance assistant verifies documentation sufficiency before submission.

8. **No-show prediction score** — `appointments.no_show_score` stores the AI-predicted probability of a no-show, enabling reminder cadence adjustment. The score is computed from attendance, outcome, and communication signals.
