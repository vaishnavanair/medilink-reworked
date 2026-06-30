# Database Requirements — MediLink OS

## 1. ER Diagram (Mermaid)

```mermaid
erDiagram
    User ||--o{ Account : has
    User ||--o{ Session : has
    User |o--|| Patient : links
    User |o--|| Doctor : links
    Patient ||--o{ Visit : makes
    Patient ||--o{ LabOrder : receives
    Patient ||--o{ LabReport : receives
    Patient ||--o{ Message : receives
    Patient ||--o{ BlockchainRecord : owns
    Patient ||--o{ SnoozedReminder : has
    Patient ||--o{ PatientConsent : grants
    Patient ||--o| WardBed : occupies
    Patient ||--o{ VitalLog : has
    Doctor ||--o{ Visit : conducts
    Visit ||--o| ClinicalNote : has
    Visit ||--o{ LabOrder : includes
    Visit ||--o{ LabReport : includes
    Visit ||--o| BillingClaim : generates
    ClinicalNote ||--o{ DispensingRecord : fulfilled-by
    Medication ||--o{ InventoryItem : tracked-as
    BillingClaim ||--o{ BillingItem : contains
    BillingClaim ||--o{ PaymentRecord : receives
    StaffMember ||--o{ StaffShift : works
    User {
        string id PK
        string name
        string email UK
        string password
        datetime emailVerified
        string image
        enum AppRole role
        string department
        string patientId UK FK
        string doctorId UK FK
        datetime createdAt
        datetime updatedAt
    }
    Patient {
        string id PK
        string name
        datetime dob
        string phone UK
        string email
        string abhaId UK
        string bloodGroup
        datetime createdAt
        datetime updatedAt
    }
    Doctor {
        string id PK
        string name
        string specialization
        string department
        int consultationsToday
        boolean isOnBreak
        datetime createdAt
    }
    Visit {
        string id PK
        string patientId FK
        string doctorId FK
        enum VisitStatus status
        string reason
        int queuePosition
        datetime checkInAt
        datetime consultedAt
        datetime completedAt
        int waitTime
        boolean isLate
        boolean isCritical
        json vitals
    }
    ClinicalNote {
        string id PK
        string visitId UK FK
        string rawTranscript
        string subjective
        string objective
        string assessment
        string plan
        json medications
        string status
        boolean requiresPhysicianSignature
        string pharmacyStatus
        string assignedPharmacistId
        string assignedPharmacistName
        datetime createdAt
    }
    Medication {
        string id PK
        string name
        string genericName
        string ndc UK
        string strength
        string form
        string unit
        float price
        string schedule
        boolean isActive
        datetime createdAt
        datetime updatedAt
    }
    InventoryItem {
        string id PK
        string medicationId FK
        string batchNumber
        datetime expiryDate
        int quantityOnHand
        int reorderLevel
        string location
        boolean isActive
        datetime createdAt
        datetime updatedAt
    }
    DispensingRecord {
        string id PK
        string clinicalNoteId FK
        string medicationName
        int quantityDispensed
        string pharmacistId
        string pharmacistName
        string notes
        string patientCounseling
        datetime createdAt
    }
    LabOrder {
        string id PK
        string visitId FK
        string patientId FK
        string orderedBy
        string orderedByName
        string testName
        string priority
        enum LabOrderStatus status
        datetime specimenCollectedAt
        string collectedBy
        json resultData
        string notes
        string labReportId
        datetime reviewedAt
        string reviewedBy
        datetime createdAt
        datetime updatedAt
    }
    LabReport {
        string id PK
        string patientId FK
        string visitId FK
        string testName
        json rawData
        string plainEnglish
        enum ReportSeverity severity
        string recommendation
        boolean isViewed
        datetime createdAt
    }
    Message {
        string id PK
        string patientId FK
        enum MessageChannel channel
        string content
        enum DeliveryStatus deliveryStatus
        datetime sentAt
    }
    BillingClaim {
        string id PK
        string visitId UK FK
        float amount
        float discount
        float adjustedAmount
        enum ClaimStatus status
        string paymentStatus
        int rejectionRisk
        json missingDocs
        string tpaName
        string notes
        datetime submittedAt
        datetime resolvedAt
        datetime createdAt
    }
    BillingItem {
        string id PK
        string claimId FK
        string category
        string description
        string code
        int quantity
        float unitPrice
        float totalPrice
        datetime createdAt
    }
    PaymentRecord {
        string id PK
        string claimId FK
        string method
        float amount
        string reference
        string notes
        datetime paidAt
        datetime createdAt
    }
    BlockchainRecord {
        string id PK
        string patientId FK
        string recordType
        string recordHash
        string ipfsCid
        json sharedWith
        json accessLog
        datetime createdAt
    }
    AuditLog {
        string id PK
        string userId
        string userName
        string role
        string patientId
        string action
        json details
        datetime timestamp
    }
    HospitalMetric {
        string id PK
        datetime date
        int totalPatients
        int avgWaitTime
        int noShowCount
        int consultationCount
        float revenueProtected
        int experienceScore
    }
    WebhookLog {
        string id PK
        string provider
        json payload
        boolean processed
        string error
        datetime createdAt
    }
    SnoozedReminder {
        string id PK
        string patientId FK
        string medicationName
        string visitId
        datetime scheduledAt
        string status
        string channel
        datetime createdAt
    }
    PatientConsent {
        string id PK
        string patientId FK
        string accessorId
        enum AppRole accessorRole
        enum ConsentAccessLevel accessLevel
        text consentToken
        enum ConsentStatus status
        datetime expiresAt
        datetime createdAt
        datetime revokedAt
    }
    WardBed {
        string id PK
        string name UK
        enum BedType wardType
        enum BedStatus status
        boolean ventilator
        string notes
        string patientId UK FK
        datetime maintenanceStart
        string cleanerName
        boolean transporterAssigned
        int lastTurnaroundMins
        datetime createdAt
        datetime updatedAt
    }
    StaffMember {
        string id PK
        string name
        enum StaffRole role
        string department
        string phone
        string email UK
        string employeeCode UK
        boolean isActive
        datetime createdAt
        datetime updatedAt
    }
    StaffShift {
        string id PK
        string staffId FK
        string ward
        datetime shiftStart
        datetime shiftEnd
        enum ShiftStatus status
        string notes
        datetime createdAt
        datetime updatedAt
    }
    VitalLog {
        string id PK
        string patientId FK
        string recordedBy
        datetime measuredAt
        int bp_systolic
        int bp_diastolic
        int heartRate
        float glucose
        float weight
        int spo2
        float temperature
        string notes
        string source
        datetime createdAt
        datetime updatedAt
    }
```

---

## 2. Every Entity — Detailed Description

### 2.1 Core Identity Models

#### `User`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | Primary identifier |
| name | String? | nullable | Display name |
| email | String? | UNIQUE, nullable | Login identifier |
| password | String? | nullable | bcrypt hash |
| emailVerified | DateTime? | nullable | Email verification timestamp |
| image | String? | nullable | Avatar URL |
| role | AppRole (enum) | NOT NULL, default PATIENT | PATIENT, DOCTOR, ADMIN, NURSE, PHARMACIST, CASHIER, LAB_TECH |
| department | String? | nullable | e.g., "Cardiology", "Hospital Admin" |
| patientId | String? | UNIQUE, nullable FK→Patient | Links to Patient record |
| doctorId | String? | UNIQUE, nullable FK→Doctor | Links to Doctor record |
| createdAt | DateTime | NOT NULL, auto | |
| updatedAt | DateTime | NOT NULL, auto | |

**Assumptions:** The User model serves dual purpose: NextAuth identity AND role assignment. For production, consider splitting: keep NextAuth User for auth, add a `UserProfile` table with role, department, and links.

#### `Account` (NextAuth OAuth)
Standard NextAuth OAuth account table for linking OAuth providers (Google, Microsoft) to User records.

#### `Session` (NextAuth)
Standard NextAuth session table for database sessions (currently unused — JWT strategy is active).

#### `VerificationToken` (NextAuth)
Standard NextAuth verification token table for email verification and password reset.

---

#### `Patient`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| name | String | NOT NULL | Full name |
| dob | DateTime | NOT NULL | Date of birth |
| phone | String | UNIQUE | Primary contact for check-in, WhatsApp |
| email | String? | nullable | Optional email |
| abhaId | String? | UNIQUE | National ABHA (Ayushman Bharat) health ID |
| bloodGroup | String? | nullable | A+, B+, O+, etc. |
| createdAt | DateTime | NOT NULL, auto | |
| updatedAt | DateTime | NOT NULL, auto | |

**Assumptions:** Phone number is the primary patient identifier (used for kiosk check-in). ABHA ID is India-specific. For other regions, replace with National Health ID equivalent.

---

#### `Doctor`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| name | String | NOT NULL | |
| specialization | String | NOT NULL | e.g., "Cardiology" |
| department | String | NOT NULL | e.g., "Cardiology" |
| consultationsToday | Int | default 0 | Running counter, reset daily |
| isOnBreak | Boolean | default false | Break/lunch status |
| createdAt | DateTime | NOT NULL, auto | |

**Assumptions:** Doctor entity is separate from User because not all doctors have system login accounts. The User.doctorId FK links them when they do.

---

### 2.2 Visit / Operational Flow

#### `Visit`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| patientId | String | NOT NULL, FK→Patient | |
| doctorId | String | NOT NULL, FK→Doctor | |
| status | VisitStatus (enum) | default WAITING | WAITING, CONSULTING, COMPLETED, NO_SHOW, CANCELLED |
| reason | String? | nullable | Chief complaint |
| queuePosition | Int | NOT NULL | Sequential position for doctor |
| checkInAt | DateTime | NOT NULL, auto | |
| consultedAt | DateTime? | nullable | When consultation started |
| completedAt | DateTime? | nullable | When consultation ended |
| waitTime | Int? | nullable | Calculated minutes waited |
| isLate | Boolean | default false | Late arrival flag |
| isCritical | Boolean | default false | Critical/emergency flag |
| vitals | Json? | nullable | `{ bp, hr, temp, spo2 }` |

**Indexes:** `[status]`, `[doctorId, status]`

---

#### `VisitStatus` (enum)
`WAITING`, `CONSULTING`, `COMPLETED`, `NO_SHOW`, `CANCELLED`

---

### 2.3 Clinical Documentation

#### `ClinicalNote`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| visitId | String | UNIQUE, FK→Visit | One note per visit |
| rawTranscript | String | NOT NULL | Original doctor dictation |
| subjective | String? | nullable | AI-extracted: patient-reported symptoms |
| objective | String? | nullable | AI-extracted: observed findings, vitals |
| assessment | String? | nullable | AI-extracted: diagnosis |
| plan | String? | nullable | AI-extracted: treatment plan |
| medications | Json? | nullable | Array of `{ drugName, dosage, frequency, duration }` |
| status | String | default "DRAFT" | DRAFT, SIGNED |
| requiresPhysicianSignature | Boolean | default true | |
| pharmacyStatus | String | default "PENDING" | PENDING, PREPARING, READY, DISPENSED |
| assignedPharmacistId | String? | nullable | |
| assignedPharmacistName | String? | nullable | |
| createdAt | DateTime | NOT NULL, auto | |

---

### 2.4 Pharmacy

#### `Medication`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| name | String | NOT NULL | e.g., "Amlodipine 5mg" |
| genericName | String? | nullable | |
| ndc | String? | UNIQUE | National Drug Code |
| strength | String? | nullable | e.g., "5mg" |
| form | String? | nullable | Tablet, Capsule, Injection |
| unit | String | default "tablet(s)" | |
| price | Float | default 0 | |
| schedule | String? | nullable | Controlled substance class: None, II, III, IV, V |
| isActive | Boolean | default true | Soft delete marker |
| createdAt | DateTime | NOT NULL, auto | |
| updatedAt | DateTime | NOT NULL, auto | |

---

#### `InventoryItem`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| medicationId | String | NOT NULL, FK→Medication | |
| batchNumber | String? | nullable | |
| expiryDate | DateTime? | nullable | |
| quantityOnHand | Int | default 0 | Current stock count |
| reorderLevel | Int | default 10 | Threshold for low-stock alert |
| location | String? | nullable | Shelf location, e.g., "Shelf A-12" |
| isActive | Boolean | default true | |
| createdAt | DateTime | NOT NULL, auto | |
| updatedAt | DateTime | NOT NULL, auto | |

**Indexes:** `[medicationId]`, `[expiryDate]`

---

#### `DispensingRecord`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| clinicalNoteId | String | NOT NULL, FK→ClinicalNote | |
| medicationName | String | NOT NULL | Denormalized from ClinicalNote |
| quantityDispensed | Int | NOT NULL | |
| pharmacistId | String | NOT NULL | User ID of pharmacist |
| pharmacistName | String? | nullable | |
| notes | String? | nullable | |
| patientCounseling | String? | nullable | Counseling notes |
| createdAt | DateTime | NOT NULL, auto | |

**Indexes:** `[clinicalNoteId]`, `[pharmacistId]`

---

### 2.5 Laboratory

#### `LabOrder`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| visitId | String | NOT NULL, FK→Visit | |
| patientId | String | NOT NULL, FK→Patient | |
| orderedBy | String | NOT NULL | Doctor ID |
| orderedByName | String? | nullable | Denormalized doctor name |
| testName | String | NOT NULL | e.g., "Complete Blood Count (CBC)" |
| priority | String | default "ROUTINE" | ROUTINE, URGENT, STAT |
| status | LabOrderStatus (enum) | default PENDING | PENDING, SPECIMEN_COLLECTED, IN_PROGRESS, COMPLETED, REVIEWED |
| specimenCollectedAt | DateTime? | nullable | |
| collectedBy | String? | nullable | Staff who collected |
| resultData | Json? | nullable | Structured key-value results |
| notes | String? | nullable | |
| labReportId | String? | nullable | Manual FK to LabReport |
| reviewedAt | DateTime? | nullable | |
| reviewedBy | String? | nullable | |
| createdAt | DateTime | NOT NULL, auto | |
| updatedAt | DateTime | NOT NULL, auto | |

**Indexes:** `[visitId]`, `[patientId]`, `[status]`

---

#### `LabOrderStatus` (enum)
`PENDING`, `SPECIMEN_COLLECTED`, `IN_PROGRESS`, `COMPLETED`, `REVIEWED`

---

#### `LabReport`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| patientId | String | NOT NULL, FK→Patient | |
| visitId | String? | nullable, FK→Visit | |
| testName | String | NOT NULL | |
| rawData | Json | NOT NULL | Original lab values |
| plainEnglish | String? | nullable | AI-translated explanation |
| severity | ReportSeverity (enum) | default NORMAL | NORMAL, LOW, HIGH, CRITICAL |
| recommendation | String? | nullable | |
| isViewed | Boolean | default false | |
| createdAt | DateTime | NOT NULL, auto | |

**Indexes:** `[patientId]`, `[visitId]`

---

#### `ReportSeverity` (enum)
`NORMAL`, `LOW`, `HIGH`, `CRITICAL`

---

### 2.6 Communications

#### `Message`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| patientId | String | NOT NULL, FK→Patient | |
| channel | MessageChannel (enum) | default APP | WHATSAPP, SMS, APP, EMAIL |
| content | String | NOT NULL | Message body |
| deliveryStatus | DeliveryStatus (enum) | default SENT | SENT, DELIVERED, READ, FAILED |
| sentAt | DateTime | NOT NULL, auto | |

**Indexes:** `[patientId]`

---

#### `MessageChannel` (enum)
`WHATSAPP`, `SMS`, `APP`, `EMAIL`

#### `DeliveryStatus` (enum)
`SENT`, `DELIVERED`, `READ`, `FAILED`

---

### 2.7 Finance / Billing

#### `BillingClaim`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| visitId | String | UNIQUE, FK→Visit | One claim per visit |
| amount | Float | NOT NULL | Total billed amount |
| discount | Float | default 0 | Discount applied |
| adjustedAmount | Float? | nullable | Post-adjustment amount |
| status | ClaimStatus (enum) | default DRAFT | DRAFT, PENDING_REVIEW, SUBMITTED, APPROVED, PARTIALLY_APPROVED, REJECTED |
| paymentStatus | String | default "UNPAID" | UNPAID, PARTIALLY_PAID, PAID |
| rejectionRisk | Int? | default 0 | AI-calculated risk score (0-100) |
| missingDocs | Json? | nullable | AI-flagged missing documents array |
| tpaName | String? | nullable | Third-party administrator / insurer |
| notes | String? | nullable | |
| submittedAt | DateTime? | nullable | |
| resolvedAt | DateTime? | nullable | |
| createdAt | DateTime | NOT NULL, auto | |

---

#### `ClaimStatus` (enum)
`DRAFT`, `PENDING_REVIEW`, `SUBMITTED`, `APPROVED`, `PARTIALLY_APPROVED`, `REJECTED`

---

#### `BillingItem`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| claimId | String | NOT NULL, FK→BillingClaim, onDelete:Cascade | |
| category | String | NOT NULL | CONSULTATION, MEDICATION, LAB, PROCEDURE, WARD |
| description | String | NOT NULL | |
| code | String? | nullable | ICD-10, RxNorm, CPT code |
| quantity | Int | default 1 | |
| unitPrice | Float | NOT NULL | |
| totalPrice | Float | NOT NULL | |
| createdAt | DateTime | NOT NULL, auto | |

**Indexes:** `[claimId]`

---

#### `PaymentRecord`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| claimId | String | NOT NULL, FK→BillingClaim, onDelete:Cascade | |
| method | String | NOT NULL | CASH, CARD, INSURANCE |
| amount | Float | NOT NULL | |
| reference | String? | nullable | Transaction ID, check number |
| notes | String? | nullable | |
| paidAt | DateTime | NOT NULL, auto | |
| createdAt | DateTime | NOT NULL, auto | |

**Indexes:** `[claimId]`

---

### 2.8 Blockchain Health Locker

#### `BlockchainRecord`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| patientId | String | NOT NULL, FK→Patient | |
| recordType | String | NOT NULL | PRESCRIPTION, LAB_REPORT, SCAN |
| recordHash | String | NOT NULL | Simulated blockchain hash |
| ipfsCid | String? | nullable | IPFS content ID for decentralized storage |
| sharedWith | Json? | nullable | Array of doctor IDs with access |
| accessLog | Json? | nullable | Array of `{ accessedBy, timestamp }` |
| createdAt | DateTime | NOT NULL, auto | |

**Indexes:** `[patientId]`

**Assumption:** This is a simulated/virtual blockchain for health data locker. Implementation uses hashed records in PostgreSQL rather than an actual distributed ledger. Production should evaluate whether real blockchain (Hyperledger, Ethereum) or a simpler encrypted audit store is appropriate.

---

### 2.9 Audit & Compliance

#### `AuditLog`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| userId | String | NOT NULL | Who performed the action |
| userName | String? | nullable | Denormalized for retention |
| role | String? | nullable | User role at time of action |
| patientId | String? | nullable | Affected patient (if applicable) |
| action | String | NOT NULL | Action code (e.g., VIEW_CLINICAL_NOTE, DISPENSE_MEDS, EMERGENCY_CONSENT_BYPASS) |
| details | Json? | nullable | Action-specific context |
| timestamp | DateTime | NOT NULL, auto | |

**Indexes:** `[userId]`, `[patientId]`, `[timestamp]`

**Critical constraints:**
- **APPEND-ONLY:** Never update or delete records. This is an immutable ledger.
- **RETENTION:** Apply data retention policy (HIPAA requires 6 years, check local laws). Archive after retention period.
- **PARTITIONING:** Partition by month on `timestamp` for query performance and retention management.

---

### 2.10 Operational Intelligence

#### `HospitalMetric`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| date | DateTime | NOT NULL, auto | Snapshot date |
| totalPatients | Int | default 0 | |
| avgWaitTime | Int | default 0 | In minutes |
| noShowCount | Int | default 0 | |
| consultationCount | Int | default 0 | |
| revenueProtected | Float | default 0 | |
| experienceScore | Int | default 100 | 0-100 daily score |

**Indexes:** `[date]`

**Assumption:** Currently one snapshot per day. Production may need hourly snapshots or real-time metrics aggregation.

---

### 2.11 Notifications & Reminders

#### `WebhookLog`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| provider | String | NOT NULL | e.g., "TWILIO" |
| payload | Json | NOT NULL | Raw webhook body |
| processed | Boolean | default false | |
| error | String? | nullable | Error trace if processing failed |
| createdAt | DateTime | NOT NULL, auto | |

**Indexes:** `[processed]`

---

#### `SnoozedReminder`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| patientId | String | NOT NULL, FK→Patient | |
| medicationName | String | NOT NULL | |
| visitId | String? | nullable | |
| scheduledAt | DateTime | NOT NULL | When snooze expires and alarm fires |
| status | String | default "PENDING" | PENDING, EXPIRED, COMPLETED, CANCELLED |
| channel | String | default "WHATSAPP" | WHATSAPP, SMS |
| createdAt | DateTime | NOT NULL, auto | |

**Indexes:** `[status, scheduledAt]` (critical for scheduler performance)

---

### 2.12 Patient Consent

#### `PatientConsent`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| patientId | String | NOT NULL, FK→Patient | |
| accessorId | String | NOT NULL | Doctor/User ID, or "*" for wildcard |
| accessorRole | AppRole (enum) | NOT NULL | DOCTOR, PHARMACIST, etc. |
| accessLevel | ConsentAccessLevel (enum) | NOT NULL | CLINICAL, MEDICATION, BILLING |
| consentToken | String (text) | NOT NULL | HMAC-SHA256 hex digest |
| status | ConsentStatus (enum) | default ACTIVE | ACTIVE, REVOKED, EXPIRED |
| expiresAt | DateTime | NOT NULL | |
| createdAt | DateTime | NOT NULL, auto | |
| revokedAt | DateTime? | nullable | |

**Indexes:** `[patientId, status]`, `[accessorId, status]`

#### `ConsentAccessLevel` (enum)
`CLINICAL`, `MEDICATION`, `BILLING`

#### `ConsentStatus` (enum)
`ACTIVE`, `REVOKED`, `EXPIRED`

---

### 2.13 Ward / Bed Management

#### `WardBed`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| name | String | UNIQUE | e.g., "ICU-01" |
| wardType | BedType (enum) | NOT NULL | ICU, ER, GENERAL, ISOLATION |
| status | BedStatus (enum) | default AVAILABLE | AVAILABLE, OCCUPIED, MAINTENANCE, RESERVED |
| ventilator | Boolean | default false | |
| notes | String? | nullable | |
| patientId | String? | UNIQUE, nullable FK→Patient | Currently occupying patient |
| maintenanceStart | DateTime? | nullable | |
| cleanerName | String? | nullable | |
| transporterAssigned | Boolean | default false | |
| lastTurnaroundMins | Int? | nullable | Cleaning turnaround time |
| createdAt | DateTime | NOT NULL, auto | |
| updatedAt | DateTime | NOT NULL, auto | |

#### `BedType` (enum)
`ICU`, `ER`, `GENERAL`, `ISOLATION`

#### `BedStatus` (enum)
`AVAILABLE`, `OCCUPIED`, `MAINTENANCE`, `RESERVED`

---

### 2.14 Staff Management

#### `StaffMember`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| name | String | NOT NULL | |
| role | StaffRole (enum) | NOT NULL | NURSE, DOCTOR, PHARMACIST, WARD_AIDE, RECEPTIONIST, SECURITY, HOUSEKEEPING |
| department | String | NOT NULL | ICU, ER, Pharmacy |
| phone | String? | nullable | |
| email | String? | UNIQUE | |
| employeeCode | String | UNIQUE | |
| isActive | Boolean | default true | |
| createdAt | DateTime | NOT NULL, auto | |
| updatedAt | DateTime | NOT NULL, auto | |

#### `StaffRole` (enum)
`NURSE`, `DOCTOR`, `PHARMACIST`, `WARD_AIDE`, `RECEPTIONIST`, `SECURITY`, `HOUSEKEEPING`

---

#### `StaffShift`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| staffId | String | NOT NULL, FK→StaffMember | |
| ward | String | NOT NULL | ICU, General, ER |
| shiftStart | DateTime | NOT NULL | |
| shiftEnd | DateTime | NOT NULL | |
| status | ShiftStatus (enum) | default SCHEDULED | SCHEDULED, ON_DUTY, ON_BREAK, OFF_DUTY, ABSENT |
| notes | String? | nullable | |
| createdAt | DateTime | NOT NULL, auto | |
| updatedAt | DateTime | NOT NULL, auto | |

**Indexes:** `[staffId]`, `[shiftStart]`, `[ward]`

#### `ShiftStatus` (enum)
`SCHEDULED`, `ON_DUTY`, `ON_BREAK`, `OFF_DUTY`, `ABSENT`

---

### 2.15 Vital Logs (Time-Series)

#### `VitalLog`
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (cuid) | PK | |
| patientId | String | NOT NULL, FK→Patient | |
| recordedBy | String | NOT NULL | User ID of recorder |
| measuredAt | DateTime | NOT NULL, auto | Server-authoritative timestamp |
| bp_systolic | Int? | nullable | mmHg |
| bp_diastolic | Int? | nullable | mmHg |
| heartRate | Int? | nullable | bpm |
| glucose | Float? | nullable | mg/dL |
| weight | Float? | nullable | kg |
| spo2 | Int? | nullable | % oxygen saturation |
| temperature | Float? | nullable | Celsius |
| notes | String? | nullable | |
| source | String | default "SELF" | SELF, NURSE, DEVICE |
| createdAt | DateTime | NOT NULL, auto | |
| updatedAt | DateTime | NOT NULL, auto | |

**Indexes:** `[patientId, measuredAt]`, `[recordedBy]`

---

## 3. Relationships Summary

| From | To | Type | Via |
|------|----|------|-----|
| User | Patient | 1:1 optional | `User.patientId` |
| User | Doctor | 1:1 optional | `User.doctorId` |
| User | Account | 1:N | `Account.userId` |
| User | Session | 1:N | `Session.userId` |
| Patient | Visit | 1:N | `Visit.patientId` |
| Patient | LabOrder | 1:N | `LabOrder.patientId` |
| Patient | LabReport | 1:N | `LabReport.patientId` |
| Patient | Message | 1:N | `Message.patientId` |
| Patient | BlockchainRecord | 1:N | `BlockchainRecord.patientId` |
| Patient | SnoozedReminder | 1:N | `SnoozedReminder.patientId` |
| Patient | PatientConsent | 1:N | `PatientConsent.patientId` |
| Patient | WardBed | 1:1 | `WardBed.patientId` |
| Patient | VitalLog | 1:N | `VitalLog.patientId` |
| Doctor | Visit | 1:N | `Visit.doctorId` |
| Visit | ClinicalNote | 1:1 | `ClinicalNote.visitId` |
| Visit | LabOrder | 1:N | `LabOrder.visitId` |
| Visit | LabReport | 1:N | `LabReport.visitId` |
| Visit | BillingClaim | 1:1 | `BillingClaim.visitId` |
| ClinicalNote | DispensingRecord | 1:N | `DispensingRecord.clinicalNoteId` |
| Medication | InventoryItem | 1:N | `InventoryItem.medicationId` |
| BillingClaim | BillingItem | 1:N | `BillingItem.claimId` |
| BillingClaim | PaymentRecord | 1:N | `PaymentRecord.claimId` |
| StaffMember | StaffShift | 1:N | `StaffShift.staffId` |

---

## 4. Constraints

| Constraint Type | Definition |
|----------------|------------|
| Primary Keys | All models use `id String @id @default(cuid())` |
| Unique | `User.email`, `User.patientId`, `User.doctorId`, `Patient.phone`, `Patient.abhaId`, `Medication.ndc`, `WardBed.name`, `StaffMember.email`, `StaffMember.employeeCode`, `ClinicalNote.visitId`, `BillingClaim.visitId`, `WardBed.patientId` |
| Unique Composite | `Account.[provider, providerAccountId]`, `VerificationToken.[identifier, token]` |
| Foreign Keys | All relations defined with `@relation` |
| Cascade Delete | `User → Account` (onDelete: Cascade), `User → Session` (onDelete: Cascade), `BillingClaim → BillingItem` (onDelete: Cascade), `BillingClaim → PaymentRecord` (onDelete: Cascade) |
| NOT NULL | Critical fields listed per table above |
| Default Values | Enums, booleans, numbers as specified |

---

## 5. Indexes

| Table | Index | Type | Purpose |
|-------|-------|------|---------|
| Account | `[userId]` | B-tree | Fast user account lookup |
| Session | `[userId]` | B-tree | Fast user session lookup |
| Visit | `[status]` | B-tree | Queue filtering by status |
| Visit | `[doctorId, status]` | Composite B-tree | Doctor's current queue |
| LabOrder | `[visitId]` | B-tree | Lab orders per visit |
| LabOrder | `[patientId]` | B-tree | Lab orders per patient |
| LabOrder | `[status]` | B-tree | Lab workflow filtering |
| LabReport | `[patientId]` | B-tree | Patient reports lookup |
| LabReport | `[visitId]` | B-tree | Visit reports lookup |
| InventoryItem | `[medicationId]` | B-tree | Inventory by medication |
| InventoryItem | `[expiryDate]` | B-tree | Expiry tracking, FIFO picking |
| DispensingRecord | `[clinicalNoteId]` | B-tree | Dispensing per prescription |
| DispensingRecord | `[pharmacistId]` | B-tree | Pharmacist activity log |
| BillingItem | `[claimId]` | B-tree | Items per claim |
| PaymentRecord | `[claimId]` | B-tree | Payments per claim |
| BlockchainRecord | `[patientId]` | B-tree | Patient health locker |
| AuditLog | `[userId]` | B-tree | User activity audit |
| AuditLog | `[patientId]` | B-tree | Patient record audit trail |
| AuditLog | `[timestamp]` | B-tree | Time-range queries, partitioning key |
| HospitalMetric | `[date]` | B-tree | Daily metric lookup |
| WebhookLog | `[processed]` | B-tree | Unprocessed webhook queue |
| SnoozedReminder | `[status, scheduledAt]` | Composite B-tree | Scheduler query performance |
| PatientConsent | `[patientId, status]` | Composite B-tree | Active consents per patient |
| PatientConsent | `[accessorId, status]` | Composite B-tree | Consents granted to a user |
| StaffShift | `[staffId]` | B-tree | Staff shifts |
| StaffShift | `[shiftStart]` | B-tree | Schedule timeline |
| StaffShift | `[ward]` | B-tree | Ward coverage lookup |
| VitalLog | `[patientId, measuredAt]` | Composite B-tree | Patient vital trends |
| VitalLog | `[recordedBy]` | B-tree | Recorder activity |

---

## 6. Soft Deletes

**Observed:** No soft delete columns in any table. Records are hard-deleted or marked inactive via status flags.

**Recommended implementation:**
- Add `deletedAt DateTime?` nullable column to all entities where deletion is needed:
  - `Patient`, `Doctor`, `Medication`, `StaffMember`, `Message`
- All queries filter by `WHERE deletedAt IS NULL`
- This enables data recovery and audit trail preservation
- For legal/regulatory compliance, soft-delete is insufficient for PHI — implement data anonymization after retention period

---

## 7. Audit Tables

**Observed:** Dedicated `AuditLog` table for HIPAA compliance. No database triggers — audit writes are application-level.

**Recommended:**
- Add database triggers for critical tables (Patient, Visit, ClinicalNote) to automatically log INSERT/UPDATE/DELETE to an audit table or PostgreSQL's built-in audit extensions (pgaudit)
- Or use PostgreSQL LISTEN/NOTIFY for real-time audit event streaming
- Consider `system-versioned temporal tables` (PostgreSQL extension or application-level) for full historical data tracking on patient records

---

## 8. Migrations

**Observed:** Prisma migrations in `prisma/migrations/` with two migration files. Seed script in `prisma/seed.js`.

**Recommended:**
- Migration naming convention: `YYYYMMDD_HHMMSS_description` (e.g., `20260630_120000_add_vital_log_index`)
- Squash migrations before production deployment to reduce migration count
- Automated migration in CI:
  - `prisma migrate deploy` in production (safe, no prompts)
  - `prisma migrate dev` in development
- Migration rollback plan: restore from backup, apply fixed migration forward
- Seed data scripts for:
  - Development: demo accounts, sample patients, medications, lab tests
  - Staging: anonymized production snapshot
  - Production: essential configuration data (drug catalog, lab catalog, pricing) — never PHI
- Migration testing: run migrations against a copy of production schema before applying

---

## 9. Data Retention

| Data Type | Retention Period | Action After Retention |
|-----------|-----------------|----------------------|
| AuditLog | 6 years (HIPAA minimum) | Archive to cold storage, then delete |
| Patient records | Lifetime + 10 years after last visit | Anonymize (remove name, phone, email, ABHA ID) |
| Visit records | 6 years after visit | Anonymize patient linkage |
| ClinicalNote | 6 years after creation | Anonymize (keep structure, remove identifiable text) |
| VitalLog | 6 years | Aggregate into monthly averages, delete raw |
| Message | 2 years | Delete |
| WebhookLog | 90 days | Delete |
| SnoozedReminder | 1 year | Delete |
| BlockchainRecord | Lifetime | Keep (patient-owned) |
| Session | 30 days after expiry | Delete |

---

## 10. Performance Considerations

| Concern | Strategy |
|---------|----------|
| Queue query frequency | Doctor/Admin polls every 5s via Pusher. DB query only on Pusher event or poll. |
| AuditLog growth | Partition by month on `timestamp`. Daily aggregate in `HospitalMetric` for dashboard. |
| VitalLog time-series | Partition by month on `measuredAt`. Use materialized view for trend aggregation. |
| Message history | Archive messages > 6 months to cold storage (JSON export). |
| LabOrder status queries | Indexed by `status` and `patientId` — use composite index. |
| BillingClaim aggregation | Eager load `items` and `payments` with Prisma `include` to avoid N+1. |
| Scheduler queries | Index on `[status, scheduledAt]` is critical — poll runs every 15s. |
| Full-text search | Patient name, doctor name, medication name need full-text search capability. Consider PostgreSQL `tsvector` or external search (MeiliSearch, Elasticsearch). |
| Connection pooling | Current: `poolMax: 5`. Scale based on concurrent container instances. Rule of thumb: `poolMax = instances * 10`. |
| Query timeouts | `statement_timeout = 30s` in PostgreSQL to prevent runaway queries. |
| Prisma query logging | Enable `log: ['query', 'warn', 'error']` in development. Use `log: ['warn', 'error']` in production. |

---

## 11. Partitioning

**Recommended for these tables:**

### `AuditLog` — Partition by month
```sql
CREATE TABLE "AuditLog" (
  id TEXT, userId TEXT, action TEXT, patientId TEXT,
  details JSONB, "timestamp" TIMESTAMPTZ NOT NULL
) PARTITION BY RANGE ("timestamp");

CREATE TABLE "AuditLog_2026_06" PARTITION OF "AuditLog"
  FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');
-- Create new partition monthly via cron or pg_partman
```

### `VitalLog` — Partition by month
```sql
CREATE TABLE "VitalLog" (
  id TEXT, patientId TEXT, measuredAt TIMESTAMPTZ NOT NULL,
  heartRate INT, bp_systolic INT, ...
) PARTITION BY RANGE (measuredAt);
```

### `HospitalMetric` — Partition by quarter
Single-row-per-day table, but keeps growing. Partition by quarter for efficient aggregation queries.

---

## 12. Backup Strategy

| Backup Type | Frequency | Retention | Target |
|-------------|-----------|-----------|--------|
| Full database | Daily | 30 days | S3 / cloud storage |
| WAL archive | Continuous (every 5 min) | 7 days | S3 / cloud storage |
| Logical dump (pg_dump) | Weekly | 3 months | S3 / separate account |
| Schema-only dump | On migration | Permanent (in git) | Migration files in repo |

**Restore testing:** Full restore from backup should be tested monthly.

**Disaster recovery:** RPO = 5 minutes (WAL), RTO = 1 hour (restore from S3 + replay WAL).

For Neon (serverless PostgreSQL): built-in branching and point-in-time recovery available.

---

## 13. Multi-Tenant Considerations

**Observed:** Single-hospital deployment. No multi-tenant isolation.

**If multi-tenancy is required in the future:**

1. **Strategy:** Row-level security (RLS) via `hospital_id` column — already partially implemented with RLS migration.
2. **Implementation:**
   - Add `hospitalId` column to every business entity (Patient, Doctor, Visit, ClinicalNote, etc.)
   - Set `app.current_hospital_id` session variable via RLS context middleware
   - RLS policies automatically filter all queries: `WHERE hospital_id = current_setting('app.current_hospital_id')`
3. **Current codebase:** `rlsContext.js` already sets PostgreSQL session variables. The migration at `prisma/migrations/001_rls_policies.sql` exists but schema does not yet include `hospitalId` columns.
4. **Seeding:** Each hospital gets its own isolated demo data.

**Assumption:** Multi-tenancy is not required for the initial rewrite. The architecture should support it via RLS when needed.
