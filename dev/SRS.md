# Software Requirements Specification (SRS)

**Project:** Mewimed — Dental Medical Record Integral System
**Version:** 0.1 (kickstarter / draft)
**Status:** Draft
**Last updated:** 2026-12-25

---

## 1. Introduction

### 1.1 Purpose
The purpose of this project is to provide a comprehensive dental medical record system that allows dentists and administrative staff to efficiently manage patients, appointments, clinical notes, attachments, audit logs, and permissions. The system is designed to be modular, with a reusable common clinical core for other types of medical records and dentistry-specific modules (odontogram and treatments).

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

- **Common clinical core:** patients, appointments, users, notes, files, audit, and permissions.
- **Dental modules:** odontogram and treatments (built on top of the core).

Module ownership is independent of delivery order: **Appointments are part of the common
clinical core**, even though they are not essential for the initial release and will be
developed later alongside the dental modules.

We will gradually develop the app, since im only one developer for now, i will prioritize the core clinical features first, and then add the dental modules. The frontend will be built in Angular and will consume JSON placeholder data until the backend API is ready.

v0.1.0:
- Patient registry and clinical history profile.
- User accounts with roles and permissions.
- Audit log of relevant actions.
- Notes and file attachments per patient.
- Angular frontend backed by JSON placeholder data until the Java Spring Boot API is ready.

v0.2.0:
- Java Spring Boot backend with REST API endpoints for the core clinical features.

v0.3.0:
- Odontogram module with tooth-by-tooth charting and history tracking (dental module).
- Treatment plan modules (dental module).
- Appointment scheduling and status tracking (common clinical core, delivered later).

Out of scope (for now):
- Billing / invoicing.
- Insurance claim processing.
- Laboratory integrations.
- Native mobile apps.
- LLM-powered features (e.g., AI-assisted diagnosis or treatment recommendations).
- Waiting room queue display (calling screen for waiting-room TVs).

### 1.4 Intended audience
Product owner, developers (Angular frontend, Spring Boot backend), QA, and dentists acting
as domain reviewers.

### 1.5 Definitions
| Term | Meaning |
|------|---------|
| Clinical core | Reusable domain layer: patients, appointments, users, notes, files, audit, permissions. |
| Odontogram | Tooth-by-tooth chart of a patient's dental condition. |
| Treatment | Planned or performed dental procedure attached to a patient/odontogram. |
| Placeholder data | Static JSON fixtures used by the frontend during development. |

---

## 2. Overall Description

### 2.1 Product perspective
Greenfield system. Frontend and backend are developed in parallel; the Angular app consumes
JSON fixtures shaped like the planned API contracts.

### 2.2 User classes and characteristics
- **Dentist / clinician:** manages patients, appointments, notes, odontogram, treatments.
- **Administrative staff:** manages patients, appointments, and user accounts.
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

#### Patients
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-PAT-01 | Create, view, edit, and archive patient records. | M |
| FR-PAT-02 | Store personal data (name, ID, birth date, contact, address). | M |
| FR-PAT-03 | Store medical alerts/allergies and background medical history. | M |
| FR-PAT-04 | Search and filter patients by name, ID, or contact. | M |

#### Appointments
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-APT-01 | Schedule appointments with patient, clinician, date/time, and reason. | M |
| FR-APT-02 | Track status: scheduled, confirmed, completed, cancelled, no-show. | M |
| FR-APT-03 | Day/week calendar view. | S |
| FR-APT-04 | Prevent or warn on overlapping appointments for the same clinician. | S |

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
| FR-NOT-01 | Add timestamped clinical notes to a patient record. | M |
| FR-NOT-02 | Notes attribute author and are immutable once saved (edits create revisions). | S |

#### Files
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-FIL-01 | Upload files (images, PDFs) attached to a patient. | M |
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
| FR-TRT-01 | Create treatment plans linked to a patient and, optionally, teeth. | M |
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

- **Patient:** id, names, document, birthDate, contact, address, alerts, history.
- **Appointment:** id, patientId, userId, startAt, endAt, reason, status.
- **User:** id, name, email, role, active.
- **Note:** id, patientId, authorId, body, createdAt.
- **File:** id, patientId, filename, mimeType, url, uploadedBy, uploadedAt.
- **AuditEntry:** id, userId, action, entityType, entityId, timestamp, details.
- **OdontogramEntry:** id, patientId, toothNumber, finding, date, authorId.
- **Treatment:** id, patientId, toothNumber?, name, status, notes, dates.

> Frontend consumes these shapes from `src/assets/mock/*.json` until the Spring Boot API is implemented.

---

## 6. Open Questions / TBD

- [ ] Authentication method and session strategy.
- [ ] Exact permission matrix per role.
- [ ] Odontogram notation standard (FDI vs. Universal).
- [ ] Whether treatments carry pricing in v1.
- [ ] Offline/file storage strategy for attachments.
- [ ] Regulatory requirements (data residency, retention periods).
- [ ] Free/Libre Software license selection for the project.

---

## 7. Appendices

- `dev/AGENTS.md` — agent guidelines and project conventions.
- `dev/clockin.log.md` — time tracking log.
