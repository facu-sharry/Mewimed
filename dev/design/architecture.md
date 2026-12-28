# Architecture

> **Scope of this document:** domain concepts, terminology, design decisions, and technical
> conventions. Product scope, release plan, and requirements live in
> [`dev/SRS.md`](../SRS.md).

## 1. Tech Stack

- **Product:** Mewimed — dental medical record system with a reusable clinical core.
- **Frontend:** latest Angular. Uses JSON placeholder data while the backend is in
  development.
- **Backend:** Java Spring Boot REST API + relational database.
- **Environment:** browser-based web app.
- **Tooling:** Angular CLI, npm, ESLint, Prettier.

---

## 2. Module Boundaries

- **Clinical core (shared, specialty-agnostic):** care subjects, appointments, encounters,
  users, permissions, clinical notes, diagnoses, procedures, clinical requests,
  attachments, and audit.
- **Dental modules (pluggable):** odontogram, dental findings, treatment plans, and dental
  catalogs.
- **Dependency rule:** dental modules may depend on the core; the core never depends on
  dental modules.
- **Ownership is independent of delivery order:** a capability belongs to the core if it
  is reusable outside dentistry, even if delivered later. The SRS defines release order.
- Keep dental-specific types and features inside their own folders/services.

---

## 3. Clinical Domain Model

### 3.1 Core Concepts

| Concept | Meaning |
|---|---|
| `CareSubject` | Person receiving care, including preventive care. Canonical term everywhere (see §7.3). |
| `Appointment` | Scheduled slot for a care subject with a clinician. |
| `Encounter` | Clinical interaction during which care is provided. May be planned or actual, in person or virtual. |
| `ClinicalNote` | Timestamped, attributed note linked to an encounter. Immutable once saved; edits create revisions. |
| `Diagnosis` | Diagnosis or clinical impression linked to an encounter. |
| `Procedure` | Action actually performed during an encounter. |
| `ClinicalRequest` | Request to another professional/service: referral or study order. |
| `Attachment` | File linked to a care subject and optionally to an encounter or other record. |
| `AuditEntry` | Immutable security/action log. |
| `User` | Authenticated account for authorship, permissions, and audit. |
| `Organization` | Institution or organizational unit (e.g., Facultad, Hospital, Carrera, Escuela). Hierarchy is optional via `parentOrganization`. |
| `HealthcareService` | Care service offered by an organization (e.g., Cirugía I, Prótesis II, Ortodoncia). |
| `Location` | Physical place where care occurs; can be shared by services. |
| `Practitioner` | Person with formal responsibility in care or related services. Spanish UI label: **Personal**. Includes clinical and non-clinical roles (aligned with FHIR). |
| `PractitionerRole` | Assignment of a `Practitioner` to an organization, service, location, role, and period. |

**Relationships**
- `CareSubject` is the central person record. `Appointment` and `Encounter` reference it.
- `Encounter` links to zero or more `Appointment`s.
- `ClinicalNote`, `Diagnosis`, `Procedure`, and `Attachment` may link to an `Encounter`.
- `ClinicalRequest` links to a care subject and optionally to the creating encounter.
- `EncounterHistoryEntry` records lifecycle changes of an encounter; it is not an
  `AuditEntry`.
- Dental records (`Treatment`, `OdontogramEntry`) reference core records and stay in the
  dental module.
- `Organization` may contain other `Organization`s; `HealthcareService` belongs to an
  organization; `PractitionerRole` links a `Practitioner` to organization, service,
  location, role, and period.

**Core rules**
- `Appointment` is the scheduled slot. `Encounter` is the clinical care; both have
  independent lifecycles.
- Walk-ins are allowed without an appointment.
- A cancelled or no-show appointment does not automatically create an encounter.
- Planned encounters may exist independently (e.g., pre-admission). If they do not occur,
  delete preliminary ones or set them to `cancelled` when the record matters.
- One encounter may contain notes, diagnoses, procedures, requests, and attachments at the
  same time or in sequence. Do not create separate entities per consultation type.
- Classification fields (`class`, `type`, `reason`) do not make encounter types mutually
  exclusive.
- Distinguish:
  - **planned** = treatment-plan item or planned encounter;
  - **requested** = `ClinicalRequest`;
  - **performed** = `Procedure`;
  - **result** = report/attachment, never a procedure.
- Dental concepts never enter the core: odontogram, tooth findings, `ToothNumber`,
  tooth surfaces, treatment plans, and dental catalogs.

### 3.2 Encounter Model (FHIR R5-aligned)

**Fields by group**
- **Identity/lifecycle:** `identifier[]`, `status`, `class[]` (e.g., ambulatory,
  emergency, home health, inpatient, virtual), `priority`, `type[]`, `serviceType[]`.
- **Subject/participants:** `subject` (required `CareSubject` in Mewimed; maps to FHIR
  `Patient`), `subjectStatus`, `participant[]` (role, period, actor), optional `careTeam`.
- **Time/place:** `appointment[]` (0..*), `plannedStartDate`, `plannedEndDate`,
  `actualPeriod`, `length`, `location[]` (location, status
  `planned|active|reserved|completed`, form, period), `virtualService`, `serviceProvider`.
  Virtual encounters do not require a physical location.
- **Clinical links:** `reason[]`, `diagnosis[]` (condition + role/use),
  `basedOn[]` (originating request/plan), `partOf` (parent encounter), optional
  `episodeOfCare[]`, `account[]`, and setting-specific preferences/courtesy fields.
- **Optional admission:** `preAdmissionIdentifier`, `origin`, `admitSource`,
  `reAdmission`, `destination`, `dischargeDisposition`. Only for formal admission
  (e.g., inpatient stay or day procedure).
- Keep setting-specific fields optional/nullable when not applicable.

**`Encounter.status`** — required, fixed values:

| Value | Meaning |
|---|---|
| `planned` | Not started. |
| `in-progress` | Started; care subject and practitioner present. |
| `on-hold` | Started but paused (e.g., temporary leave). |
| `discharged` | Clinically complete; administrative closure may still be pending. |
| `completed` | Ended/final. |
| `cancelled` | Ended before it started. |
| `discontinued` | Started but could not be completed. |
| `entered-in-error` | Should not have been part of the record. |
| `unknown` | Last resort. |

**`subjectStatus`** — separate from `status`; configurable/local values:
- Examples: `arrived`, `triaged`, `receiving-care`, `waiting`, `departed`, `on-leave`.
- Local codes such as `left-without-being-seen` are allowed.
- Never put these values in `Encounter.status`.

**Outcome semantics**
- Arrived, waited, left without being seen: `subjectStatus = departed` (or local code)
  and `Encounter.status = cancelled`.
- Care started but not completed: `discontinued`.
- Clinically completed: `discharged` or `completed`.
- Never arrived: appointment `no-show`; any planned encounter is cancelled or deleted.

**Defaults and flexibility**
- Support all encounter settings from day one.
- `class` values and defaults are configurable; UI preselects **ambulatory** by default
  for dental care.
- Multiple participants/locations may belong to one encounter or be split into related
  encounters according to institutional workflow.

### 3.3 Organization and Service Structure

One deployment can contain several `Organization` records under a parent organization.
The hierarchy is optional and represents organizational structure, not data isolation or
automatic permission inheritance.

Example for a dentistry faculty:

```text
Organization: Facultad de Odontología
├── Organization: Hospital Odontológico
│   ├── HealthcareService: Cirugía I
│   └── HealthcareService: Cirugía II
    ...
├── Organization: Carrera de Odontología
│   ├── HealthcareService: Prótesis I
│   ├── HealthcareService: Prótesis II
│   └── HealthcareService: Estomatología IV
    ...
└── Organization: Escuela de Posgrado
    ├── HealthcareService: Ortodoncia
    └── HealthcareService: Especialidad en Cirugía Bucomaxilofacial
    ...
...
```

**Rules**
- `Organization` hierarchy uses an optional parent relation (`parentOrganization`/`partOf`).
- `HealthcareService` belongs to an `Organization` and may be offered at one or more
  `Location`s.
- `Location` is a physical place (consultorio, box, sala). Different services or
  organizations may use the same location at different times.
- A `Practitioner` is a person, not a login. `User` is the account; one person may have
  one account and several `PractitionerRole`s.
- `PractitionerRole` combines practitioner + organization + healthcare service + location
  + role + active period. The same person may have roles in different organizations.
- `Encounter.serviceProvider` references the responsible organization;
  `Encounter.serviceType` references the healthcare service; `Encounter.location`
  references the physical location.
- Do not infer permissions from the organization tree. Record-level access and approval
  rules are explicit.
- Keep the hierarchy minimal and extend it only when reporting, ownership, or service
  organization needs it (YAGNI).

### 3.4 Reception vs. Admission (Project Decision)

| Term | Meaning | Model / UI |
|---|---|---|
| **Reception / administrative intake / check-in** | Front-desk update of `CareSubject` data and arrival state. | Model on `CareSubject` + appointment/encounter `subjectStatus` (`arrived`, `waiting`). **Not** an encounter and **not** `admission`. Spanish UI: **Recepción**. |
| **Admission** | Formal entry into a healthcare service/facility (e.g., inpatient stay or day procedure). | Only `Encounter.admission`. Optional; normally absent in routine outpatient dental care. Spanish UI: **Admisión / Ingreso**. |

- Never use `admission` for reception in code, APIs, docs, or UI.
- Use `reception`, `checkIn`, or `administrativeIntake` for reception identifiers.
- Do not create a separate administrative encounter for data entry (YAGNI).

### 3.5 Encounter Boundaries and Extensions

- A `Procedure` references the encounter where it was performed.
- An encounter may originate from a request (`basedOn`) or have a clinical reason
  (`reason`). There is no `Encounter.indicacion` field.
- `partOf` is hierarchical (parent/child), not a generic "related to".
- For multiple encounters in one treatment course, use `episodeOfCare` and/or plan/request
  links when needed.
- `EncounterHistory` records significant encounter changes over time. It is not another
  encounter and not the security audit log.
- `Communication` (phone/email/correspondence) is a separate future concept, not an
  encounter field.
- Keep `EpisodeOfCare`, care teams, `EncounterHistory`, and `Communication` as optional
  extension points; build UI/workflow only when a concrete requirement exists (YAGNI).

### 3.6 FHIR R5 Reference

FHIR R5 is a conceptual reference only; do not implement FHIR resources or codes unless a
requirement demands it.

[Appointment](https://hl7.org/fhir/R5/appointment.html) ·
[Encounter](https://hl7.org/fhir/R5/encounter.html) ·
[EncounterHistory](https://hl7.org/fhir/R5/encounterhistory.html) ·
[Organization](https://hl7.org/fhir/R5/organization.html) ·
[HealthcareService](https://hl7.org/fhir/R5/healthcareservice.html) ·
[Location](https://hl7.org/fhir/R5/location.html) ·
[Practitioner](https://hl7.org/fhir/R5/practitioner.html) ·
[PractitionerRole](https://hl7.org/fhir/R5/practitionerrole.html) ·
[Procedure](https://hl7.org/fhir/R5/procedure.html) ·
[ServiceRequest](https://hl7.org/fhir/R5/servicerequest.html) ·
[EncounterStatus](https://hl7.org/fhir/R5/valueset-encounter-status.html) ·
[Communication](https://hl7.org/fhir/R5/communication.html)

---

## 4. Angular Conventions

**Folder layout**

```text
src/app/
  core/            # auth, interceptors, guards, shared models
  shared/          # reusable UI components, pipes, directives
  features/
    core/          # care-subjects, appointments, encounters, users,
                   # notes, diagnoses, procedures, clinical-requests,
                   # files, audit
    dental/        # odontogram, treatments
  assets/mock/     # JSON fixtures matching planned API contracts
```

**Data access**
- Components call feature services; services return typed models.
- Services load `assets/mock/*.json` behind the same method signatures planned for REST.
- Switching to Spring Boot should change only the service data source, not components.

**Code rules**
- Follow the official Angular style guide.
- Files: kebab-case + type suffix (`care-subject.service.ts`,
  `care-subject-list.component.ts`).
- Classes: PascalCase + suffix (`CareSubjectService`, `CareSubjectListComponent`).
- Selectors: project prefix (`mw-care-subject-card`).
- Use standalone components, one main component per folder, OnPush when practical, and
  keep files under ~400 lines.
- Prefer signal inputs/outputs, `inject()`, and signals for local state.
- Services: `providedIn: 'root'` unless scoped.
- Templates: use `@if`, `@for` with `track`, `@switch`; keep logic out of templates and
  keep them accessible.
- Forms: typed Reactive Forms.
- HTTP: typed `HttpClient` services; avoid nested `subscribe()`; use `async` pipe or
  `toSignal()`; handle errors explicitly.
- Imports: Angular, third-party, app; use path aliases (`@core/...`, `@shared/...`,
  `@features/...`).
- TypeScript: `strict`, `strictTemplates`, `noImplicitAny`, `strictNullChecks`; avoid
  unsafe `any`/`unknown` casts.
- Routing: lazy-load features; functional guards/resolvers. UI guards are UX only;
  backend enforces authorization.
- Errors: centralize HTTP error handling in interceptors; show user-safe messages.
- Tests: `*.spec.ts` beside source; use `HttpTestingController` for HTTP tests.
- Format with Prettier + ESLint before commit.

---

## 5. Java / Spring Boot Conventions

- Package by feature (`caresubjects`, `appointments`, `encounters`, ...).
- Layer flow: controller → service → repository.
- DTOs at the API boundary; never expose JPA entities.
- Constructor injection; Java records for immutable DTOs where suitable.
- Validate request DTOs with Bean Validation (`@Valid`, `@NotNull`, ...).
- REST paths: plural kebab-case (`/api/v1/care-subjects/{id}`).
- Typed exceptions via `@ControllerAdvice`; structured error responses.
- Transactions at the service layer; parameterized queries only (Spring Data JPA).

---

## 6. Design Principles

- **YAGNI:** implement only what current requirements need; refactor when proven necessary.
- **DDD:** use aggregates, entities, value objects, repositories, and services; protect
  invariants inside the domain model.
- **Clean Code / SOLID:** small, focused, well-named code with clear responsibilities.
- **Depend on interfaces:** express dependencies against contracts, not concrete classes.

---

## 7. Naming & Terminology

### 7.1 General Rules

- Use plain English for code, APIs, database schema, requirements, tests, commits, and
  developer docs. Spanish is for UI copy and official names.
- One canonical term per concept everywhere.
- Identifiers: English, ASCII, accent-free. UI strings live in localization files.
- Types/entities singular; collections, DB tables, and REST resources plural.
- Avoid vague domain abbreviations. Standard acronyms (`API`, `DTO`, `ID`, `PDF`, `PHI`,
  `RBAC`, `URL`) are fine.
- Name by role, not by pattern: avoid `Manager`, `Helper`, `Util`, `Processor`, `Info`,
  `Data`, `Object`. Never prefix interfaces with `I`.
- Nouns for entities (`CareSubject`); past tense for events (`CareSubjectRegistered`);
  imperative for commands (`RegisterCareSubject`).
- Dates/times: `birthDate`, `startAt`, `endAt`, `createdAt`, `updatedAt`; ISO 8601/RFC
  3339.
- Booleans: affirmative names (`active`, `canView`); methods read as questions
  (`isActive()`).
- Database: plural `snake_case` tables, `id` PK, `<entity>_id` FK, `created_at`/
  `updated_at`, `snake_case` columns.
- Status values: lowercase kebab-case. Appointment: `scheduled`, `confirmed`, `completed`,
  `cancelled`, `no-show`; treatment: `planned`, `in-progress`, `completed`, `cancelled`;
  care subject lifecycle: `active`, `archived`; encounter: see §3.2.
- Audit actions: stable lowercase verbs (`create`, `update`, `archive`, `view`, `delete`).
- Localization keys: English and semantic (`careSubject.list.title`, `errors.notFound`).
- Java package example: `caresubjects`, `appointments`, `encounters`.
- Requirement IDs: `FR-<AREA>-<NN>` and `NFR-<NN>`, stable and never reused.
- Requirement text: imperative present tense, one verifiable behavior per item.
- REST: plural kebab-case nouns, no verbs; nested ownership when applicable
  (`/api/v1/care-subjects/{id}/notes`); camelCase JSON fields/query params.
- API DTOs use the same English names as the domain model (`careSubjectId`, `startAt`,
  `birthDate`).
- Keep official Spanish names of laws/institutions with an English gloss on first mention
  (e.g., *Ley 26.529 — Derechos del Paciente*).

### 7.2 Code Style

- Strict types for arguments and return values.
- Prefer small functions and shallow nesting (avoid more than 1–2 levels).
- Use clean, idiomatic control flow for the language.
- Prefer immutability unless mutation is clearer or necessary.
- Use language-appropriate collection types.

### 7.3 CareSubject Terminology (Project Decision)

- Canonical at every level: **`CareSubject`** (type), `careSubject` (field), `care_subjects`
  (table), `/api/v1/care-subjects` (API), `careSubjectId` (FK), `FR-CS-*`, Angular folder
  `features/core/care-subjects/`.
- Never use `Patient` internally. `Patient` appears only as the FHIR resource name for
  mapping: `CareSubject` ↔ FHIR `Patient`.
- Spanish UI label: **Sujeto** (not “Sujeto de cuidado”).
- A care subject includes anyone receiving care: preventive checkups, cleanings,
  diagnostics, treatment, or referrals.
- Formal health-informatics equivalent: *subject of care*.

### 7.4 Canonical Domain Terms (Spanish → English)

| Spanish / concept | Use in English | Notes |
|---|---|---|
| consulta / atención / encuentro | **encounter** | `consultation` / `visit` only informally. |
| turno / cita | **appointment** | Not shift, turn, or booking. |
| paciente / sujeto | **care subject** / **`CareSubject`** | See §7.3. |
| ámbito / clase de encuentro | **encounter class** | Configurable; ambulatory default for dental. |
| estado del encuentro | **encounter status** | See §3.2. |
| estado del sujeto | **subject status** | Separate from encounter status. |
| recepción / registro / check-in | **reception** / **administrative intake** / **check-in** | Not encounter, not admission. UI: Recepción. |
| admisión / ingreso formal | **admission** | Only formal `Encounter.admission`. UI: Admisión / Ingreso. |
| historia del encuentro | **encounter history** | Distinct from audit log. |
| nota clínica | **clinical note** | Edits create revisions. |
| diagnóstico | **diagnosis** | |
| práctica realizada | **procedure** | Only performed actions. |
| derivación / pedido de estudio | **clinical request** (`referral` / **study order**) | |
| derivar / derivación | **refer** / **referral** | Never derive/derivation. |
| estudio complementario | **complementary study** / **diagnostic study** | Request vs. result. |
| archivo adjunto | **attachment** | Linked file; `file` for raw storage. |
| odontograma | **odontogram** | UI: dental chart. |
| odontólogo / odontología | **dentist** / **dentistry** / **dental** | |
| tratamiento | **treatment** / **treatment plan** | Plan vs. item/procedure. |
| hallazgo | **finding** | E.g., odontogram finding. |
| historia clínica | **medical record** / **clinical record** | Not clinical history. |
| antecedentes | **medical history** / **background** | Past conditions only. |
| receta / receta electrónica | **prescription** / **electronic prescription** | Not recipe. |
| teleasistencia | **telehealth** / **telemedicine** | |
| auditoría | **audit** / **audit log** | |
| permiso / rol | **permission** / **role** | |
| usuario / contraseña | **user** / **password** | |
| fecha de nacimiento | **birthDate** / **date of birth** | Not birthday. |
| dirección | **address** | Not direction. |
| documento / DNI | **national ID** / **ID number** | |
| nombre y apellido | **first name** / **last name** / **full name** | |
| personal administrativo | **administrative staff** | |
| personal / profesional | **Practitioner** / **Personal** | Aligned with FHIR scope: includes clinical and non-clinical roles. |
| organización | **Organization** | Institution or organizational unit; optional hierarchy. |
| servicio asistencial | **HealthcareService** | Service offered by an organization. |
| ubicación / lugar | **Location** | Physical place where care occurs. |
| rol del personal | **PractitionerRole** | Practitioner + organization + service + location + role + period. |
| estado | **status** | Keep `subjectStatus` separate. |
| archivar / eliminar | **archive** / **delete** | Archive preserves; delete is forbidden for clinical records. |
| guardia | **emergency department (ED)** | |
| consultorio | **dental office** / **treatment room** | |
| obra social / prepaga | **health insurance** / **insurer** / **coverage** | |
| facturación | **billing** / **invoicing** | |
| presupuesto (dental) | **treatment estimate** / **quote** | |
| pantalla llamador | **waiting room queue display** | |
| sillón dental | **dental chair** | |

**Common false friends**

| Spanish | Don't use | Use instead |
|---|---|---|
| derivar | derive | refer |
| derivación | derivation | referral |
| historia clínica | clinical history | medical record |
| dirección | direction | address |
| turno | shift / turn | appointment |
| receta | recipe | prescription |
| fecha de nacimiento | birthday | date of birth |
| actual | actual | current |
| realizar | realize | perform / complete |
| asistir | assist | attend |
| eventual | eventual | possible / occasional |
| datos sensibles | sensible data | sensitive data |
| particular | particular | private / individual / specific |
| obra social | social work | health insurance / insurer |
| guardia | guard | emergency department (ED) |
| idioma | idiom | language |

---

## 8. Security & Compliance

The system handles **protected health information (PHI)**.

### 8.1 Security Baseline

- **Auth/RBAC:** authenticate users; hash passwords with BCrypt/Argon2; enforce
  role-based and record-level access on the backend for every endpoint. Hide UI elements,
  but never rely on UI for security. Protect against brute force.
- **Sessions/tokens:** use secure HttpOnly/Secure/SameSite cookies or carefully designed
  token auth; avoid long-lived tokens in `localStorage`.
- **Data protection:** HTTPS/TLS everywhere; encrypt PHI at rest where applicable; collect
  only necessary data; define retention/deletion policies.
- **No PHI in logs:** never log PHI, credentials, or tokens. Use synthetic data only in
  JSON fixtures and dev/test environments.
- **Input/output:** validate and sanitize frontend/backend input; parameterized SQL/JPA
  only; rely on Angular escaping (no unsafe bypass without review); avoid leaking stack
  traces; configure CORS allowlists; CSRF protection for cookie sessions.
- **Files:** validate MIME/size, scan malware, store outside web root, serve through
  access-controlled endpoints.
- **Audit:** immutable entries for create/update/delete/access (user, action, entity,
  timestamp); restrict access and protect logs from tampering.
- **Secrets:** no credentials in frontend or committed env files; use env/secret storage;
  keep secrets ignored by git.
- **Dependencies:** keep Angular/Spring Boot and libraries patched and reviewed.

### 8.2 Argentina Regulatory Baseline

Technical baseline, not legal advice. Confirm current and provincial rules before
production.

**Ley 25.326 — Protección de Datos Personales (Habeas Data, 2000)**
- Health data is sensitive data. Collection is allowed for health establishments and
  professionals under their care, with professional secrecy.
- Requires free, express, informed consent and notice of purpose, recipients, database
  responsibility, mandatory data, and data-subject rights.
- Applies security measures against alteration, loss, unauthorized access, or deviations.
- Data must be accurate, adequate, relevant, not excessive, purpose-limited, and destroyed
  when no longer necessary.
- Data-subject rights: access (response within 10 calendar days) and
  rectification/update/suppression/confidentiality (within 5 business days).
- Databases must be registered with AAIP and show a privacy notice (Resolución AAIP
  14/2018).
- International transfers require adequate protection or approved safeguards.
- Sanctions and criminal penalties apply. A GDPR-inspired reform is pending: design with
  equivalent principles and verify before launch.

**Ley 26.529 — Derechos del Paciente (2009, mod. 26.742/2012)**
- *Historia clínica* is mandatory, chronological, foliated, complete, and owned by the
  care subject.
- Retain medical records at least 10 years; support longer retention for minors/legal
  needs. Make retention configurable; never hard-delete before expiry.
- Provide access/copy, export/download, and a documented request process.
- Corrections must not erase originals: use append-only revisions/notes with author, date,
  and reason.
- Professional secrecy, informed consent, and confidentiality apply (Código Penal art.
  156 for breach of secrecy).
- Clinical notes, odontogram, and treatment changes must be auditable, not silent
  overwrites; sensitive attachments require access control.

**Ley 27.553 — Receta Electrónica y Teleasistencia (2020)**
- Prescriptions and remote consultations, if implemented later, must use authorized
  electronic prescription mechanisms and comply with Ministry of Health regulations.
- Not in v1, but keep treatments/prescriptions extensible for signed prescriptions and
  telehealth encounters.

**Engineering checklist**
1. Record consent/privacy-notice acceptance with version and timestamp.
2. Enforce record-level RBAC, professional-secrecy checks, and audit read/write events.
3. Encrypt in transit and at rest; define retention/legal-hold schedules (≥10 years).
4. Implement care-subject access/export and rectification flows with SLA tracking.
5. Register databases with AAIP and sign processor agreements before production; assess
   international transfers.
6. Maintain a breach response procedure; never use real care-subject data in fixtures or
   dev/test.

**References (consulted 2026-12-25)**
- Ley 25.326: https://www.argentina.gob.ar/normativa/nacional/ley-25326-64790/texto
- AAIP obligations: https://www.argentina.gob.ar/aaip/datospersonales/responsables/obligaciones
- AAIP reform project: https://www.argentina.gob.ar/aaip/datospersonales/proyecto-ley-datos-personales
- Ley 26.529 and Ley 27.553: https://www.infoleg.gob.ar/
