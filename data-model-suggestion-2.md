# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: Chiropractic/PT Management · Created: 2026-05-25

## Philosophy

Chiropractic and physical therapy documentation has a structured skeleton (SOAP notes, CPT-coded procedures, insurance claims) wrapped around variable clinical content. A chiropractic SOAP note emphasises spinal regions adjusted, technique used, and subluxation findings. A PT initial evaluation documents functional limitations, range of motion, strength grades, and special tests. A PT treatment note tracks timed procedures with the 8-minute rule. These discipline-specific structures change with practice style, payer requirements, and evolving documentation templates.

A hybrid model keeps the scheduling → encounter → claim → payment pipeline relational while storing discipline-specific clinical detail, outcome measure responses, exercise programs, and treatment plan goals as JSONB. This gives the application flexibility to render different SOAP templates per discipline and provider preference without schema migrations, while maintaining strict referential integrity for the financial pipeline.

The JSONB approach particularly suits the outcome measures domain: each instrument (NDI, ODI, PROMIS, DASH) has a different number of questions, scoring algorithm, and response format. Storing responses as JSONB on a unified assessment table handles this variation naturally.

**Best for:** Solo and small-group practices wanting fast setup with fewer tables, where providers use varied documentation templates across disciplines, and where the exercise program and outcome tracking structures need to evolve rapidly.

**Trade-offs:**
- **Pro:** 9 core tables vs. 26 in normalized — much simpler
- **Pro:** Discipline-specific SOAP templates as JSONB blueprints
- **Pro:** Outcome measure responses as JSONB — any instrument structure fits
- **Pro:** Exercise programs as self-contained JSONB documents
- **Pro:** Treatment plan goals and progress inline on patient record
- **Con:** SOAP note structure validation moved to application layer
- **Con:** Outcome trending requires JSONB path extraction
- **Con:** CPT code validation on JSONB procedures requires application logic
- **Con:** Reporting across variable JSONB structures is complex

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ICD-10-CM | Diagnosis codes in encounter JSONB |
| CPT / HCPCS | Procedure codes in encounter and claim JSONB |
| ANSI X12 837P | Claim JSONB maps to 837P segments |
| ANSI X12 835 | ERA data stored as JSONB on claims |
| ANSI X12 270/271 | Eligibility response in patient insurance JSONB |
| HL7 FHIR R4 | Patient, Encounter, CarePlan resources from relational + JSONB |
| HIPAA | Audit log kept relational |
| PROMIS / NDI / ODI | Outcome scores and responses in encounter JSONB |
| ACA/FCLB SOAP | SOAP structure in encounter JSONB |
| Medicare LCD | Treatment plan documentation in patient JSONB |
| ISO 8601 | All timestamps as TIMESTAMPTZ |

---

## Practice & Providers

```sql
CREATE TABLE practices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    slug TEXT NOT NULL UNIQUE,
    tax_id TEXT,
    npi TEXT,
    timezone TEXT NOT NULL DEFAULT 'UTC',
    settings JSONB NOT NULL DEFAULT '{}',
    -- settings example:
    -- {
    --   "locations": [
    --     {"id": "loc-uuid", "name": "Main Clinic", "address": {...}, "phone": "..."}
    --   ],
    --   "insurance_plans": [
    --     {"id": "plan-uuid", "payer_name": "Blue Cross", "payer_id": "BC001", "edi_payer_id": "...", "type": "medical"}
    --   ],
    --   "soap_templates": {
    --     "chiro_treatment": {"sections": ["subjective","vitals","palpation","regions","technique","assessment","plan"]},
    --     "pt_initial_eval": {"sections": ["subjective","history","rom","strength","special_tests","functional","assessment","goals","plan"]},
    --     "pt_treatment": {"sections": ["subjective","objective","procedures","assessment","plan"]}
    --   },
    --   "exercise_library": [
    --     {"id": "ex-uuid", "name": "Chin Tucks", "category": "postural", "body_region": "cervical",
    --      "instructions": "...", "video_url": "...", "sets": 3, "reps": 10, "hold_seconds": 5}
    --   ],
    --   "outcome_instruments": ["NDI", "ODI", "PROMIS-PF", "VAS", "NPRS"]
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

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
    credentials JSONB NOT NULL DEFAULT '{}',
    -- credentials example:
    -- {
    --   "discipline": "chiropractic", "npi": "1234567890",
    --   "license_number": "DC12345", "license_state": "CA",
    --   "location_ids": ["loc-uuid-1"],
    --   "specialties": ["sports", "rehabilitation"]
    -- }
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_providers_practice ON providers(practice_id);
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
    contact JSONB NOT NULL DEFAULT '{}',
    -- contact example:
    -- {
    --   "email": "jane@example.com", "phone": "555-0100",
    --   "address": {"line1": "123 Main", "city": "Portland", "state": "OR", "postal": "97201"},
    --   "emergency": {"name": "John Doe", "phone": "555-0102"},
    --   "preferred_language": "en"
    -- }
    medical_history JSONB NOT NULL DEFAULT '{}',
    -- medical_history example:
    -- {
    --   "allergies": ["ibuprofen"],
    --   "medications": ["acetaminophen PRN"],
    --   "conditions": ["lumbar_ddd", "cervical_radiculopathy"],
    --   "surgeries": ["L4-L5_microdiscectomy_2022"],
    --   "referring_provider": "Dr. Smith", "referring_npi": "1234567890"
    -- }
    insurance JSONB NOT NULL DEFAULT '[]',
    -- insurance example:
    -- [
    --   {"plan_id": "plan-uuid", "priority": "primary", "subscriber_id": "BC123",
    --    "group_number": "GRP456", "copay_cents": 3000,
    --    "visits_authorised": 24, "visits_used": 8, "effective_date": "2026-01-01"}
    -- ]
    treatment_plan JSONB,
    -- treatment_plan example:
    -- {
    --   "id": "tp-uuid", "discipline": "chiropractic", "status": "active",
    --   "start_date": "2026-04-01", "end_date": "2026-07-01",
    --   "frequency": "2x/week tapering to 1x/week",
    --   "total_visits_planned": 24, "visits_completed": 8,
    --   "goals": [
    --     {"type": "short_term", "description": "Reduce neck pain VAS from 7 to 4", "target_date": "2026-05-15",
    --      "measure": "VAS", "baseline": 7, "target": 4, "current": 5, "status": "in_progress"},
    --     {"type": "long_term", "description": "NDI score below 20%", "target_date": "2026-07-01",
    --      "measure": "NDI", "baseline": 42, "target": 20, "current": 30, "status": "in_progress"}
    --   ],
    --   "prior_auth": {"auth_number": "PA-2026-001", "visits_authorised": 24, "visits_used": 8,
    --                   "start_date": "2026-04-01", "end_date": "2026-07-01", "status": "approved"}
    -- }
    exercise_program JSONB,
    -- exercise_program example:
    -- {
    --   "id": "hep-uuid", "name": "Cervical Rehab HEP", "status": "active",
    --   "exercises": [
    --     {"id": "ex-uuid", "name": "Chin Tucks", "sets": 3, "reps": 10, "hold_seconds": 5, "frequency": "2x/day"},
    --     {"id": "ex-uuid-2", "name": "Scapular Retraction", "sets": 3, "reps": 15, "frequency": "1x/day"}
    --   ],
    --   "adherence": [
    --     {"date": "2026-05-24", "completed": 2, "total": 2, "pain_level": 4},
    --     {"date": "2026-05-25", "completed": 1, "total": 2, "pain_level": 5}
    --   ]
    -- }
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (practice_id, mrn)
);

CREATE INDEX idx_patients_practice ON patients(practice_id);
CREATE INDEX idx_patients_name ON patients(practice_id, last_name, first_name);
CREATE INDEX idx_patients_dob ON patients(practice_id, date_of_birth);
CREATE INDEX idx_patients_insurance ON patients USING GIN (insurance jsonb_path_ops);
```

---

## Appointments

```sql
CREATE TABLE appointments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    practice_id UUID NOT NULL REFERENCES practices(id),
    patient_id UUID NOT NULL REFERENCES patients(id),
    provider_id UUID NOT NULL REFERENCES providers(id),
    location_id UUID NOT NULL,
    appointment_type TEXT NOT NULL DEFAULT 'treatment' CHECK (appointment_type IN (
        'initial_eval', 'treatment', 're_eval', 'discharge',
        'consultation', 'telehealth', 'follow_up'
    )),
    discipline TEXT NOT NULL DEFAULT 'chiropractic',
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

## Encounters

```sql
CREATE TABLE encounters (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    appointment_id UUID REFERENCES appointments(id),
    patient_id UUID NOT NULL REFERENCES patients(id),
    provider_id UUID NOT NULL REFERENCES providers(id),
    location_id UUID NOT NULL,
    encounter_type TEXT NOT NULL DEFAULT 'treatment',
    discipline TEXT NOT NULL DEFAULT 'chiropractic',
    status TEXT NOT NULL DEFAULT 'in_progress' CHECK (status IN (
        'in_progress', 'completed', 'addendum', 'locked'
    )),
    soap JSONB NOT NULL DEFAULT '{}',
    -- soap for chiropractic treatment:
    -- {
    --   "subjective": "Patient reports 60% improvement in neck pain. Pain is 4/10 today, down from 7/10 at intake.",
    --   "objective": {
    --     "vitals": {"bp": "122/78", "pulse": 72},
    --     "palpation": {"findings": ["C5-C6 fixation", "upper trapezius hypertonicity bilateral"]},
    --     "rom": {"cervical_flexion": 45, "cervical_extension": 50, "cervical_rotation_l": 70, "cervical_rotation_r": 65},
    --     "regions_adjusted": ["C5", "C6", "T1"],
    --     "technique": "Diversified",
    --     "additional": ["therapeutic ultrasound cervical 8 min", "electrical stimulation 15 min"]
    --   },
    --   "assessment": "Cervical subluxation complex improving. ROM normalizing. Continue current treatment plan.",
    --   "plan": "Continue 2x/week. Re-evaluate in 2 weeks. Home exercises: chin tucks, scapular retractions."
    -- }
    --
    -- soap for PT initial evaluation:
    -- {
    --   "subjective": {"chief_complaint": "Low back pain radiating to left leg", "onset": "2026-04-15",
    --     "mechanism": "lifting injury at work", "pain_rating": 7, "functional_limitations": ["sitting >20min", "bending", "lifting >10lbs"]},
    --   "objective": {
    --     "rom": {"lumbar_flexion": 40, "lumbar_extension": 10, "lumbar_rotation_l": 20, "lumbar_rotation_r": 25,
    --             "slr_l": 45, "slr_r": 80},
    --     "strength": {"hip_flexion_l": 4, "hip_flexion_r": 5, "knee_extension_l": 4, "knee_extension_r": 5},
    --     "special_tests": {"slr_l": "positive_at_45", "slump_l": "positive", "prone_instability": "negative"},
    --     "functional": {"timed_up_and_go": 14.2, "sit_to_stand_30s": 8}
    --   },
    --   "assessment": "L4-5 disc herniation with L5 radiculopathy. Moderate functional limitations.",
    --   "goals": [
    --     {"type": "short_term", "description": "Reduce pain to 4/10", "timeframe": "4 weeks"},
    --     {"type": "long_term", "description": "Return to full work duties", "timeframe": "8 weeks"}
    --   ],
    --   "plan": "PT 2x/week for 8 weeks. McKenzie extension program. Core stabilization. HEP provided."
    -- }
    diagnoses JSONB NOT NULL DEFAULT '[]',
    -- diagnoses example:
    -- [
    --   {"icd10": "M54.12", "description": "Radiculopathy, cervical region", "primary": true},
    --   {"icd10": "M99.01", "description": "Segmental dysfunction, cervical region", "primary": false}
    -- ]
    procedures JSONB NOT NULL DEFAULT '[]',
    -- procedures example:
    -- [
    --   {"id": "proc-uuid", "cpt": "98941", "description": "CMT 3-4 regions", "units": 1,
    --    "fee_cents": 6500, "performed_at": "2026-05-25T10:00:00Z"},
    --   {"id": "proc-uuid-2", "cpt": "97140", "description": "Manual therapy", "units": 2,
    --    "minutes": 16, "fee_cents": 5000, "performed_at": "2026-05-25T10:15:00Z"},
    --   {"id": "proc-uuid-3", "cpt": "97110", "description": "Therapeutic exercise", "units": 2,
    --    "minutes": 18, "fee_cents": 5000, "performed_at": "2026-05-25T10:30:00Z"}
    -- ]
    outcomes JSONB NOT NULL DEFAULT '[]',
    -- outcomes example:
    -- [
    --   {"instrument": "NDI", "score": 30, "assessment_type": "progress",
    --    "responses": [3,2,4,3,2,3,3,2,3,3], "administered_at": "2026-05-25T09:50:00Z"},
    --   {"instrument": "VAS", "score": 4, "assessment_type": "progress",
    --    "administered_at": "2026-05-25T09:55:00Z"}
    -- ]
    signed_by UUID REFERENCES providers(id),
    signed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_encounters_patient ON encounters(patient_id, created_at DESC);
CREATE INDEX idx_encounters_provider ON encounters(provider_id, created_at DESC);
CREATE INDEX idx_encounters_diagnoses ON encounters USING GIN (diagnoses jsonb_path_ops);
CREATE INDEX idx_encounters_procedures ON encounters USING GIN (procedures jsonb_path_ops);
```

---

## Insurance Claims

```sql
CREATE TABLE claims (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    encounter_id UUID NOT NULL REFERENCES encounters(id),
    patient_id UUID NOT NULL REFERENCES patients(id),
    location_id UUID NOT NULL,
    claim_number TEXT,
    status TEXT NOT NULL DEFAULT 'draft' CHECK (status IN (
        'draft', 'scrubbed', 'submitted', 'accepted', 'rejected',
        'denied', 'paid', 'partially_paid', 'appealed', 'voided'
    )),
    payer JSONB NOT NULL DEFAULT '{}',
    -- payer example:
    -- {"plan_id": "plan-uuid", "payer_name": "Blue Cross", "edi_payer_id": "...",
    --  "subscriber_id": "BC123", "group_number": "GRP456"}
    service_lines JSONB NOT NULL DEFAULT '[]',
    -- service_lines example:
    -- [
    --   {"line": 1, "cpt": "98941", "modifiers": ["AT"], "icd10": ["M54.12","M99.01"],
    --    "description": "CMT 3-4 regions", "units": 1, "charge_cents": 6500,
    --    "allowed_cents": 4500, "paid_cents": 4500},
    --   {"line": 2, "cpt": "97140", "modifiers": ["59"], "icd10": ["M54.12"],
    --    "description": "Manual therapy", "units": 2, "charge_cents": 5000}
    -- ]
    total_charge_cents BIGINT NOT NULL DEFAULT 0,
    allowed_cents BIGINT,
    paid_cents BIGINT,
    patient_responsibility_cents BIGINT,
    denial JSONB,
    submitted_at TIMESTAMPTZ,
    adjudicated_at TIMESTAMPTZ,
    era_835 JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_claims_encounter ON claims(encounter_id);
CREATE INDEX idx_claims_patient ON claims(patient_id, created_at DESC);
CREATE INDEX idx_claims_status ON claims(status) WHERE status NOT IN ('paid', 'voided');
```

---

## Payments & Audit

```sql
CREATE TABLE payments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID NOT NULL REFERENCES patients(id),
    location_id UUID NOT NULL,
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
```

---

## Example Queries

### Full SOAP note for encounter

```sql
SELECT e.discipline, e.soap, e.diagnoses, e.procedures, e.outcomes
FROM encounters e
WHERE e.id = 'encounter-uuid';
```

### Outcome trending for patient

```sql
SELECT e.created_at::DATE AS visit_date,
       outcome->>'instrument' AS instrument,
       (outcome->>'score')::REAL AS score
FROM encounters e,
     jsonb_array_elements(e.outcomes) AS outcome
WHERE e.patient_id = 'patient-uuid'
  AND outcome->>'instrument' = 'NDI'
ORDER BY e.created_at;
```

### Treatment plan goal progress

```sql
SELECT p.first_name, p.last_name,
       goal->>'description' AS goal,
       goal->>'measure' AS measure,
       (goal->>'baseline')::REAL AS baseline,
       (goal->>'current')::REAL AS current,
       (goal->>'target')::REAL AS target,
       goal->>'status' AS status
FROM patients p,
     jsonb_array_elements(p.treatment_plan->'goals') AS goal
WHERE p.id = 'patient-uuid';
```

### Exercise adherence rate

```sql
SELECT (entry->>'date')::DATE AS day,
       (entry->>'completed')::INT AS done,
       (entry->>'total')::INT AS total,
       (entry->>'pain_level')::INT AS pain
FROM patients p,
     jsonb_array_elements(p.exercise_program->'adherence') AS entry
WHERE p.id = 'patient-uuid'
ORDER BY (entry->>'date')::DATE DESC
LIMIT 14;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Practice & Providers | 2 | practices (locations, plans, templates, exercises in JSONB), providers (credentials in JSONB) |
| Patients | 1 | patients (contact, history, insurance, treatment plan, exercises in JSONB) |
| Scheduling | 1 | appointments |
| Encounters | 1 | encounters (SOAP, diagnoses, procedures, outcomes in JSONB) |
| Claims | 1 | claims (payer, service lines, denial, ERA in JSONB) |
| Payments & Audit | 3 | payments, audit_log (partitioned) |
| **Total** | **9** | |

---

## Key Design Decisions

1. **SOAP notes as discipline-specific JSONB** — The `soap` column stores the entire clinical note as a JSONB document. Different disciplines use different templates: chiropractic notes have `regions_adjusted` and `technique`; PT evals have `rom`, `strength`, `special_tests`, and `functional` sections. Practice-level `soap_templates` drive the application's rendering; the JSONB stores whatever the template produced.

2. **Outcomes inline on encounters** — Each encounter's `outcomes` JSONB array stores scored assessments from any instrument (NDI, ODI, VAS, PROMIS). Responses are stored per-instrument as arrays matching the questionnaire item order. This eliminates separate outcome tables while keeping all clinical data for a visit in one document.

3. **Treatment plan on patient record** — The active treatment plan lives as JSONB on the patient, not as a separate table. Goals with baseline/current/target scores are inline. When a new treatment plan replaces the old, the old plan data is preserved in encounter history. This makes "show me the patient's current plan" a single row read.

4. **Exercise program on patient record** — The active HEP with exercise details and adherence history lives on the patient as JSONB. Adherence entries append to the array as patients log completions. The practice-level exercise library in `practices.settings` provides the master catalog.

5. **Procedures inline on encounters** — CPT-coded procedures with units, minutes, and fees live in the encounter's `procedures` JSONB. Each has a UUID for claim line cross-referencing. PT timed codes include `minutes` for 8-minute rule compliance.

6. **Insurance with visit tracking on patients** — Patient insurance coverage with `visits_authorised` and `visits_used` lives as JSONB on the patient. Each encounter update increments `visits_used`. Prior auth details are embedded in the treatment plan JSONB.

7. **Claim scrubbing in status flow** — Claims include a `scrubbed` status representing AI coding compliance verification before EDI submission.

8. **Audit log kept relational** — HIPAA audit trail remains a separate partitioned table, independent of clinical JSONB.
