# MediLink OS — Glossary

Domain terms used throughout the project, derived from the requirement documents.

---

### Patient

An individual who receives healthcare services at the hospital. Patients are identified by a unique ID and contact phone number (used for kiosk check-in). Each patient record includes demographics, contact information, and optionally an ABHA (Ayushman Bharat) health ID. Patients interact with the system through the kiosk (self check-in), the Patient Portal (web), and WhatsApp communications.

### Visit

A single encounter between a patient and a doctor within the hospital. A visit begins when the patient checks in and ends when the consultation is completed. Visits track status (WAITING, CONSULTING, COMPLETED, NO_SHOW, CANCELLED), queue position, wait time, and triage vitals.

### Clinical Note

A structured medical record generated for a visit, containing the doctor's clinical findings. Clinical notes follow the SOAP format and are initially created as DRAFT by the AI Scribe, then reviewed and signed by the doctor.

### SOAP

A structured format for clinical documentation: **S**ubjective (patient-reported symptoms), **O**bjective (observed findings and vitals), **A**ssessment (diagnosis and differentials), **P**lan (treatment plan and medications). The AI Scribe converts doctor voice transcripts into SOAP notes.

### Medication

A pharmaceutical product stocked in the hospital pharmacy. Each medication has a name, generic name, strength, form (tablet, capsule, injection), and optional National Drug Code (NDC). Medications are tracked in the catalog and linked to inventory items.

### Dispensing

The process of preparing and giving medication to a patient based on a prescription. Dispensing is recorded by a pharmacist with quantity, counseling notes, and is linked to the originating clinical note.

### Lab Order

A request from a doctor for a laboratory test to be performed on a patient. Lab orders follow a status workflow: PENDING → SPECIMEN_COLLECTED → IN_PROGRESS → COMPLETED → REVIEWED. Each order has a priority (ROUTINE, URGENT, STAT) and includes structured result data entered by the lab tech.

### Lab Report

The output of a completed lab test, containing raw data (numerical values), an AI-generated plain-English explanation of the results, and a severity classification (NORMAL, LOW, HIGH, CRITICAL). Lab reports are visible to doctors and patients after review.

### Billing Claim

A financial claim generated from a completed visit, aggregating charges for consultation, medications, lab tests, procedures, and ward stay. Claims follow a lifecycle: DRAFT → PENDING_REVIEW → SUBMITTED → APPROVED / PARTIALLY_APPROVED / REJECTED. The AI Billing Auditor evaluates claim rejection risk and flags missing documentation.

### Consent

A patient's formal authorization for a specific accessor (doctor, pharmacist, or wildcard) to access their health data at a defined access level (CLINICAL, MEDICATION, BILLING). Consents are cryptographically signed with HMAC-SHA256, have expiration times, and can be revoked by the patient. Emergency Break Glass overrides are available but audit-logged.

### Audit Log

An immutable, append-only record of all clinical and administrative actions performed in the system. Each entry captures the user ID, role, action code, affected patient, details, and timestamp. Audit logs support HIPAA compliance and are partitioned by month for performance.

### Ward

A physical department within the hospital containing multiple beds. Wards are categorized by type (ICU, ER, GENERAL, ISOLATION) and manage bed occupancy, housekeeping, and discharge workflows.

### AI Scribe

An AI-powered feature that converts a doctor's voice transcript into a structured SOAP clinical note. The AI Medical Scribe uses Groq's Llama models to extract subjective, objective, assessment, plan, and medications from the dictation.

### Clinical Assessment

An AI-generated analysis of patient symptoms and examination findings that produces differential diagnoses, ICD-10 codes, recommended investigations, and suggested medications. The Clinical Assessment is part of the Consultation Wizard workflow.

### Drug-Drug Interaction (DDI)

An evaluation of potential harmful interactions between medications prescribed to a patient. The DDI engine uses configurable rules to detect interactions and display severity levels (CRITICAL, HIGH, MEDIUM). Pharmacists can override DDI warnings with a documented reason.

### Consultation Wizard

A guided 5-step consultation workflow for doctors: Patient Info → Symptoms & Findings → AI Assessment → Medication Safety (DDI) → Finalize. Each step builds on the previous one to produce a complete clinical note.

### Triage

The process of prioritizing patients based on the severity of their condition. Triage is performed by nurses who capture vitals (BP, HR, temperature, SpO2) and set critical flags that influence queue position.

### Kiosk

A public self-service terminal where patients check in for their appointment using their phone number. The kiosk displays an estimated wait time and supports new patient registration.
