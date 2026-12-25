# Architecture

## Tech Stack & Environment

- **Product:** Mewimed — dental medical record integral system, built primarily for
  dentists, with a clinical core reusable for a general medical record system.
- **Guiding architecture:** build a common clinical core — patients, appointments,
  users, notes, files, audit, and permissions — and leave the odontogram and
  treatments as modules.
- **Frontend:** latest version of **Angular**, using placeholder data from JSON files
  while the backend is still in development.
- **Backend (in development):** **Java Spring Boot**.
- **Environment:** browser-based web app; backend REST API + relational database planned.
- **Package tooling / formatting:** Angular CLI, npm, ESLint, Prettier (see Code Style).

---

## Architecture and Code conventions

### Module boundaries

- **Clinical core (shared, domain-agnostic):** patients, appointments, users, notes,
  files, audit, permissions. Must not depend on dental-specific concepts.
- **Dental modules (pluggable):** odontogram and treatments, built on top of the core.
- Keep dental-specific types and features isolated behind their own folders/services so
  the core can be reused for general medical records.

### Suggested folder layout (Angular)

```text
src/app/
  core/            # singleton services, auth, interceptors, guards, models shared app-wide
  shared/          # reusable UI components, pipes, directives
  features/
    patients/
    appointments/
    users/
    notes/
    files/
    audit/
    odontogram/
    treatments/
  assets/mock/     # JSON placeholder data mimicking API contracts
```

### Data access during development

- Components talk to feature services; services return typed models.
- While the backend is in development, services load placeholder JSON from
  `assets/mock/*.json` behind the same method signatures planned for the REST API.
- Swapping to the Spring Boot API should only require changing the service's data
  source, not the components.
- Model/interface shapes should stay aligned between frontend fixtures and backend DTOs.

### Angular conventions

- **Naming (official Angular style guide):**
  - Files: kebab-case with type suffix — `patient-list.component.ts`,
    `patient.service.ts`, `patient.model.ts`, `can-view-patients.guard.ts`.
  - Classes: PascalCase with suffix — `PatientListComponent`, `PatientService`,
    `Patient` (model) or `PatientModel` if disambiguation is needed.
  - Members/methods/variables: camelCase; private members prefixed with `_` only when
    needed by conventions; constants UPPER_SNAKE_CASE.
  - Selectors: kebab-case with project prefix, e.g. `mw-patient-card`.
  - Pipes: PascalCase + `Pipe` suffix (`FormatDatePipe`), camelCase name (`formatDate`).
- **Components:** standalone components (Angular default), one component per folder,
  small and single-purpose (aim < 400 lines per file); use `ChangeDetectionStrategy.OnPush`
  where practical.
- **Inputs/Outputs:** prefer signal-based `input()` / `output()` functions over decorators
  for new code; name outputs as events without `on` prefix.
- **Dependency injection:** use `inject()` in field initializers instead of constructor
  parameters for new code; services provided with `providedIn: 'root'` unless scoped.
- **State:** prefer signals (`signal`, `computed`, `linkedSignal`) for local/component
  state; use services for shared state; avoid `effect()` for state propagation.
- **Templates:** use built-in control flow `@if`, `@for` (always with `track`), `@switch`;
  avoid `*ngIf`/`*ngFor` in new code; no complex expressions or business logic in
  templates; keep templates accessible (semantic HTML, ARIA, labels).
- **Forms:** prefer typed Reactive Forms (`FormGroup`/`FormControl` with interfaces,
  `NonNullableFormBuilder`) for validation-heavy clinical forms.
- **HTTP & async:** use `HttpClient` through typed services; avoid nested `subscribe()`;
  prefer `async` pipe or `toSignal()`; handle errors explicitly; use RxJS operators
  (`switchMap`, `catchError`, `takeUntilDestroyed`) rather than manual cleanup.
- **Imports:** group Angular, third-party, then app imports; use TypeScript path aliases
  (`@core/...`, `@shared/...`, `@features/...`) instead of deep relative paths.
- **TypeScript strictness:** `strict: true`, `strictTemplates: true`, `noImplicitAny`,
  `strictNullChecks`; avoid `any`/`unknown` casts without a narrow guard.
- **Routing:** lazy-load feature routes; use functional guards and resolvers; route
  guards are UX only — real authorization is enforced by the backend.
- **Errors & user feedback:** centralize HTTP error handling in interceptors; show
  user-safe messages, never raw stack traces.
- **Tests:** unit tests as `*.spec.ts` next to the file; mock JSON fixtures and HTTP
  calls via `HttpTestingController`.
- **Formatting & linting:** Prettier + ESLint (Angular ESLint) enforced before commit;
  2-space indentation, single quotes, trailing commas per tooling config.

### Java / Spring Boot conventions

- Package by feature (`patients`, `appointments`, `users`, ...) under a base package.
- Layered flow: controller → service → repository; DTOs at the API boundary, entities
  internal; never expose JPA entities directly.
- Constructor injection; immutable DTOs (Java records where suitable); validation with
  Bean Validation (`@Valid`, `@NotNull`, ...) on request DTOs.
- Consistent REST naming (`/api/v1/patients/{id}`), typed exception handling via
  `@ControllerAdvice`, structured error responses.
- Use transactions at the service layer; parameterized queries only (Spring Data JPA).

---

## Code Style

Apply these across the codebase:

- Use strict types and type hints for arguments and return values everywhere.
- Do not nest control structures (`if`, loops) beyond 1 level, exceptionally 2 levels.
- Use `match` for complex conditionals — avoid `if/else if` chains or `switch`
  statements; avoid ternary operators.
- Prefer immutable data structures and functional programming paradigms.
- Avoid using arrays as collections — use dedicated collection classes.

> Where a rule depends on language support (for example `match`), use the closest
> idiomatic equivalent available in that language (e.g., Java pattern matching, or in
> TypeScript, guard clauses and small helper/predicate functions) rather than
> `if/else if` chains.

---

## Security Considerations

This system handles **protected health information (PHI)** and must be treated as
sensitive medical data.

### Authentication & authorization

- Authenticate users; hash passwords with a strong adaptive hash (BCrypt/Argon2).
- Enforce **role-based access control (RBAC)** — admin, dentist, staff — on the backend
  for every endpoint and record. UI route guards and hiding menu items are not security.
- Enforce least privilege; deny by default; verify record-level access (a dentist can
  only access patients they are authorized to see).
- Protect against brute force / credential stuffing (rate limiting, lockout/backoff).
- Choose cookie-based sessions with `HttpOnly`, `Secure`, `SameSite` flags, or carefully
  designed token auth; avoid storing long-lived tokens in `localStorage`.

### Data protection

- HTTPS/TLS everywhere; encrypt PHI at rest (database/storage) where applicable.
- Collect only necessary data; define retention and deletion policies.
- Never log PHI, credentials, or tokens; redact audit log details as needed.
- Placeholder JSON fixtures must contain **synthetic/anonymized data only** — never real
  patient information.
- Follow applicable health-data regulations and project-specific legal requirements
  (confirm jurisdiction-specific rules before production).

### Input, output & web protections

- Validate and sanitize all input on both frontend and backend (Bean Validation, Angular
  typed forms).
- Prevent injection: parameterized SQL/JPA queries only, never string concatenation.
- Prevent XSS: rely on Angular template escaping; never bypass sanitization
  (`bypassSecurityTrustHtml`, etc.) without explicit review; consider a strict CSP.
- CSRF protection for cookie-based sessions (Spring Security CSRF tokens); configure
  CORS with explicit origin allowlists — no wildcard with credentials.
- Avoid leaking stack traces or internal details in API errors and frontend messages.

### Files, audit & configuration

- Validate uploaded files (allowed MIME types, size limits, malware scanning); store
  outside the web root; serve through access-controlled endpoints, not public URLs.
- Write immutable audit entries for create/update/delete/access events (user, action,
  entity, timestamp); restrict audit access; protect logs from tampering.
- No secrets or credentials in frontend code or committed env files; use environment
  variables/secret storage per environment; keep `.gitignore` covering secrets.
- Keep dependencies and Angular/Spring Boot versions patched; review dependency updates.

### Argentina regulatory requirements (health data & medical records)

The primary market is **Argentina**. Health data is legally **sensitive personal data**
and medical records are subject to specific patient-rights law. This is a technical
compliance baseline, **not legal advice** — confirm current rules and any provincial
requirements with counsel before production.

#### Ley 25.326 — Protección de Datos Personales (Habeas Data, 2000)

Current baseline data-protection law (regulated by Decreto 1558/2001 and enforced by the
**AAIP**, Agencia de Acceso a la Información Pública).

- **Health data is sensitive data (Art. 2):** physical/mental health information gets the
  highest protection.
- **Collection of health data (Art. 8):** allowed for public/private health
  establishments and health professionals for patients under their care, respecting
  **professional secrecy**.
- **Consent & notice (Arts. 5–6):** consent must be free, express and informed; inform the
  data subject of the purpose, recipients, existence/identity of the database responsible,
  whether answers are mandatory, and rights of access/rectification/suppression.
- **Security (Art. 9):** adopt technical and organizational measures to prevent
  alteration, loss, unauthorized access/treatment and to detect deviations; see also
  **Disposición DNPDP 10/2008** (security measures for personal data processing).
- **Confidentiality (Art. 10):** duty of professional secrecy continues after the
  relationship with the data subject ends.
- **Data quality & purpose (Art. 4):** data must be accurate, adequate, relevant, not
  excessive, used only for the stated purpose, and destroyed when no longer necessary.
- **Data subject rights (Arts. 14–16):** access (response within **10 calendar days**),
  and rectification/update/suppression/confidentiality (within **5 business days**);
  deletion does not apply where a legal retention obligation exists.
- **Database registration (Arts. 21, 24):** personal databases (public and private, except
  exclusively personal use) must be registered with the **Registro Nacional de Bases de
  Datos Personales** (AAIP). Include a privacy notice visible to users per **Resolución
  AAIP 14/2018**.
- **International transfers (Art. 12):** restricted to countries/organizations with
  adequate protection levels or under approved safeguards (e.g., AAIP-approved contractual
  clauses per Disposición DNPDP 60/2016, binding corporate rules per Resolución AAIP
  159/2018). Relevant if using cloud providers/support outside Argentina.
- **Enforcement:** administrative sanctions (Art. 31) and criminal penalties for data
  offences (Código Penal arts. 117 bis and 157 bis).
- **Reform watch:** AAIP has a pending **Proyecto de Ley de Protección de Datos
  Personales** (Mensaje 87/2023) to modernize Ley 25.326 (GDPR-inspired). Design to
  GDPR-equivalent principles (privacy by design, breach handling, data subject rights,
  processor agreements) so migration is straightforward; verify whether a new law has
  been enacted before launch.

#### Ley 26.529 — Derechos del Paciente (2009, mod. Ley 26.742/2012)

Governs the **historia clínica** (medical record) and patient rights in health
professionals/institutions.

- **Historia clínica:** mandatory, chronological, foliated and complete record of all acts
  performed on the patient by health professionals and assistants; patient is the owner of
  their clinical record.
- **Retention:** medical records must be kept for at least **10 years**; longer retention
  applies for minors and legal/clinical requirements — make retention configurable and
  never hard-delete before expiry.
- **Access & copy:** patients have the right to access their clinical record and obtain
  copies; provide an export/download workflow and a documented request process.
- **Amendments:** corrections must not erase the original entry; use append-only
  revisions/notes with author, date, and reason. Aligns with the audit trail requirement.
- **Confidentiality & consent:** professional secrecy, informed consent for interventions,
  and protection of patient intimacy/autonomy (also reflected in Código Penal art. 156
  for breach of professional secrecy).
- **Design impact:** clinical notes, odontogram and treatment changes are **auditable
  events**, not silent overwrites; sensitive attachments require access control.

#### Ley 27.553 — Receta Electrónica y Teleasistencia (2020)

- If the system issues prescriptions or supports remote consultations, it must use
  authorized **electronic prescription** mechanisms and comply with Ministry of Health
  regulations implementing Ley 27.553 (implementation is staged via regulations).
- Not part of the v1 core per SRS, but design the treatments/prescriptions module so
  signed electronic prescriptions and telehealth encounters can be added later.

#### Provincial rules & practical checklist

- Provincial jurisdictions (e.g., Buenos Aires, CABA, Córdoba) may add health-record,
  telemedicine or data rules; confirm before deploying in each province.
- Engineering checklist derived from the above:
  1. Record consent and privacy notice acceptance (versioned, timestamped).
  2. Enforce record-level RBAC and professional-secrecy checks; audit every read/write.
  3. Encrypt in transit and at rest; define retention/legal-hold schedules (≥10 years for
     clinical records).
  4. Implement patient access/export and rectification request flows with SLA tracking.
  5. Register databases with AAIP and sign processor agreements before production; assess
     international transfers for cloud/hosting/support.
  6. Maintain a breach response procedure; never log PHI; never use real patient data in
     JSON fixtures or dev/test environments.
- Official references consulted (2026-12-25):
  - Ley 25.326 text: https://www.argentina.gob.ar/normativa/nacional/ley-25326-64790/texto
  - AAIP obligations & security/transfer guidance:
    https://www.argentina.gob.ar/aaip/datospersonales/responsables/obligaciones
  - AAIP reform project: https://www.argentina.gob.ar/aaip/datospersonales/proyecto-ley-datos-personales
  - Ley 26.529 and Ley 27.553: INFOLEG / Boletín Oficial, search by law number
    (https://www.infoleg.gob.ar/).
