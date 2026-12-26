# Software Requirements Specification (SRS)

**Project:** Mewimed — Dental Medical Record Integral System
**Version:** 0.1 (kickstarter / draft)
**Status:** Draft
**Last updated:** 2026-12-26

---

## 1. Introduction

### 1.1 Purpose
The purpose of this project is to provide a comprehensive dental medical record system that allows dentists and administrative staff to efficiently manage care subjects, appointments, clinical notes, attachments, audit logs, and permissions. The system is designed to be modular, with a reusable common clinical core for other types of medical records and dentistry-specific modules (odontogram and treatments).

### 1.2 Motivation and delivery model

Mewimed exists because Argentina lacks a **Free/Libre Software** clinical record system
designed specifically for dental hospitals and dental practices. Comprehensive clinical
record systems for general hospitals (often described as a *historia clínica integral*)
have appeared in recent years and are being adopted in some centers, but:

- they are not tailored to dentistry;
- they are not genuinely Free/Libre Software: they are delivered through a
  private–public arrangement, paid for by the state, and although described as
  open-source, access to the source code must be requested (and, in the project owner's
  experience, such requests go unanswered).

The project aims to offer a genuinely free, modular, dental-capable alternative and to
avoid the state–private vendor model. The intended collaboration and funding model is:

1. **Develop as Free/Libre Software** — anyone may use, study, modify, and redistribute
   the source code under the project license.
2. **Request implementation at an institution** — a hospital, clinic, or other
   institution that wants to adopt the system requests its implementation.
3. **Donations and optional installation/maintenance fees** — donations are requested to
   sustain the project; installation and maintenance may be charged when the institution
   requires them.

### 1.3 Scope
The system is split into:

- **Common clinical core:** care subjects, appointments, encounters, users, clinical notes, diagnoses, procedures, clinical requests, attachments/files, audit, and permissions.
- **Dental modules:** odontogram and treatments (built on top of the core).

Module ownership is independent of delivery order: **Encounters are part of the common
clinical core and are delivered in v0.1.0**; **Appointments are also part of the
common clinical core**, even though they are not essential for the initial release and
will be developed later (v0.3.0) alongside the dental modules.

We will gradually develop the app, since im only one developer for now, i will prioritize the core clinical features first, and then add the dental modules. The frontend will be built in Angular and will consume JSON placeholder data until the backend API is ready.

v0.1.0:
- Care subject registry and clinical record profile.
- Encounter management and lifecycle, including clinical activity linked to encounters (common clinical core).
- User accounts with roles and permissions.
- Audit log of relevant actions.
- Notes and file attachments per care subject and encounter.
- Angular frontend backed by JSON placeholder data until the Java Spring Boot API is ready.

v0.2.0:
- Java Spring Boot backend with REST API endpoints for the core clinical features.

v0.3.0:
- Odontogram module with tooth-by-tooth charting and history tracking (dental module).
- Treatment plan modules (dental module).
- Appointment scheduling and status tracking (common clinical core, delivered later).
- Non-professional dental staff (like student assistants) can be added as users with limited permissions, they can "request" to create/edit care subject records, but a dentist must approve the changes before they are saved.

Out of scope (for now):
- Billing / invoicing.
- Insurance claim processing.
- Laboratory integrations.
- Native mobile apps.
- LLM-powered features (e.g., AI-assisted diagnosis or treatment recommendations).
- Waiting room queue display (calling screen for waiting-room TVs).
- Indirect communication logging (phone, email, correspondence, sending studies) as a separate `Communication`-like concept; use notes/attachments until a concrete requirement exists.
- FHIR resource implementation or full interoperability; FHIR R5 is only a conceptual reference for the clinical model.

### 1.4 Intended audience
Product owner, developers (Angular frontend, Spring Boot backend), QA, and dentists acting
as domain reviewers.

### 1.5 Definitions
| Term | Meaning |
|------|---------|
| CareSubject | Person receiving care, including preventive and diagnostic care (e.g., a dental cleaning) as well as treatment. Canonical term at every level; Spanish UI label: **Sujeto**. Formal health-informatics equivalent: *subject of care*; FHIR maps it to `Patient`. |
| Clinical core | Reusable domain layer: care subjects, appointments, encounters, users, clinical notes, diagnoses, procedures, clinical requests, attachments/files, audit, permissions. |
| Appointment | Scheduled slot for a care subject with a clinician; distinct from clinical care. It defines a planned date; it does not contain the clinical record of the encounter. |
| Encounter | Period during which one or more practitioners interact with a care subject for the purpose of providing clinical care, from a dental cleaning to a suture. It may be planned (`planned`) or actual, in person or virtual, and may involve multiple participants and locations. It is the umbrella connecting clinical notes, diagnoses, procedures, clinical requests, and attachments. |
| Encounter class | Classification of the encounter setting/context, e.g., ambulatory/outpatient, emergency, home health, inpatient, virtual. Values are configurable; dental care uses ambulatory by default. |
| Encounter status | Lifecycle state of the encounter (`planned`, `in-progress`, `on-hold`, `discharged`, `completed`, `cancelled`, `discontinued`, `entered-in-error`, `unknown`), separate from the care subject's workflow state. |
| Subject status | Workflow state of the care subject in relation to the encounter (e.g., `arrived`, `triaged`, `receiving-care`, `waiting`, `departed`, `on-leave`); configurable, with local values such as `left-without-being-seen` allowed. |
| Reception / administrative intake / check-in | Administrative step where staff receive the care subject and create or update their `CareSubject` data (identity, contact, coverage, consents as applicable). It is **not** a clinical `Encounter` and **not** an `Admission`; it is recorded through `CareSubject` updates and appointment/encounter workflow state (e.g., arrival/waiting). Spanish UI label: **Recepción**. |
| Admission | Optional `Encounter` component describing formal admission/entry into a healthcare service or facility (e.g., inpatient stay or day procedure): pre-admission identifier, origin, admission source, re-admission, destination, and discharge disposition. It does **not** mean reception, registration, check-in, or administrative data entry; it is typically absent for routine outpatient dental care. |
| Encounter history | Chronological record of significant changes to an encounter over time (e.g., status, class, subject status, periods). It is not a new encounter and is distinct from the security audit log (`AuditEntry`). |
| Clinical note | Timestamped, attributed note attached to an encounter; immutable once saved, with edits creating revisions. |
| Diagnosis | General diagnosis or clinical impression attached to an encounter, with a role such as admission or discharge diagnosis. |
| Procedure | Clinical action that was actually performed (e.g., cleaning, extraction) during an encounter. |
| Clinical request | Request to another professional or service, such as a referral or a complementary study order. |
| Attachment | File linked to a care subject and optionally to an encounter or other record. |
| Odontogram | Tooth-by-tooth chart of a care subject's dental condition. |
| Treatment | Planned or performed dental procedure attached to a care subject/odontogram. |
| Placeholder data | Static JSON fixtures used by the frontend during development. |

---

## 2. Overall Description

### 2.1 Product perspective
Greenfield system. Frontend and backend are developed in parallel; the Angular app consumes
JSON fixtures shaped like the planned API contracts.

### 2.2 User classes and characteristics
- **Dentist / clinician:** manages care subjects, appointments, encounters, notes, odontogram, treatments.
- **Administrative staff:** manages care subjects, appointments, and user accounts.
- **Administrator:** manages permissions, users, and audit review.

### 2.3 Operating environment
- Browser-based web application (modern evergreen browsers).
- Frontend: latest Angular.
- Backend (planned): Java Spring Boot REST API + relational database.

### 2.4 Design constraints
- Clinical core must remain domain-agnostic so it can be reused outside dentistry.
- Odontogram and treatments must be pluggable modules, not baked into the core.
- Frontend must run against mock JSON data until the backend is available.

### 2.5 Assumptions and dependencies
- Backend API contracts will be defined alongside frontend JSON fixtures.
- Authentication mechanism is TBD (Spring Security likely).

---

## 3. Functional Requirements

Priority scale: **M** = Must, **S** = Should, **C** = Could.

### 3.1 Common clinical core

#### Care Subjects
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-CS-01 | Create, view, edit, and archive care subject records. | M |
| FR-CS-02 | Store personal data (name, ID, birth date, contact, address). | M |
| FR-CS-03 | Store medical alerts/allergies and background medical history. | M |
| FR-CS-04 | Search and filter care subjects by name, ID, or contact. | M |
| FR-CS-05 | Allow reception/administrative check-in to create or update care subject data without creating a clinical encounter or an admission record. | M |

#### Appointments
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-APT-01 | Schedule appointments with care subject, clinician, date/time, and reason. | M |
| FR-APT-02 | Track status: scheduled, confirmed, completed, cancelled, no-show. | M |
| FR-APT-03 | Day/week calendar view. | S |
| FR-APT-04 | Prevent or warn on overlapping appointments for the same clinician. | S |
| FR-APT-05 | Link a fulfilled appointment to one or more encounters; a cancelled or no-show appointment does not create an encounter automatically. | M |

#### Encounters
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-ENC-01 | Create, view, update, and cancel encounters for a care subject, including walk-in encounters without an appointment. | M |
| FR-ENC-02 | Create encounters in `planned` status for pre-admission or planned care, independent of appointments. | M |
| FR-ENC-03 | Delete a preliminary planned encounter that did not take place, or set its status to `cancelled` when the record has clinical or administrative relevance. | M |
| FR-ENC-04 | Record one or more encounter class values (e.g., ambulatory/outpatient, emergency, home health, inpatient, virtual); values are configurable and UI defaults are configurable, with ambulatory preselected by default for dental care. | M |
| FR-ENC-05 | Record encounter priority, type, and service type as separate classification attributes, not mutually exclusive encounter subclasses. | M |
| FR-ENC-06 | Track required encounter status through its lifecycle: `planned`, `in-progress`, `on-hold`, `discharged`, `completed`, `cancelled`, `discontinued`, `entered-in-error`, `unknown`. | M |
| FR-ENC-07 | Track subject status separately from encounter status using configurable values (e.g., `arrived`, `triaged`, `receiving-care`, `waiting`, `departed`, `on-leave`, or local values such as `left-without-being-seen`). | M |
| FR-ENC-08 | Support multiple participants with role and participation period, multiple locations with status/form/period, and virtual service details for virtual encounters; physical location is optional for virtual encounters. | M |
| FR-ENC-09 | Record planned start/end, actual start/end period, and length of the encounter. | M |
| FR-ENC-10 | Allow configuring default values and visible/required fields per institution; keep setting-specific fields optional/nullable when not applicable. | S |
| FR-ENC-11 | Link an encounter to zero or more appointments, and allow encounters to exist without an appointment. | M |
| FR-ENC-12 | Record medical and clinical reasons for the encounter, diagnoses with roles (e.g., admission, discharge, billing), and requests that initiated the encounter (`basedOn`). | M |
| FR-ENC-13 | Link a performed procedure to the encounter during which it occurred; link an encounter to a care plan or request that originated it. | M |
| FR-ENC-14 | Support hierarchical parent/child encounters (`partOf`), optional grouping via episode of care, and optional care team references; keep grouping extensions optional until a concrete workflow needs them. | S |
| FR-ENC-15 | Support an optional admission component (pre-admission identifier, origin, admission source, re-admission, destination, discharge disposition) only for formal admission/entry into a healthcare service or facility (e.g., inpatient stay or day procedure); do not use it for reception/registration/check-in and do not require it for routine outpatient encounters. | S |
| FR-ENC-16 | Apply cancellation semantics correctly: arrived, waited, and left without being seen yields `status = cancelled` with `subjectStatus = departed` or a local equivalent; care begun but not completed yields `discontinued`; clinically completed care yields `discharged` or `completed`. | M |
| FR-ENC-17 | Record significant encounter lifecycle changes (status, class, subject status, periods) as encounter history, separate from the security audit log. | S |
| FR-ENC-18 | Do not represent reception/registration/check-in as a clinical encounter or as an admission; reflect the care subject's arrival/waiting state through the appointment and/or encounter subject status, and start the clinical encounter when care begins. | M |

#### Diagnoses, Procedures, and Clinical Requests
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-DIA-01 | Record diagnoses or clinical impressions linked to an encounter, including their role within the encounter. | M |
| FR-DIA-02 | Link diagnoses to the care subject's clinical record and update them through revisions rather than silent overwrites. | M |
| FR-PRO-01 | Record procedures actually performed, linked to the encounter during which they occurred and optionally to a catalog item and generic site/description. | M |
| FR-PRO-02 | Distinguish planned treatment items from performed procedures; do not record a request or a study result as a performed procedure. | M |
| FR-REQ-01 | Create clinical requests for referrals or complementary study orders, including type, destination, reason, requester, date, and status. | S |
| FR-REQ-02 | Link a clinical request to the care subject and optionally to the encounter where it was created. | S |
| FR-REQ-03 | Record a study result as a report or attachment, not as a procedure. | M |

#### Users & Permissions
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-USR-01 | User accounts with login/logout. | M |
| FR-USR-02 | Role-based permissions (admin, dentist, staff). | M |
| FR-USR-03 | Access to features and data restricted by role. | M |
| FR-USR-04 | Password reset / account recovery. | S |

#### Notes
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-NOT-01 | Add timestamped clinical notes linked to an encounter and thereby to the care subject's record. | M |
| FR-NOT-02 | Notes attribute author and are immutable once saved (edits create revisions). | S |

#### Files
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-FIL-01 | Upload files (images, PDFs) attached to a care subject and optionally to an encounter or other record. | M |
| FR-FIL-02 | View/download attachments with metadata (type, date, author). | M |

#### Audit
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-AUD-01 | Log create/update/delete actions with user, entity, and timestamp. | M |
| FR-AUD-02 | Admins can filter and review the audit trail. | S |

### 3.2 Dental modules

#### Odontogram
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-ODO-01 | Display adult and pediatric odontograms. | M |
| FR-ODO-02 | Record per-tooth findings (caries, restorations, missing, etc.). | M |
| FR-ODO-03 | Track odontogram history over time. | S |
| FR-ODO-04 | Link findings to treatments. | S |

#### Treatments
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-TRT-01 | Create treatment plans linked to a care subject and, optionally, teeth. | M |
| FR-TRT-02 | Track treatment status (planned, in progress, completed, cancelled). | M |
| FR-TRT-03 | Maintain a configurable treatment catalog (name, description, default price?). | S |

---

## 4. Non-Functional Requirements

| ID | Category | Requirement |
|----|----------|-------------|
| NFR-01 | Security | Role-based access control enforced on UI and API. |
| NFR-02 | Privacy | Medical data handled per applicable health-data regulations. |
| NFR-03 | Auditability | All mutations traceable to a user and timestamp. |
| NFR-04 | Usability | Responsive UI usable on desktop and tablet. |
| NFR-05 | Maintainability | Core/model boundaries documented and enforced in code structure. |
| NFR-06 | Performance | Standard pages load in < 2s with realistic data volumes. |
| NFR-07 | i18n | UI text externalized; primary language Spanish, English-ready. |

---

## 5. Data Model (high-level draft)

- **CareSubject:** id, names, document, birthDate, contact, address, alerts, history.
- **Appointment:** id, careSubjectId, userId, startAt, endAt, reason, status.
- **Encounter:** id, identifiers[], careSubjectId, appointmentIds[], status, class[], priority, type[], serviceType[], subjectStatus, participants[] (role, period, actor), plannedStartDate, plannedEndDate, actualPeriod (startAt, endAt), length, location[] (location, status, form, period), virtualService, reason[], diagnosisIds[], basedOn[], partOfId?, episodeOfCareIds[], serviceProvider, careTeamIds[], admission? (preAdmissionIdentifier, origin, admitSource, reAdmission, destination, dischargeDisposition).
- **EncounterHistoryEntry:** id, encounterId, changedAt, changedBy, changeType, previousValues, newValues.
- **User:** id, name, email, role, active.
- **Note:** id, careSubjectId, encounterId, authorId, body, createdAt.
- **File/Attachment:** id, careSubjectId, encounterId?, filename, mimeType, url, uploadedBy, uploadedAt.
- **Diagnosis:** id, careSubjectId, encounterId, term/code, role, notes, authorId, createdAt.
- **Procedure:** id, careSubjectId, encounterId, catalogItemId?, description, site?, performedAt/performedPeriod, status, authorId, createdAt.
- **ClinicalRequest:** id, careSubjectId, encounterId?, type (referral or study order), destination, reason, status, requestedBy, requestedAt.
- **AuditEntry:** id, userId, action, entityType, entityId, timestamp, details.
- **OdontogramEntry:** id, careSubjectId, toothNumber, finding, date, authorId.
- **Treatment:** id, careSubjectId, toothNumber?, name, status, notes, dates.

> Frontend consumes these shapes from `src/assets/mock/*.json` until the Spring Boot API is implemented.
>
> Encounter design follows FHIR R5 concepts as a reference (not an implementation requirement): `Encounter` links to `Appointment` 0..*, and `Encounter.status` is distinct from `subjectStatus`. Setting-specific Encounter fields remain optional unless the institution's workflow requires them; `class` defaults to ambulatory for dental care and is configurable.
>
> **Terminology boundary:** reception/registration/check-in is an administrative step on `CareSubject` (and appointment/encounter arrival state), not a clinical `Encounter` and not `Encounter.admission`. `admission` is reserved for formal entry into a healthcare service or facility, such as an inpatient stay or day procedure. Use “Recepción” in Spanish UI for check-in and reserve “Admisión”/“Ingreso” for the formal admission component.

---

## 6. Open Questions / TBD

- [ ] Authentication method and session strategy.
- [ ] Exact permission matrix per role.
- [ ] Odontogram notation standard (FDI vs. Universal).
- [ ] Whether treatments carry pricing in v1.
- [ ] Offline/file storage strategy for attachments.
- [ ] Regulatory requirements (data residency, retention periods).
- [ ] Free/Libre Software license selection for the project.
- [ ] When to enable encounter history UI/workflow and episode-of-care grouping (currently optional extension points until a concrete clinical/administrative requirement exists).
- [ ] Which institution-specific encounter status transitions and default field configurations to expose first.

---

## 7. Appendices

- `dev/AGENTS.md` — agent guidelines and project conventions.
- `dev/clockin.log.md` — time tracking log.
