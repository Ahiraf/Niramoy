<div align="center">

# Niramoy — নিরাময়

### An AI-assisted telemedicine and appointment platform for Bangladesh.

**Niramoy helps patients find verified doctors, book conflict-free appointments, consult over video, and keep a digital record of prescriptions and medical history. Doctors get a focused workspace for schedules and care, while administrators manage verification and platform operations.**

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-React_App_Router-000000?logo=next.js&logoColor=white&style=for-the-badge" alt="Next.js"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=for-the-badge" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=for-the-badge" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Drizzle_ORM-C5F74F?logo=drizzle&logoColor=black&style=for-the-badge" alt="Drizzle ORM"/>
  <img src="https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white&style=for-the-badge" alt="Vercel"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/roles-Patient_%7C_Doctor_%7C_Admin-informational?style=flat-square" alt="roles"/>
  <img src="https://img.shields.io/badge/AI-rule--based_%2B_LLM-success?style=flat-square" alt="AI modes"/>
  <img src="https://img.shields.io/badge/context-Bangladesh-orange?style=flat-square" alt="Bangladesh"/>
  <img src="https://img.shields.io/badge/course-CSE--356-critical?style=flat-square" alt="CSE-356"/>
</p>

<p align="center">
  <sub>
  <a href="#the-problem">The problem</a> ·
  <a href="#the-approach">The approach</a> ·
  <a href="#what-makes-it-different">What makes it different</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#core-experiences">Core experiences</a> ·
  <a href="#the-ai-layer">AI layer</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#known-limitations">Limitations</a> ·
  <a href="#run-it-locally">Run it</a> ·
  <a href="#faq">FAQ</a>
  </sub>
</p>

</div>

<br/>

---

## The problem

Healthcare access is difficult when discovery, booking, consultation, records, and follow-up live in separate places.

 🩺 A patient may need a verified doctor but have no reliable way to search by specialty, location, language, fee, rating, or availability.

 📅 A scheduling mistake can create an overlapping appointment, wasting time for both the patient and doctor.

 📱 Patients need phone verification, family accounts, waitlist notifications, and prescription history without coordinating those things manually.

 🧑‍⚕️ A doctor needs a practical workspace for availability, appointments, earnings, prescriptions, and patient care rather than another disconnected inbox.

 🛡️ A platform that handles health information needs strong boundaries around roles, verification, consent, emergency guidance, and safe AI behavior.

**Niramoy treats telemedicine as a coordinated care service, not just a video call.**

---

## The approach

Niramoy is built around three ideas:

<table>
<tr>
<td width="33%" valign="top">

### 1 · Make care easier to reach

Patients can discover doctors through a searchable directory, inspect profiles and available slots, book appointments, join consultations, and keep records in one place.

</td>
<td width="33%" valign="top">

### 2 · Keep scheduling correct

Availability rules, exceptions, booked appointments, cancellation windows, and time-zone conversion are handled by a pure scheduling engine. PostgreSQL rejects overlapping appointments at the database boundary as a final guarantee.

</td>
<td width="33%" valign="top">

### 3 · Use AI with clear safety boundaries

Rule-based triage always runs first. An optional language model can refine the result and draft visit summaries, but red flags short-circuit to emergency advice and every summary requires doctor review.

</td>
</tr>
</table>

The product is designed for Bangladesh, with Bangladesh Standard Time, Bangla-friendly workflows, BM&DC-aware doctor onboarding, local SMS verification, and a deployment path that works without paid infrastructure during development.

---

## What makes it different

### 1 · Verification is a workflow, not a badge

Bangladesh has no public bulk API for a complete licensed-doctor directory. Niramoy therefore uses an admin-led process: an administrator checks a BM&DC registration number, records it with the doctor's mobile number, and the doctor must match both before that registration path creates an account. Other applications enter a review queue.

### 2 · Booking correctness is enforced where it matters

Double-booking is prevented by a PostgreSQL `btree_gist` exclusion constraint over `tstzrange(start_utc, end_utc)`. A secondary unique index is also present, but the range constraint is what rejects partial overlaps with different appointment durations.

### 3 · The app remains useful without external services

With no `.env.local`, the project uses an in-process PGlite database and a transparent rule engine for AI features. Add a real `DATABASE_URL` or model credentials when you need shared persistence or LLM refinement; the application contract stays the same.

### 4 · AI supports care without pretending to be a clinician

Red-flag symptoms are handled before any model is called. Model failures fall back to rules, no code path can downgrade an emergency result, and AI-generated visit summaries are always returned with `requiresReview: true` for a doctor to edit and confirm.

### 5 · Demo data is explicit

The seeded directory contains 144 synthetic doctor profiles built on the real geography, facilities, and specialty structure of Bangladesh. Every seeded record is labelled **Demo profile**; no real physician's name or personal phone number is used.

---

## How it works

Niramoy follows a clear loop: **discover → book → consult → record → follow up**.

```mermaid
flowchart LR
    P["Patient signs in"] --> D["Search verified doctors"]
    D --> S["Choose a bookable slot"]
    S --> B["Book appointment"]
    B --> C["Join consultation"]
    C --> R["Review prescription and records"]
    R --> W["Review, family account, or waitlist"]
    W --> D
    A["Admin verifies doctor"] --> D
    T["Doctor manages availability"] --> S
    C --> AI["Optional triage or visit-summary assistance"]
    AI --> R
```

Patients use the public directory and patient workspace. Doctors manage availability, appointments, prescriptions, and earnings. Administrators handle staff access, doctor onboarding, verification queues, and directory operations.

---

## Architecture

Niramoy uses a Next.js application with server-side route handlers, a PostgreSQL-compatible data layer, domain repositories, and a safety-first AI service.

**In short:**

`Next.js + React → API route handlers → repositories → PostgreSQL / PGlite`

`AI triage and summaries → rule engine → optional OpenAI-compatible model`

<details>
<summary><strong>⚙️ Engineering decisions worth calling out</strong> (click to expand)</summary>
<br/>

- **Repositories own database access.** `lib/repositories/*` is the only layer permitted to touch the database, with lint rules enforcing that boundary.
- **Pure scheduling core.** Slot generation, booking validation, cancellation rules, and Bangladesh time rendering are isolated from the network and database so they can be tested exhaustively.
- **Database-level overlap protection.** Application validation gives a useful response, while the PostgreSQL exclusion constraint remains the authority under concurrent requests.
- **Safe model fallback.** The rule engine works without credentials and remains the fallback when every configured provider fails.
- **Role-aware administration.** The `/admin` surface is separate from the patient landing experience, while real protection comes from server-side session and role checks.
- **PHI-conscious observability.** Structured logging includes redaction helpers rather than dumping sensitive request data into logs.

</details>

---

## Core experiences

### Patient workspace

- Search and filter doctors by specialty, location, language, fee, rating, and availability.
- View doctor profiles, reviews, and bookable slots.
- Book, cancel, reschedule, and join appointments.
- Join video consultations when the appointment is within its allowed window.
- Keep medical-history records and prescriptions.
- Manage family accounts, notifications, reviews, and waitlist entries.
- Use AI-assisted symptom triage with ranked specialties and doctors.

### Doctor workspace

- Manage schedule, availability, exceptions, appointments, and earnings.
- Write prescriptions and generate an optional AI draft for review.
- Join consultation rooms from the schedule.
- Complete onboarding through the BM&DC-aware approval flow.

### Admin workspace

- Sign in through the separate `/admin` portal.
- Manage staff access with the invite code.
- Review sign-up approvals and doctor verification applications.
- Maintain the doctor directory and reference data.

---

## The AI layer

The AI layer is a refinement layer, not the decision-maker.

- **Triage:** red-flag symptoms such as chest pain, stroke signs, or self-harm short-circuit to emergency advice before any model is consulted.
- **Doctor matching:** the system combines urgency, specialty, and directory data to produce ranked recommendations.
- **Visit summaries:** an optional model drafts a summary, but every result is marked `requiresReview: true` and must be edited and confirmed by a doctor.
- **Fallback behavior:** if no model answers, the rule engine continues to serve safe triage and the summary remains undrafted.
- **Provider flexibility:** any provider that speaks the OpenAI `/chat/completions` protocol can be configured. Gemini credentials are tried in order, followed by OpenAI or the single-endpoint configuration.

Configure credentials in `.env.local` and run:

```bash
npm run ai:check
```

The check probes each configured credential and reports which provider answered. See [`lib/ai/providers.ts`](lib/ai/providers.ts) for the fallback chain.

---

## Doctor verification and data provenance

Niramoy does not pretend that Bangladesh has a public, complete doctor registry. The platform uses:

| Source | What it provides |
|---|---|
| [BM&DC verification service](https://verify.bmdc.org.bd/) | One registration-number verification at a time, behind a captcha; no official bulk API. |
| [data.gov.bd Doctor Directory](http://data.gov.bd/dataset/doctor-directory) | A limited reference extract, not a complete bookable provider list. |
| DGHS facility and provider references | Facility and organisational structure used to shape the directory. |

Seeded profiles are synthetic and clearly labelled. The de-identified reference extract at [`db/reference/dghs-doctor-directory.json`](db/reference/dghs-doctor-directory.json) keeps specialty labels, facilities, and geography while removing names, personal phone numbers, and home addresses.

---

## Tech stack

Every layer has a focused responsibility.

<details open>
<summary><strong>Frontend and application — the care experience</strong></summary>
<br/>

| Layer | Choice | Why |
|---|---|---|
| **Framework** | Next.js with React App Router | UI and serverless API routes in one application. |
| **Language** | TypeScript, with some legacy JavaScript modules | Typed backend and incremental migration of the existing UI. |
| **Authentication** | Hashed passwords + HttpOnly session cookies | Supports patient, doctor, and admin roles. |
| **Video** | Jitsi / Daily integration path | Consultation room permissions and provider configuration. |
| **SMS** | TextBee | Phone verification and reminders through a Bangladeshi SIM. |

</details>

<details open>
<summary><strong>Data and infrastructure — persistence that works locally</strong></summary>
<br/>

| Layer | Choice | Why |
|---|---|---|
| **Database** | PostgreSQL + Drizzle ORM | Production persistence with a compatible local path. |
| **Local fallback** | PGlite | Runs a clean checkout without a separate database server. |
| **Scheduling** | Pure TypeScript engine | Makes availability and boundary cases independently testable. |
| **Hosting** | Vercel-compatible deployment | Serverless routes, HTTPS, and production environment configuration. |
| **Jobs** | Vercel Cron path | Appointment reminders and no-show sweep are planned integrations. |

</details>

---

## Known limitations

The current repository is a working prototype, and its boundaries are important:

- 🧪 **Some route handlers still use the prototype in-memory store.** The PostgreSQL layer and directory migration are in place, but domains are moving across incrementally. See [`docs/IMPLEMENTATION_PLAN.md`](docs/IMPLEMENTATION_PLAN.md).
- 🔐 **Authorization work is still in progress for patient-scoped routes.** The current build must not be exposed to real patient data until the documented findings are fixed and verified.
- 👤 **Accounts are still in memory in the prototype path.** A server restart can clear accounts; passwords are hashed.
- 🎥 **The video room is a styled placeholder by default.** Configure a provider for real media; public Jitsi rooms are refused in production unless explicitly enabled.
- 💳 **Payments are mocked.** This is within the current project scope.
- ⏰ **Cron reminders and no-show sweeps are not scheduled yet.**
- 🤖 **AI is not medical advice.** Emergency symptoms should be handled by appropriate local emergency or clinical services.

[`docs/REGULATORY_ASSUMPTIONS.md`](docs/REGULATORY_ASSUMPTIONS.md) records what is established, what is assumed, and what requires review before real patient use.

---

## Run it locally

### Prerequisites

- Node.js with npm
- PostgreSQL only if you want an external database; otherwise PGlite is used automatically

### 1 · Install and initialize

```bash
npm install
npm run db:migrate
npm run db:seed
npm run dev                 # http://localhost:3000
```

With no `.env.local`, these commands use an in-process PostgreSQL-compatible database stored in `.pglite/`. Set `DATABASE_URL` to use a real PostgreSQL server instead.

### 2 · Run checks

```bash
npm test                    # unit + integration suites
npm run test:concurrency    # needs a real server; see docker-compose.yml
npm run lint
npm run typecheck
npm run build
npm run verify              # all of the above, in order
```

### 3 · Try the seeded accounts

All three demo accounts use password `niramoy123`:

| Role | Email | Workspace |
|---|---|---|
| Patient | `nabila@example.com` | Seeded appointments, records, and prescription |
| Doctor | `ayesha@example.com` | Schedule, availability, earnings, and prescription writer |
| Admin | `sakib@example.com` | Verification queue, directory, and specialties at `/admin` |

### 4 · Show a live consultation

```bash
npm run demo:live               # starts 2 minutes ago, runs 20 minutes
npm run demo:live -- --in 5     # starts 5 minutes from now
npm run demo:live -- --minutes 45
```

Restart `npm run dev` afterwards when using PGlite, because the already-running server owns its own database copy. For real two-way video during development, add:

```env
VIDEO_PROVIDER=jitsi
```

The consultation room opens 15 minutes before the appointment and closes 30 minutes after it ends. For two devices, use HTTPS; browsers do not grant camera and microphone access to a plain HTTP LAN address.

---

## Project structure

```text
Niramoy/
├── app/                        Next.js UI and API route handlers
│   ├── components/             landing, auth, patient, doctor, admin, shared UI
│   └── api/                    authentication, doctors, appointments, AI, records
├── lib/
│   ├── db/                     schema, migrations, and database client
│   ├── repositories/           the database access boundary
│   ├── scheduling/             pure slot-generation and booking engine
│   ├── ai/                     triage, matching, summaries, and providers
│   ├── auth/                   password and session helpers
│   └── data/                   geography, facilities, specialties, demo doctors
├── scripts/                    migration, seed, reset, and live-demo helpers
├── test/                       Jest setup and integration harness
├── docs/                       architecture, database, AI safety, and regulatory notes
├── db/reference/               de-identified DGHS reference extract
└── .env.example                environment configuration reference
```

---

## FAQ

<details>
<summary><strong>Can I run Niramoy without PostgreSQL?</strong></summary>
<br/>
Yes. Leave `DATABASE_URL` unset and the project uses PGlite in `.pglite/`. Use a real PostgreSQL server when you need a shared database or production deployment.
</details>

<details>
<summary><strong>Does the AI decide what care a patient receives?</strong></summary>
<br/>
No. The rule engine and optional language model provide triage, recommendations, and drafts. Emergency rules cannot be downgraded, and doctors must review AI-generated visit summaries before they reach a patient record.
</details>

<details>
<summary><strong>How are doctors verified?</strong></summary>
<br/>
An administrator manually checks a BM&DC registration number and records it with the doctor's mobile number. The doctor must match both to use the approved registration path; other applications go to the admin verification queue.
</details>

<details>
<summary><strong>Why does the video room not work on my LAN IP?</strong></summary>
<br/>
Browsers require a secure context for camera and microphone access. Use one machine with two browser profiles, or expose the development server over HTTPS. Configure a video provider for real media; otherwise the room is an intentionally scoped placeholder.
</details>

<details>
<summary><strong>Where are the important design and safety details?</strong></summary>
<br/>
See [`docs/DATABASE.md`](docs/DATABASE.md), [`docs/TESTING.md`](docs/TESTING.md), [`docs/TRACEABILITY.md`](docs/TRACEABILITY.md), [`docs/REGULATORY_ASSUMPTIONS.md`](docs/REGULATORY_ASSUMPTIONS.md), and [`docs/IMPLEMENTATION_PLAN.md`](docs/IMPLEMENTATION_PLAN.md).
</details>

---

<div align="center">

**Niramoy — নিরাময়** · Care, connected.

</div>
