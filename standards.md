# Standards & API Reference

> Project: Chiropractic/PT Management · Generated: 2026-05-03

## Industry Standards & Specifications

### Regulatory & Compliance Frameworks

**HIPAA — Health Insurance Portability and Accountability Act**
- Standard body: U.S. Department of Health & Human Services (HHS)
- URL: https://www.hhs.gov/hipaa/index.html
- All patient health information (PHI) collected, stored, or transmitted by the platform must comply with HIPAA Privacy Rule (45 CFR Part 164 Subpart E) and Security Rule (45 CFR Part 164 Subpart C). Requires encryption at rest and in transit, role-based access controls, audit logging, and a signed Business Associate Agreement (BAA) with cloud vendors.

**21st Century Cures Act — Information Blocking Rule**
- Standard body: Office of the National Coordinator for Health IT (ONC)
- URL: https://www.healthit.gov/cures
- Federal law requiring healthcare providers (explicitly including chiropractic physicians) and health IT developers to make electronic health information (EHI) available without blocking, regardless of whether they use ONC-certified software. Non-compliance penalties reach up to $1 million per violation. Requires support for USCDI data export and SMART on FHIR patient access APIs.

**USCDI — United States Core Data for Interoperability**
- Standard body: ONC
- URL: https://www.healthit.gov/isa/united-states-core-data-interoperability-uscdi
- Standardised set of health data classes and elements required for nationwide interoperable exchange. USCDI v3 (current) defines mandatory data elements including patient demographics, medications, diagnoses (problems), allergies, clinical notes, immunisations, and vital signs. Chiropractic and PT EHRs subject to the information blocking rule must support USCDI data exchange.

**CARF International Accreditation Standards**
- Standard body: Commission on Accreditation of Rehabilitation Facilities (CARF)
- URL: https://carf.org/standards-and-resources
- Voluntary accreditation framework for rehabilitation facilities (outpatient PT, chiro, and medical rehabilitation). Software workflows must support documentation that meets CARF standards for outcomes measurement, care planning, and programme evaluation for clinics seeking or maintaining accreditation.

### Clinical Code Sets

**ICD-10-CM — International Classification of Diseases, 10th Revision, Clinical Modification**
- Standard body: WHO / U.S. CDC (NCHS)
- URL: https://www.cdc.gov/nchs/icd/icd-10-cm.htm
- Mandatory diagnosis coding system for all U.S. healthcare claims. Chiropractic encounters primarily use M-codes (musculoskeletal) and S-codes (injuries). The platform must support ICD-10-CM code lookup, code-to-documentation mapping, and validation against payer coverage policies.

**CPT — Current Procedural Terminology**
- Standard body: American Medical Association (AMA)
- URL: https://www.ama-assn.org/amaone/cpt-current-procedural-terminology
- AMA-licensed procedure code set required for all U.S. claims. Chiropractic manipulation: CPT 98940–98943; physical therapy evaluation: CPT 97161–97163; therapeutic exercises: CPT 97110; manual therapy: CPT 97140. CPT is copyright-protected; commercial distribution of CPT codes requires an AMA licence.

**HCPCS Level II — Healthcare Common Procedure Coding System**
- Standard body: CMS
- URL: https://www.cms.gov/medicare/coding-billing/healthcare-common-procedure-coding-system-hcpcs-codes
- Supplement to CPT for durable medical equipment (DME), orthotics, and supplies commonly prescribed by chiropractors and PT clinics. Required for claims involving DME or Medicare services.

### Claims & Billing EDI Standards

**ANSI ASC X12N 837P — Professional Health Care Claim**
- Standard body: Accredited Standards Committee (ASC) X12
- URL: https://www.x12.org/standards/healthcare-claim-professional/
- Federally mandated EDI format for submitting professional healthcare claims in the U.S. Used by chiropractors, physical therapists, and all outpatient rehabilitation providers. Paired with X12 835 (remittance advice) for electronic payment reconciliation. Claims validated with EDI scrubbing tools achieve below 5% error rates vs. ~19% for manual claims.

**ANSI ASC X12N 835 — Healthcare Claim Payment/Advice**
- Standard body: ASC X12
- URL: https://www.x12.org/standards/healthcare-claim-payment-advice/
- Electronic remittance advice standard returned by payers after claim adjudication. The platform must parse 835 files for automated payment posting and ERA/EOB reconciliation.

**ANSI ASC X12N 270/271 — Eligibility & Benefit Inquiry/Response**
- Standard body: ASC X12
- URL: https://www.x12.org
- Standard for real-time insurance eligibility verification before scheduling or treatment. Enables the platform to confirm patient coverage, co-pays, deductibles, and benefit limits directly with payers before each encounter.

**ANSI ASC X12N 278 — Prior Authorisation Request/Response**
- Standard body: ASC X12
- URL: https://www.x12.org
- EDI standard for prior authorisation transactions. CMS's 2026 prior auth mandate requires payers to respond to PA requests electronically within defined timeframes; the platform should support 278 transactions to automate PA submission.

### Interoperability Standards

**HL7 FHIR R4 — Fast Healthcare Interoperability Resources (Release 4)**
- Standard body: HL7 International
- URL: https://hl7.org/fhir/R4/
- The primary modern standard for healthcare data exchange via RESTful APIs. Supports JSON and XML resource representations. 96% of U.S. hospitals have adopted HL7/FHIR APIs. Chiropractic and PT platforms must expose FHIR R4 APIs to comply with ONC information blocking rules and to interoperate with hospital EHRs (Epic, Cerner, athenahealth). Key FHIR resources: Patient, Practitioner, Appointment, Encounter, Condition, Procedure, Observation, ClinicalNote, CarePlan.

**SMART on FHIR — SMART App Launch Framework v2.2**
- Standard body: HL7 International / SMART Health IT
- URL: https://hl7.org/fhir/smart-app-launch/
- Framework combining FHIR APIs with OAuth 2.0 and OpenID Connect for secure, standardised access to EHR data by third-party applications. Required by ONC for patient-facing API access under the Cures Act. Defines launch sequences, token scopes (e.g., patient/Observation.read), and FHIR-based context passing.

**HL7 v2.x — Legacy Health Level Seven Messaging**
- Standard body: HL7 International
- URL: https://www.hl7.org/implement/standards/product_brief.cfm?product_id=185
- Legacy messaging format still widely used in hospital EHR systems (ADT, BAR, DFT transactions). WebPT and other enterprise-facing PT platforms use HL7 v2 ADT messages for patient data transfer and billing integration with hospital systems. New builds should prefer FHIR R4 but must support HL7 v2 ingestion for hospital referral pipelines.

### Documentation & Data Quality Standards

**SOAP Note Standards — ACA / FCLB**
- Standard body: American Chiropractic Association (ACA) / Federation of Chiropractic Licensing Boards (FCLB)
- URL: https://www.acatoday.org; https://www.fclb.org
- Define compliant SOAP note structure for chiropractic documentation. Notes must demonstrate medical necessity with subjective complaint, objective findings, assessment, and plan elements. The platform's AI documentation engine must output notes conforming to these structural standards to be defensible in audits.

**LCD — Local Coverage Determinations (Medicare)**
- Standard body: CMS / Medicare Administrative Contractors (MACs)
- URL: https://www.cms.gov/medicare/coverage/coverage-determinations/local-coverage
- Define what clinical documentation must establish for chiropractic (e.g., active/corrective care) and physical therapy services to qualify for Medicare payment. The platform must include LCD-aligned documentation templates and validation prompts. Key chiro LCD: "Chiropractic Services" (various MACs).

**MIPS / QPP — Merit-Based Incentive Payment System**
- Standard body: CMS
- URL: https://qpp.cms.gov
- Quality Payment Program framework applicable to chiropractors and PT/OT/SLP clinicians treating more than 200 Medicare patients per year. Reporting spans four performance categories: quality, cost, improvement activities, and promoting interoperability. Payment adjustments up to ±9% for 2026. The platform must collect quality measures, export QRDA or claims-based formats, and support MIPS reporting workflows.

### Patient-Reported Outcome Measures

**PROMIS — Patient-Reported Outcomes Measurement Information System**
- Standard body: NIH
- URL: https://www.healthmeasures.net/explore-measurement-systems/promis
- NIH-funded standardised PRO instruments using computer adaptive testing (CAT) and static short forms. PROMIS Physical Function, Pain Interference, and Fatigue measures are widely used in PT and chiropractic outcomes programmes. Item banks are publicly available.

**FOTO — Focus on Therapeutic Outcomes**
- Standard body: FOTO Inc. (now part of Net Health)
- URL: https://www.nethealth.com/solutions/foto/
- Condition-specific functional status and outcomes measurement system widely used in outpatient PT and chiropractic. CMS-certified MIPS QCDR; NQF-endorsed. Provides risk-adjusted benchmarking across 125+ clinical research studies. Integration via FOTO API enables real-time outcomes submission and benchmarking.

**NDI — Neck Disability Index**
- Standard body: Vernon & Mior (1991); maintained in RehabMeasures Database
- URL: https://www.sralab.org/rehabilitation-measures/neck-disability-index
- 10-item patient-reported outcome measure specific to neck pain and disability; the most widely used PRO for the neck population in chiropractic and PT. Public domain; free to use.

**Oswestry Disability Index (ODI)**
- Standard body: Fairbank & Pynsent (2000)
- URL: https://www.rehab.mni.mcgill.ca/pdfs/OSWESTRY_DISABILITY_QUESTIONNAIRE.pdf
- 10-item PRO for low back pain disability; standard outcome measure in chiropractic and PT for spinal conditions. Multiple versions exist; Version 2.1a is commonly used in the US. Free to use in clinical practice.

### Security & Authentication Standards

**OAuth 2.0 — Authorization Framework**
- Standard body: IETF
- URL: https://oauth.net/2/ (RFC 6749)
- Industry-standard protocol for delegated authorization. Required for SMART on FHIR API access. All third-party integrations must use OAuth 2.0 token-based authorization.

**OpenID Connect 1.0 (OIDC)**
- Standard body: OpenID Foundation
- URL: https://openid.net/connect/
- Identity layer on top of OAuth 2.0 for user authentication. Required for SMART on FHIR EHR launch context. Enables single sign-on (SSO) across clinic applications.

**TLS 1.3 — Transport Layer Security**
- Standard body: IETF (RFC 8446)
- URL: https://www.rfc-editor.org/rfc/rfc8446
- Minimum encryption standard for all data in transit. HIPAA Security Rule requires encryption of PHI in transit; TLS 1.3 is the current required minimum for HIPAA-compliant healthcare APIs.

**NIST SP 800-66 — HIPAA Security Rule Guidance**
- Standard body: NIST
- URL: https://csrc.nist.gov/publications/detail/sp/800-66/rev-2/final
- Implementation guide for the HIPAA Security Rule. Defines administrative, physical, and technical safeguard requirements for covered entities and business associates, including access controls, audit logging, and incident response.

---

## Similar Products — Developer Documentation & APIs

### Cliniko
- **Description:** Cloud-based practice management platform for allied health (PT, chiro, massage, and others); Australian-founded, widely used in Australia, Canada, and UK with US market presence.
- **API Documentation:** https://docs.api.cliniko.com/openapi/reference/overview
- **SDKs/Libraries:** No official SDK; community libraries available via GitHub
- **Developer Guide:** https://docs.api.cliniko.com/
- **Standards:** REST/JSON; versioned API; OpenAPI documented
- **Authentication:** API key (Bearer token); per-account tokens

### Jane App Developer Platform
- **Description:** Multi-discipline practice management platform for small to mid-size health and wellness clinics; strong in North America.
- **API Documentation:** https://developers.jane.app/docs/getting-started
- **SDKs/Libraries:** No official SDK disclosed; REST-based integration
- **Developer Guide:** https://developers.jane.app/docs/getting-started
- **Standards:** REST/JSON; API scoped per practitioner per clinic (multi-tenant)
- **Authentication:** OAuth 2.0; per-practitioner authorization scopes

### WebPT Integrations / Interoperability
- **Description:** Leading PT-focused Practice Experience Management platform; 60+ vendor integrations; enterprise-grade rehab clinic tooling.
- **API Documentation:** https://www.webpt.com/integrations (partner integration via WebPT developer team)
- **SDKs/Libraries:** Not publicly disclosed; API available by arrangement
- **Developer Guide:** https://discover.webpt.com/docs/webpt (product knowledge overview)
- **Standards:** HL7 ADT/BAR/DFT; REST API available; FHIR interoperability in progress
- **Authentication:** OAuth 2.0 (for partner integrations)

### ChiroTouch Integrations
- **Description:** Largest chiropractic-specific EHR/practice management platform in the US; integrated ecosystem (CT Engage, CT InForms, CT Payments).
- **API Documentation:** No public API; third-party integration via Keragon (https://www.keragon.com/integrations/chirotouch)
- **SDKs/Libraries:** None publicly available
- **Developer Guide:** https://help.mychirotouch.com/
- **Standards:** Proprietary integration model; no public FHIR or REST API
- **Authentication:** N/A (no public API)

### PtEverywhere
- **Description:** PT-focused practice management and EMR with strong HEP delivery and patient portal capabilities.
- **API Documentation:** Appointment booking API in development; integration via ClinicSync Pro (https://clinicsyncpro.com/documentation)
- **SDKs/Libraries:** Not yet published
- **Developer Guide:** https://www.pteverywhere.com/practice-management-software/home-exercise-program-software
- **Standards:** REST (in development); third-party automation via ClinicSync
- **Authentication:** TBD (API in development)

### PhysiTrack
- **Description:** Cloud-based HEP and patient engagement platform for allied health; integrates with major EHRs as a specialist HEP add-on.
- **API Documentation:** Available to integration partners (not publicly published)
- **SDKs/Libraries:** Not publicly disclosed
- **Developer Guide:** https://www.physitrack.com/integrations
- **Standards:** REST/JSON; integrates with WebPT, Cliniko, and others
- **Authentication:** OAuth 2.0 for partner EHR integrations

### Net Health (FOTO Outcomes)
- **Description:** Rehabilitation outcomes measurement and analytics platform; includes FOTO outcomes system, widely used across outpatient PT and chiropractic.
- **API Documentation:** https://www.nethealth.com/solutions/foto/ (partner API available)
- **SDKs/Libraries:** Not publicly disclosed
- **Developer Guide:** Available to certified integration partners
- **Standards:** REST/JSON; NQF-endorsed measures; CMS QCDR-certified
- **Authentication:** OAuth 2.0 / API key for certified partners

### Keragon Healthcare Automation
- **Description:** No-code healthcare automation platform that provides API-like connectivity to EHRs (ChiroTouch, WebPT, Jane, and others) without a native public API.
- **API Documentation:** https://www.keragon.com/integrations
- **SDKs/Libraries:** No-code/low-code workflow builder
- **Developer Guide:** https://www.keragon.com/integrations/chirotouch
- **Standards:** REST/JSON via Keragon adapters; wraps proprietary EHR data
- **Authentication:** API key per integration; Keragon handles EHR authentication

---

## Notes

**HL7 FHIR Adoption Gap in Chiropractic:** Most chiropractic-specific EHRs (ChiroTouch, ChiroFusion, PayDC) do not expose public FHIR R4 APIs, lagging behind general medical EHRs. This creates a meaningful interoperability gap for multi-provider clinics that want data portability. An AI-native platform with native FHIR R4 support would be differentiated and compliant with the 21st Century Cures Act information blocking rules.

**CPT Licensing:** CPT procedure codes are copyright-protected by the AMA. Any commercial product displaying, distributing, or automating CPT codes must obtain an AMA CPT licence. Budget for this in the project's commercial model.

**Prior Authorisation Mandate (CMS 2026):** CMS finalized the Interoperability and Prior Authorization Final Rule (CMS-0057-F), requiring major payers to implement FHIR-based prior authorisation APIs (using the Da Vinci CRD and DTR FHIR IGs) by 2026. A platform that submits PA requests via FHIR-native APIs will be forward-compatible with this mandate and a material differentiator over incumbents using legacy X12 278 transactions alone.

**ANSI X12 Licensing:** Accessing the full normative X12 EDI transaction specifications requires a subscription from ASC X12 (x12.org). The high-level transaction descriptions are publicly documented via CMS and clearinghouse vendor guides.

**PROMIS Item Banks:** NIH PROMIS item banks are freely available for clinical and research use at no charge via healthmeasures.net. No licence is required for clinical administration.
