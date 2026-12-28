# Software Requirements Specification (SRS)

**Project:** Mewimed — Dental Medical Record System
**Version:** 0.1 (draft)
**Last updated:** 2026-12-28

> **Scope of this document:** product scope, release plan, and requirements.
> Domain concepts, terminology, statuses, and technical decisions live in
> [`dev/design/architecture.md`](design/architecture.md).

---

## 1. Overview

### Purpose
Mewimed is a Free/Libre dental medical record system for dental hospitals and practices.
It has a reusable clinical core and pluggable dental modules.

### Motivation
Argentina lacks a genuinely Free/Libre clinical record system tailored to dentistry.
Existing comprehensive systems are often tied to private–public arrangements and do not
provide open access to the source code.

Mewimed's funding and collaboration model:

1. **Free/Libre Software:** anyone may use, study, modify, and redistribute it.
2. **Institutional adoption:** hospitals or clinics request implementation.
3. **Sustainability:** donations plus optional installation/maintenance fees.

### Scope
- **Clinical core:** care subjects, encounters, users, permissions, clinical notes,
  diagnoses, procedures, clinical requests, attachments, and audit.
- **Dental modules:** odontogram and treatments, built on top of the core.
- **Appointments:** part of the core, delivered in v0.3.0 with the dental modules.

Development is incremental: core features first, dental modules later. The Angular
frontend uses placeholder JSON until the Spring Boot API is ready.

### Releases
**v0.1.0**
- Care subject registry and clinical record.
- Encounter management and linked clinical activity.
- Users, roles, and permissions.
- Audit log.
- Clinical notes and attachments.
- Angular frontend with JSON placeholder data.

**v0.2.0**
- Spring Boot REST API for core features.

**v0.3.0**
- Odontogram module with history.
- Treatment plans and catalog.
- Appointment scheduling and status tracking.
- Non-professional staff (e.g., student assistants) can request care subject
  create/edit actions; a dentist must approve before saving.

### Out of scope (for now)
- Billing, invoicing, and insurance claims.
- Laboratory integrations.
- Native mobile apps.
- LLM/AI features.
- Waiting-room queue display.
- Separate indirect-communication log (`Communication`); use notes/attachments.
- FHIR implementation or full interoperability; FHIR R5 is only a conceptual reference.

### Audience
Product owner, Angular/Spring developers, QA, and dentists acting as domain reviewers.

### Terminology
Use the canonical terms and definitions in
[`dev/design/architecture.md`](design/architecture.md) (sections **Clinical domain model**
and **Naming & terminology**).

---

## 2. Context

### Users
- **Dentist / clinician:** manages care subjects, encounters, clinical content, odontogram,
  and treatments.
- **Administrative staff:** manages care subjects, appointments, and user accounts.
- **Administrator:** manages users, permissions, and audit review.

### Environment and constraints
- Browser-based web app using modern evergreen browsers.
- Angular frontend; Java Spring Boot REST API and relational database.
- Follow module boundaries and design principles from Architecture.
- Frontend must work with mock JSON until the backend is available.

### Assumptions
- API contracts will be defined alongside frontend JSON fixtures.
- Authentication mechanism is still TBD (likely Spring Security).

---

## 3. Functional Requirements

Priority: **M** = Must, **S** = Should, **C** = Could.

### 3.1 Common clinical core

#### Care Subjects
- **FR-CS-01 (M):** Create, view, edit, and archive care subject records.
- **FR-CS-02 (M):** Store personal data (name, ID, birth date, contact, address).
- **FR-CS-03 (M):** Store medical alerts/allergies and background medical history.
- **FR-CS-04 (M):** Search and filter care subjects by name, ID, or contact.
- **FR-CS-05 (M):** Allow reception/check-in to create or update a care subject without
  creating a clinical encounter or admission record.

#### Appointments
- **FR-APT-01 (M):** Schedule appointments with care subject, clinician, date/time, and
  reason.
- **FR-APT-02 (M):** Track status: scheduled, confirmed, completed, cancelled, no-show.
- **FR-APT-03 (S):** Day/week calendar view.
- **FR-APT-04 (S):** Prevent or warn on overlapping appointments for the same clinician.
- **FR-APT-05 (M):** Link a fulfilled appointment to one or more encounters; a cancelled
  or no-show appointment does not create an encounter automatically.

#### Encounters
- **FR-ENC-01 (M):** Create, view, update, and cancel encounters, including walk-ins
  without an appointment.
- **FR-ENC-02 (M):** Create planned encounters for pre-admission or planned care,
  independent of appointments.
- **FR-ENC-03 (M):** Delete a preliminary planned encounter that did not occur, or cancel
  it when it has clinical or administrative relevance.
- **FR-ENC-04 (M):** Support configurable encounter class values and defaults; ambulatory
  is available and preselected by default for dental care.
- **FR-ENC-05 (M):** Record priority, type, and service type without forcing mutually
  exclusive encounter subclasses.
- **FR-ENC-06 (M):** Support the full encounter lifecycle and valid status transitions
  defined in Architecture.
- **FR-ENC-07 (M):** Track subject status separately from encounter status with
  configurable values, including local institution values.
- **FR-ENC-08 (M):** Support multiple participants (role, period), multiple locations
  (status, form, period), and virtual encounters without a physical location.
- **FR-ENC-09 (M):** Record planned and actual start/end times and duration.
- **FR-ENC-10 (S):** Configure institution defaults and visible/required encounter
  fields; keep non-applicable setting fields optional.
- **FR-ENC-11 (M):** Link an encounter to zero or more appointments.
- **FR-ENC-12 (M):** Record clinical reasons, diagnoses with roles, and originating
  requests.
- **FR-ENC-13 (M):** Link performed procedures to their encounter and link encounters to
  originating care plans or requests.
- **FR-ENC-14 (S):** Support parent/child encounters and optional episode-of-care or
  care-team grouping only when needed.
- **FR-ENC-15 (S):** Support optional formal admission for inpatient stays or day
  procedures as defined in Architecture; not for reception and not required for routine
  outpatient care.
- **FR-ENC-16 (M):** Apply the cancellation, discontinuation, discharge, and completion
  semantics defined in Architecture.
- **FR-ENC-17 (S):** Record significant encounter lifecycle changes as encounter history,
  separate from the security audit log.
- **FR-ENC-18 (M):** Treat reception/check-in as administrative, not as a clinical
  encounter or admission; use appointment or subject status for arrival/waiting, and start
  the clinical encounter when care begins.

#### Diagnoses, Procedures, and Clinical Requests
- **FR-DIA-01 (M):** Record diagnoses or clinical impressions linked to an encounter,
  including their role.
- **FR-DIA-02 (M):** Keep diagnoses in the care subject's record; update them through
  revisions, not silent overwrites.
- **FR-PRO-01 (M):** Record procedures actually performed, linked to their encounter and
  optionally to a catalog item and generic site/description.
- **FR-PRO-02 (M):** Distinguish planned treatment items from performed procedures; do
  not record a request or a study result as a procedure.
- **FR-REQ-01 (S):** Create clinical requests (referral or complementary study order) with
  type, destination, reason, requester, date, and status.
- **FR-REQ-02 (S):** Link a clinical request to the care subject and optionally to the
  encounter where it was created.
- **FR-REQ-03 (M):** Record a study result as a report or attachment, not as a procedure.

#### Users and Permissions
- **FR-USR-01 (M):** User accounts with login/logout.
- **FR-USR-02 (M):** Role-based permissions (admin, dentist, staff).
- **FR-USR-03 (M):** Restrict feature and data access by role.
- **FR-USR-04 (S):** Password reset / account recovery.

#### Notes
- **FR-NOT-01 (M):** Add timestamped clinical notes linked to an encounter and thereby to
  the care subject's record.
- **FR-NOT-02 (S):** Attribute notes to their author and keep them immutable once saved;
  edits create revisions.

#### Files
- **FR-FIL-01 (M):** Upload files (images, PDFs) attached to a care subject and
  optionally to an encounter or other record.
- **FR-FIL-02 (M):** View/download attachments with metadata (type, date, author).

#### Audit
- **FR-AUD-01 (M):** Log create/update/delete actions with user, entity, and timestamp.
- **FR-AUD-02 (S):** Allow admins to filter and review the audit trail.

### 3.2 Dental modules

#### Odontogram
- **FR-ODO-01 (M):** Display adult and pediatric odontograms.
- **FR-ODO-02 (M):** Record per-tooth findings (caries, restorations, missing, etc.).
- **FR-ODO-03 (S):** Track odontogram history over time.
- **FR-ODO-04 (S):** Link findings to treatments.

#### Treatments
- **FR-TRT-01 (M):** Create treatment plans linked to a care subject and, optionally,
  teeth.
- **FR-TRT-02 (M):** Track treatment status (planned, in-progress, completed, cancelled).
- **FR-TRT-03 (S):** Maintain a configurable treatment catalog (name, description,
  optional price).

---

## 4. Non-Functional Requirements

| ID | Category | Requirement |
|----|----------|-------------|
| NFR-01 | Security | RBAC enforced on UI and API. |
| NFR-02 | Privacy | Medical data handled per applicable health-data regulations. |
| NFR-03 | Auditability | All mutations traceable to a user and timestamp. |
| NFR-04 | Usability | Responsive UI usable on desktop and tablet. |
| NFR-05 | Maintainability | Core/module boundaries documented and enforced in code. |
| NFR-06 | Performance | Standard pages load in < 2 s with realistic data volumes. |
| NFR-07 | i18n | UI text externalized; Spanish primary, English-ready. |

---

## 5. Open Questions

- [ ] Authentication method and session strategy.
- [ ] Exact permission matrix per role.
- [ ] Odontogram notation standard (FDI vs. Universal).
- [ ] Whether treatments carry pricing in v1.
- [ ] Offline/file storage strategy for attachments.
- [ ] Data residency and retention details.
- [ ] Free/Libre Software license selection.
- [ ] When to enable encounter history and episode-of-care grouping in user workflows.
- [ ] Which institution-specific encounter transitions and default fields to expose first.

---

## 6. Related Documents

- [`dev/design/architecture.md`](design/architecture.md) — concepts, terminology,
  model, and technical conventions.
- [`dev/AGENTS.md`](AGENTS.md) — agent guidelines.
- [`dev/clockin.log.md`](clockin.log.md) — time tracking.
