# Chiropractic/PT Management — Feature & Functionality Survey

> Candidate #324 · Researched: 2026-05-03

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| ChiroTouch | Cloud EHR + Practice Management | Commercial SaaS (quote) | https://www.chirotouch.com |
| ChiroFusion | Cloud EHR | Commercial SaaS (~$119–129/month) | https://www.chirofusion.com |
| SPRY (SpryPT) | Cloud EHR + RCM | Commercial SaaS ($150/NPI/month) | https://www.sprypt.com |
| WebPT | Cloud Practice Experience Management | Commercial SaaS (quote) | https://www.webpt.com |
| Jane App | Cloud Practice Management | Commercial SaaS (from $54/month) | https://jane.app |
| Noterro | Cloud Practice Management | Commercial SaaS (tiered) | https://www.noterro.com |
| PayDC | Cloud Chiro EHR | Commercial SaaS (quote) | https://www.paydc.com |
| ECLIPSE | Hybrid/Cloud EHR + PM | Commercial (quote) | https://www.ecl1pse.com |
| PtEverywhere | Cloud PT Practice Management | Commercial SaaS | https://www.pteverywhere.com |
| Cliniko | Cloud Practice Management | Commercial SaaS | https://www.cliniko.com |

---

## Feature Analysis by Solution

### ChiroTouch

**Core features**
- Customisable SOAP note templates with hot buttons and code bundles
- Multi-provider, multi-location appointment scheduling with colour coding
- Automated appointment reminders via email and text
- End-to-end insurance billing with clearinghouse connections (TriZetto, Change Healthcare)
- In-office and online payment processing (CT Payments)
- Patient intake forms (CT InForms) with digital signature capture
- Patient engagement module (CT Engage) for two-way messaging
- Reporting and analytics dashboard for scheduling and financial KPIs
- Macros and documentation shortcuts to reduce charting time

**Differentiating features**
- Rheo AI: built-in voice-to-SOAP AI assistant claiming up to 92% reduction in documentation time, included at no extra cost
- Largest chiropractic-specific install base in the US market, providing community and third-party ecosystem depth
- Fully integrated ecosystem (CT Engage, CT InForms, CT Payments) reducing need for external tools

**UX patterns**
- Desktop-first interface optimised for chiropractic front-desk and treatment room workflows
- Hot-button and template driven documentation minimises free-text entry
- Dashboard overview on login providing daily schedule at a glance
- Mobile access available but secondary to desktop experience

**Integration points**
- Clearinghouses: TriZetto, Change Healthcare
- Calendar: Google Calendar, Outlook
- Supplement prescribing: Fullscript
- AI voice: Retell AI (via third-party connector)
- No public REST API available; third-party integration via Keragon automation platform

**Known gaps**
- No public developer API — custom integrations require third-party middleware
- Expensive data export services reported (up to $200,000 in some cases)
- Report customisation reported as less flexible than desired
- Price point is a barrier for solo practices
- Occasional customer support response delays reported

**Licence / IP notes**
- Proprietary commercial software; no open-source components disclosed
- Rheo AI documentation engine is proprietary

---

### ChiroFusion

**Core features**
- 30-second SOAP note entry with automatic billing code integration
- Built-in clearinghouse (only chiro EHR with native clearinghouse, eliminating third-party billing)
- Appointment scheduling and patient management
- Insurance billing and claims management
- Patient portal for intake and communication
- Automated reminders
- Financial and clinical reporting

**Differentiating features**
- Only chiropractic EHR with a fully integrated clearinghouse — removes third-party billing service costs
- 30-second SOAP note entry positioned as fastest documentation in the category
- Pricing transparency: flat monthly rate starting at ~$119/month

**UX patterns**
- Streamlined, purpose-built for solo and small chiropractic practices
- Minimal training curve emphasised in marketing
- Web-based with mobile-accessible interface

**Integration points**
- Native clearinghouse removes most external billing integrations
- Limited disclosed third-party integrations compared to larger platforms

**Known gaps**
- Interface reported as challenging to navigate for users transitioning from other EHRs
- Limited billing automation depth for complex multi-payer practices
- Smaller ecosystem and fewer add-on integrations than ChiroTouch or WebPT
- Primarily chiro-focused; less suited for multi-discipline or PT workflows

**Licence / IP notes**
- Proprietary commercial software

---

### SPRY (SpryPT)

**Core features**
- AI Scribe for automated clinical documentation (reduces note time to ~2 minutes per encounter; included in all plans)
- Integrated EMR and billing with RCM
- Scheduling and patient management
- Prior authorisation automation (80% of workflow automated; add-on from $250/month)
- Claims management with 98–99% clean claim rate
- Patient portal and communications
- Outcomes tracking integration
- Telehealth module

**Differentiating features**
- AI Scribe included at no extra cost in every plan — lowest barrier to AI documentation
- Prior auth automation aligned with CMS's 2026 prior auth mandate, reducing denials by up to 75%
- Supports PT, OT, SLP, and chiropractic disciplines from a single platform
- Highly rated (4.8/5, 200+ reviews) as of 2026

**UX patterns**
- Positioned as automation-first — staff workflows designed around reducing manual steps
- Customisable documentation templates for different disciplines
- Dashboard emphasising financial KPIs and claim success rates

**Integration points**
- Integrated RCM/billing (no separate billing service needed for most practices)
- EHR interoperability for referral management
- Telehealth built in
- Integration breadth with third-party vendors not yet as deep as WebPT

**Known gaps**
- Relatively newer entrant; fewer enterprise references than ChiroTouch or WebPT
- Prior auth automation is a paid add-on, not fully inclusive
- Integration ecosystem smaller than WebPT's 60+ vendor network
- Less coverage for hospital-employed PT departments

**Licence / IP notes**
- Proprietary commercial software
- AI Scribe is proprietary; no open-source components disclosed

---

### WebPT

**Core features**
- Rehab-specific EMR documentation for PT, OT, and SLP
- Appointment scheduling and waitlist management
- Patient intake and home programme management
- Built-in standardised outcome measures (FOTO, PROMIS, NDI, Oswestry, DASH, and others)
- Real-time outcomes tracking and benchmarking
- Integrated billing and RCM module
- Payer-specific compliance documentation tools
- Patient portal with home exercise programme (HEP) delivery
- Analytics and business intelligence dashboards
- Telehealth module
- Marketing tools (reputation management, referral tracking)

**Differentiating features**
- Only platform in the category with a fully native, built-in outcomes tracking solution designed for rehab therapy
- Integrates with 60+ industry-leading vendors — deepest ecosystem in the PT space
- Practice Experience Management (PXM) positioning: unifies marketing, front office, clinical, billing, and admin in one product
- Strongest payer compliance tooling for Medicare, managed care, and value-based contracts
- MIPS/QPP reporting support built in

**UX patterns**
- Clinician-centric documentation flow with prompts guiding compliant note structure
- Progressive disclosure: basic notes for simple encounters, expanded tools for complex payer requirements
- Dashboard with scheduling, financials, and outcomes data on a single screen

**Integration points**
- 60+ vendor integrations including eClinicalWorks, MEDITECH, athenahealth, Veradigm, Redox, Worldpay
- HL7 ADT, BAR, and DFT transactions for hospital EHR interoperability
- REST API available for custom integrations
- Keragon and other middleware connectors supported

**Known gaps**
- Designed primarily for PT, OT, SLP; less suitable for chiropractic-specific documentation patterns
- Higher price point relative to standalone chiro tools
- Some users report billing module complexity for smaller practices
- Telehealth and marketing features can increase scope/cost beyond core clinical needs

**Licence / IP notes**
- Proprietary commercial software; acquired by Francisco Partners (private equity)
- No open-source components disclosed

---

### Jane App

**Core features**
- Online booking with customisable clinic-branded booking page
- Staff scheduling across multiple practitioners and locations
- Charting with 1,000+ customisable templates and SOAP note support
- AI Scribe for automated note generation (available in all plans)
- Intake forms with digital consent and pre-appointment questionnaires
- Integrated payment processing (Stripe, Square Terminal)
- Insurance billing and claims tracking
- Telehealth: 1:1 video included free; group telehealth as add-on (up to 12 clients)
- Two-way patient messaging and automated reminders
- Multi-discipline support: chiro, physio, massage, acupuncture, mental health, and more

**Differentiating features**
- Broadest discipline coverage in the category — one platform for multi-discipline wellness clinics
- Most aesthetically polished and intuitive interface in the category, frequently cited in user reviews
- Transparent, low-entry pricing from $54/month — accessible for solo practitioners and small clinics
- Group telehealth capability uncommon in this category

**UX patterns**
- Design-led interface with strong emphasis on practitioner and patient experience
- Client-facing booking flow optimised for conversion
- Streamlined onboarding with minimal configuration required out of the box
- Templates and Phrases system for fast, reusable charting content

**Integration points**
- Payment: Stripe, Square Terminal
- REST API available via Jane Developer Platform (developers.jane.app)
- API scoped to individual practitioner per clinic (multi-tenant architecture)
- Zapier/Make via ClinicSync Pro for third-party workflow automation
- Limited native EHR-to-EHR interoperability compared to WebPT

**Known gaps**
- Less depth in insurance billing automation compared to ChiroTouch or ChiroFusion for high-volume billing practices
- No built-in outcomes tracking (FOTO, PROMIS) — requires third-party add-on
- Limited prior authorisation support
- Not positioned for hospital-employed or large enterprise PT departments
- API documentation is newer; ecosystem of native integrations smaller than WebPT

**Licence / IP notes**
- Proprietary commercial software; Canadian company (Jane Software Inc.)
- No significant IP concerns identified

---

### Noterro

**Core features**
- Appointment scheduling with waitlist and cancellation fill automation
- SOAP charting with adaptive AI that learns practitioner's patterns
- Invoice creation and payment processing
- Insurance claim integration
- Patient-facing app (clinic-branded) for booking, payments, and forms
- Automated reminders with high customisability
- Multi-discipline support: chiro, massage, PT, and others

**Differentiating features**
- Adaptive charting AI that learns individual practitioner preferences over time — unique in the category
- Highly customisable automated reminder system (strongest no-show reduction tooling in the segment)
- Clinic-branded patient mobile app included
- Waitlist automation to fill cancellations automatically

**UX patterns**
- Mobile-first patient experience
- Minimal UI aimed at reducing administrative burden for small clinics
- Charting learns from past entries to pre-populate future notes

**Integration points**
- Insurance claim integrations built in
- Payment processing integrations
- Limited public API information; primary integrations via built-in connections

**Known gaps**
- Limited for high-volume insurance billing relative to ChiroFusion or SPRY
- Smaller billing automation depth
- Enterprise features (multi-location analytics, MIPS reporting) absent
- Fewer third-party integrations than WebPT or ChiroTouch

**Licence / IP notes**
- Proprietary commercial software

---

### PayDC

**Core features**
- Chiro-specific certified EHR developed with input from DCs and billing/coding professionals
- SOAP note documentation with compliance-focused templates
- Insurance billing and coding tools
- Care plan documentation and tracking
- Patient portal with remote intake form completion (real-time sync)
- Appointment scheduling

**Differentiating features**
- Developed with insurance auditors to build compliance depth into documentation from the ground up
- Real-time patient portal updates as patients complete forms remotely
- Positioning on Medicare and insurance audit resilience

**UX patterns**
- Compliance-centric workflow design
- Less focus on aesthetic polish; prioritises audit-defensible documentation

**Integration points**
- Limited disclosed third-party integrations
- No public API documented

**Known gaps**
- Frequently cited in reviews as difficult to navigate and slow
- Mobile access absent or very limited
- Not addressing broader PT/multi-discipline needs
- Sales/scheduling workflow described as awkward
- Customer feedback rates usability significantly below peers

**Licence / IP notes**
- Proprietary commercial software

---

### ECLIPSE

**Core features**
- Custom SOAP note creation and templating
- Integrated billing with compliance tools
- Document imaging
- Mail merge and reporting
- Scheduling and practice management
- Patient portal

**Differentiating features**
- Long track record (veteran platform with established compliance depth)
- Strong multi-specialty billing capabilities
- Document imaging integrated natively

**UX patterns**
- Dated desktop-era UI with high learning curve
- Deep configurability prioritised over ease of use
- Suited for established practices with trained staff

**Integration points**
- Traditional integrations with clearinghouses and billing services
- Limited modern API ecosystem

**Known gaps**
- UI widely described as dated and less intuitive than newer cloud-native tools
- Onboarding and training requirements high
- Limited mobile and telehealth capabilities
- API/interoperability depth below HL7 FHIR standards

**Licence / IP notes**
- Proprietary commercial software (Glenwood Systems)

---

### PtEverywhere

**Core features**
- Physical therapy-focused EMR and practice management
- Appointment scheduling and patient management
- SOAP and evaluation documentation templates
- Home exercise programme (HEP) with video delivery
- Patient portal with real-time communication
- Telehealth video visits
- Billing and claims management
- Outcome measures collection

**Differentiating features**
- Native HEP software with video exercise library integrated directly into the patient portal
- Patient portal with persistent communication thread (not just reminders)
- Strong mobile experience for both clinicians and patients

**UX patterns**
- Mobile-optimised for on-the-go clinicians
- HEP delivery designed for high patient engagement on mobile
- Streamlined intake and communication within the patient portal

**Integration points**
- API: appointment booking API in development (not fully released as of 2026)
- Third-party integration via ClinicSync Pro
- Clearinghouse connections for billing

**Known gaps**
- API not fully released; developers must rely on third-party connectors
- Less billing depth than dedicated RCM-focused platforms
- Smaller integration ecosystem than WebPT
- Limited reporting for multi-location enterprises

**Licence / IP notes**
- Proprietary commercial software

---

### Cliniko

**Core features**
- Appointment scheduling and calendar management
- Clinical notes with customisable templates
- Invoicing and payment processing
- Online bookings with patient-facing portal
- Telehealth video consultations
- Automated SMS and email reminders
- Multi-location and multi-practitioner support
- Reporting and analytics

**Differentiating features**
- Fully documented public REST API (docs.api.cliniko.com) — most developer-friendly platform in the category
- Strong multi-location support for growing clinics
- Clean, modern UI with quick onboarding

**UX patterns**
- Designed for broad allied health market; intuitive for practitioners with minimal training
- Simple booking flow with self-service patient portal
- REST API enables deep custom integration by developer teams

**Integration points**
- Full public REST API with OpenAPI reference at docs.api.cliniko.com
- Integrates with Zapier, ClinicSync Pro, and other middleware
- Payment processing via integrated payment gateway

**Known gaps**
- Less chiropractic/PT-specific documentation depth (SOAP, compliance templates) vs. chiro-focused tools
- No built-in outcomes tracking (FOTO, PROMIS)
- Limited native prior authorisation support
- Insurance billing less deep than US-focused chiro tools (Cliniko is Australian-founded)

**Licence / IP notes**
- Proprietary commercial software (Australian company, owned by MYOB Group)
- No significant IP concerns identified

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Appointment scheduling with automated reminders (SMS and email)
- SOAP note and clinical documentation with customisable templates
- Patient portal with online booking and intake forms
- Insurance billing and claims submission via clearinghouse
- Payment processing (in-office and online)
- Reporting and financial dashboards
- HIPAA-compliant data storage and transmission
- Multi-provider and multi-location support

### Differentiating Features
- AI-assisted clinical documentation (voice-to-SOAP or ambient scribe) — rapidly becoming table-stakes
- Built-in patient outcome measures tracking with benchmarking
- Prior authorisation automation aligned with CMS 2026 mandate
- Home exercise programme delivery with video libraries
- Integrated RCM with clean claim rates above 95%
- Telehealth with group video capability
- Adaptive charting that learns from practitioner habits
- Fully documented public REST API enabling third-party development

### Underserved Areas / Opportunities
- Real-time in-room AI transcription producing structured, payer-ready SOAP notes without post-encounter editing
- Predictive patient dropout and non-adherence detection before the patient disengages
- Automated prior authorisation with AI-generated supporting clinical rationale, not just routing
- Integrated AI coding assistant that validates CPT/ICD-10 accuracy before claim submission, not after denial
- Outcome measure–driven care plan adjustment suggestions (AI recommends treatment protocol changes based on FOTO/PROMIS trajectory)
- Patient engagement between visits: AI-generated personalised home exercise programmes with adherence monitoring
- Cross-platform interoperability: seamless HL7 FHIR data exchange with hospital EHRs, removing manual referral faxing
- Financial forecasting: predictive revenue analytics across payer mix, care plan completion rates, and recall patterns

### AI-Augmentation Candidates
- Voice-to-structured SOAP note generation (replaces keyboard documentation during the encounter)
- Automated prior authorisation drafting with clinical rationale extraction from notes
- Predictive non-adherence detection using attendance + outcome + communication signals
- Real-time CPT/ICD-10 compliance checker before claim submission
- AI-generated home exercise programmes personalised to diagnosis, progress, and patient capability
- Scheduling optimisation: AI-driven recall and open-slot fill based on care plan adherence predictions
- Natural language search across patient records for audit preparation

---

## Legal & IP Summary

All solutions surveyed are proprietary commercial software with no open-source licences. No patented features were identified in publicly available documentation, though AI documentation engines (Rheo AI in ChiroTouch, AI Scribe in SPRY and Jane) are proprietary. Cliniko and Jane App offer public REST APIs under standard developer terms. No copyright or licence compatibility concerns are anticipated for building a new open-source or AI-native tool in this category, provided that no code, trade secrets, or proprietary data schemas from incumbent platforms are incorporated. The ANSI X12 837/835 EDI standards, HL7 FHIR, ICD-10, and CPT code sets are publicly documented; CPT codes are licensed from the AMA and require a licence for commercial distribution.

---

## Recommended Feature Scope

**Must-have (MVP)**
- Appointment scheduling with automated SMS/email reminders and online booking
- SOAP/clinical documentation with customisable chiro and PT templates
- AI Scribe: real-time or post-encounter voice-to-structured SOAP note generation
- Insurance billing with clearinghouse submission and claim scrubbing
- Patient portal with intake forms, digital consent, and secure messaging
- HIPAA-compliant cloud infrastructure with role-based access control

**Should-have (v1.1)**
- Built-in standardised outcome measures (FOTO, PROMIS, NDI, Oswestry) with automated collection and benchmarking
- Home exercise programme delivery with video library and patient adherence tracking
- Prior authorisation automation with AI-generated clinical rationale
- Real-time CPT/ICD-10 coding compliance assistant pre-submission
- MIPS/QPP reporting data collection and export
- Public REST API with OpenAPI 3.1 specification for third-party integrations

**Nice-to-have (backlog)**
- Telehealth with 1:1 and group video sessions
- Predictive non-adherence detection with automated outreach triggers
- HL7 FHIR R4 patient data export for hospital EHR interoperability (21st Century Cures Act compliance)
- AI-driven scheduling optimisation (recall management, open-slot fill)
- Multi-location financial analytics and provider performance dashboards
- Supplement / nutritional protocol management (Fullscript-style integration)
