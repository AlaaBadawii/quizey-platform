# Quizey

Quizey is an assessment backend for teachers and students. A teacher can draw questions from a personal bank, publish a timed exam, grade a mix of objective answers and essays, and see which questions need another lesson. A student can find available exams, resume the paper they started and review their results under the teacher’s feedback policy.

**Current implementation.** Python and Flask serve the assessment API. MySQL holds versioned exams, attempt papers and grades. Redis manages session revocation. The core assessment stages are complete through student review. Platform services are in progress, and the web client and educational AI are planned.

## About this repository

Quizey’s source code is private. This README documents the product, its implemented architecture, the evidence behind its engineering claims and the work ahead.

## Table of contents

- [Product vision](#product-vision)
- [What Quizey provides today](#what-quizey-provides-today)
- [Backend architecture](#backend-architecture)
- [Domain model](#domain-model)
- [Assessment lifecycle](#assessment-lifecycle)
- [Grading engine](#grading-engine)
- [Teacher insight](#teacher-insight)
- [Student experience](#student-experience)
- [Reliability engineering](#reliability-engineering)
- [API surface](#api-surface)
- [Testing and engineering quality](#testing-and-engineering-quality)
- [AI-first direction](#ai-first-direction)
- [Production and infrastructure](#production-and-infrastructure)
- [Technology stack](#technology-stack)
- [Key engineering decisions](#key-engineering-decisions)
- [Current status and roadmap](#current-status-and-roadmap)

## Product vision

The first users are individual teachers and students. A teacher can conduct a single exam or use its results to plan another lesson. A student can take a teacher’s assessment today. The independent study workflow, where the learner starts with their own materials and chooses what to practise next, is planned.

| Persona | Question Quizey aims to answer | Scope |
| --- | --- | --- |
| Teacher, trainer or coach | Which questions exposed a gap, and which answers still need my judgment? | Authoring, evaluation and class-level results are implemented in the API. |
| Student or trainee | What did I understand, and what should I practise next? | Attempts, history and policy-controlled review exist. Personalized practice and progress measurement are planned. |
| School or training organization | How is a group progressing over time? | A longer-term audience. Current reporting is scoped to a teacher’s assessments. |

**Assess → Understand → Improve → Measure Again → Repeat**

The product goal is for scores to lead to useful feedback and for a later assessment to show whether learning improved. Exam records and teacher analytics support the first steps of that loop. Demonstrating learning improvement will require a defined measure and pilot evidence. Future AI suggestions should cite the material or rubric behind them, respect the teacher’s or learner’s authority and be evaluated before they influence consequential decisions.

## What Quizey provides today

Teachers and students interact through a REST API. The following capabilities are implemented in the backend.

### Authentication & authorization

- Registration with role (`student` / `teacher`), email + password validation, password hashing.
- Login issues JWT access and refresh tokens for a session. Refresh preserves that session’s identity and lifetime boundary. Logging out revokes the session, including tokens issued earlier in that login.
- Redis stores expiring revocation records. Independently established logins have separate session identities. Protected requests fail closed when revocation status cannot be checked.
- The API resolves the user’s current role from the database. Teacher and student routes apply role gates where required, and services check ownership for resources such as exams, attempts and evaluations.

### Exam & content management

- Exam creation, editing, listing, and retrieval with ownership enforcement (teachers manage only their exams).
- Question types: **multiple choice**, **true/false**, **multi-select**, **essay**, **matching**, **ordering**, **coding**, and **file upload** (file submission/storage deferred to infrastructure work).
- Publish validation per question type (option counts, correct-answer counts, rubric presence for manual-review questions).
- Scheduling windows, archiving, duplication, template cloning, version comparison, and rollback.
- **Version families via copy-on-write**: published exams are immutable; editing one creates a new draft version. Publishing a version that goes live supersedes the live sibling. A future-dated replacement is refused if it would displace a currently live version. Question options and full grading configuration — including rubrics — are deep-copied onto the new version.
- Question **soft-delete** (`deleted_at`) when student answers *or* an attempt paper reference the question, so grading and audit trails stay intact; hard delete when ungraded and unreferenced.
- Question locking on publish (`locked_at`) — no edits after publication.

### Question bank

- Teachers maintain their own reusable question libraries with categories, tags, topics, difficulty levels, and Bloom's taxonomy levels, plus search and filtering.
- **Copy-on-attach semantics**: attaching bank content to an exam deep-copies it into an exam-local snapshot, so later bank edits can never mutate delivered exams, attempts, or grades.
- **Bounded CSV import.** Files can contain up to 500 data rows and 5 MB. Each row uses the same validation as individual authoring. Valid rows commit independently, and the response identifies invalid rows by line number.

### Question formats

| Format | Student response and grading | Implementation boundary |
| --- | --- | --- |
| Multiple choice | Select one option. Automatic scoring checks its identity. | Option order can change without changing correctness. |
| True/false | Select one of two options. Automatic scoring checks the selected answer. | Publication validates the options and correct-answer count. |
| Multi-select | Select a set of options. Automatic scoring supports partial credit. | The exam controls the deduction for wrong selections. |
| Essay | Submit text for a teacher to evaluate against rubric criteria. | An answered essay remains pending until graded. |
| Matching | Pair items with targets. Correct pairs earn proportional credit. | Invalid targets and reused targets are rejected. |
| Ordering | Submit an ordered sequence of items. | Automatic scoring requires the exact order. |
| Coding | Submit code in an allowed language. Teachers can provide instructions and starter code. | A teacher evaluates the response. There is no code-execution grader. |
| File upload | The authoring model recognizes the type and validates its configuration. | Binary answer submission and storage are deferred. |

CSV import currently accepts multiple choice, true/false, multi-select and essay rows. The interactive authoring API supports the wider type model.

### Assessment delivery

- **Attempt lifecycle**: start/resume, pause/resume, submit, lazy expiry, results.
- Attempts are **family-aware** — a student resumes the in-progress attempt anywhere in the exam's version family and new attempts target the newest published version.
- **Frozen attempt paper**: the question set *and* its order are selected and persisted exactly once, atomically with the attempt row at start. The paper is the source of truth for answer validation and grading; resume never recomputes or re-shuffles it. (Attempts created before this mechanism existed derive their paper from the exam version.)
- Configurable exam rules, enforced at start: `max_attempts` (across the whole version family), an availability window (`available_from` / `available_until`), and an optional `access_code`.
- **Seeded shuffle and question pools**: per-exam `shuffle_questions`, `shuffle_options`, and `pool_size` (draw a random subset of the question list). Selection and order are seeded per attempt, so a given attempt always resolves to the same paper; option order is a deterministic delivery-time permutation, and answers are graded by option identity — never by displayed position.
- Timing model: per-attempt active-time limit (`duration_minutes`, or untimed), an absolute wall-clock `deadline_at`, and per-exam pause policy (`allow_pausing`). Attempt telemetry records what actually happened (`started_at`, real `submitted_at`, paused time), separate from the configured rules.
- **Lazy expiration**: an attempt that runs out of active time or passes its wall-clock deadline is auto-finalized and evaluated for grading on the next applicable attempt interaction. No background scheduler is required.

### Grading

- **Auto-grading** for multiple choice, true/false (all-or-nothing), matching (partial credit), and ordering (exact match).
- **Multi-select partial credit** with an exam-level numeric wrong-selection penalty.
- **Weighted questions** (`weight`) and **bonus questions** (`is_bonus`) with a defined, tested order of operations.
- **Manual grading** for essay and coding answers, driven by **rubrics**: a teacher-facing grading queue and a rubric-score grading endpoint.
- Per-question feedback in results (correctness, awarded points, and, for manual items, criterion scores).
- **Pass/fail verdicts**: an optional per-exam `passing_score` produces a pass/fail verdict that is persisted durably on the attempt record alongside the score.

### Integrity

- An **append-only audit log** (ORM guards + database triggers) recording key auth, publishing, versioning, grading, and submission events.
- Selected writes support keyed retries with 24-hour response retention. See [Reliability engineering](#reliability-engineering) for the concurrency boundary.
- All-or-nothing transactions via a nestable `atomic()` context manager.

## Backend architecture

Quizey is a **Flask modular monolith** following a layered application design:

```
Route → Service → Model → Database
```

Routes parse input, apply access checks, call services and return responses. Services coordinate domain rules and validation. Models define the schema and enforce shared constraints. A grading **coordinator + strategy registry** provides a plugin-like extension point for question types; a shared batch-rescoring module lets teacher analytics and grade export reuse the exact same scoring functions.

```
app/
├── auth/          # Blueprint: register, login, refresh, logout, profile
├── exams/         # Blueprint: exam, question and option management, publish, versioning,
│                  #   teacher results/analytics/export, student discovery
├── attempts/      # Blueprint: attempt lifecycle routes + student history
├── grading/       # Blueprint + grading coordinator + question-type strategies
├── question_bank/ # Blueprint: bank CRUD + CSV import routes
├── models/        # SQLAlchemy models (see Domain model)
├── services/      # Business logic: one module per domain above
├── extensions/    # Flask extension instances (database, JWT, Redis, migrations)
├── config/        # Environment-based configuration (development / testing / production)
└── utils/         # Cross-cutting: RBAC, idempotency, transactions, response helpers
```

### Architecture overview

```mermaid
flowchart TD
    API["Flask API"] --> Auth["Authentication and role checks"]
    Auth --> Redis["Redis session revocation"]
    API --> Services["Authoring, attempts and grading services"]
    Services --> Scoring["Question strategies and scoring rules"]
    API --> Reports["Results, analytics and CSV export"]
    Reports --> Scoring
    Services --> DB["MySQL assessment records"]
    Reports --> DB
```

The diagram shows the runtime dependencies. The application factory wires database, JWT, Redis and migration extensions for the selected environment. Role gates and idempotency checks wrap the relevant routes. The transaction boundary lives with the service operation, and models enforce constraints shared across service paths.

Key structural properties:

- **Application factory** (`create_app`) with environment-driven configuration and a `/health` endpoint.
- **Blueprints per domain**, each registered under `/api/v1/...`.
- **Service boundaries.** Routes parse requests and dispatch to domain services. Publishing, attempt selection, grading and reporting can be tested independently of HTTP.
- **Shared scoring inputs.** The coordinator batch-loads option and selection data into a grading context. Question strategies consume that context without querying once per question. Analytics and CSV export reuse the scoring functions through a shared batch module.
- **Teacher and student visibility are explicitly separated** — teacher inspection and student result paths share domain logic but never share an authorization boundary. Per-exam review policies build on this separation.
- **Cross-cutting concerns are utilities, not layers**: RBAC decorators, an idempotency decorator, a nestable transaction context manager, and a reusable state-machine mixin.

## Domain model

The current model declares 15 application tables. Alembic tracks their evolution. Session revocation resides in Redis.

```text
User (teacher) → Exam version → Question → Option
                     │             └→ Rubric → Rubric criterion
                     └→ Other versions in the same exam family

User (student) → Attempt → Ordered paper entries → Questions on the version
                     └→ Answer → Selected options
                            ├→ Evaluation → Criterion scores and rubric snapshots
                            └→ Grade corrections

Users and domain actions → Audit entries
Retry-sensitive requests → Idempotency records
```

| Table | Purpose |
|-------|---------|
| `users` | Accounts with role (`student` / `teacher`); email/username unique |
| `exams` | Assessment config: title, lifecycle status, version number, `review_policy`, `max_attempts`, timing/access rules, assessment rules (shuffle, pools, passing score), `multi_select_penalty`, `exam_type`, `root_exam_id` (version family) |
| `questions` | Question text, 8-value `question_type`, `points`, `weight`, `is_bonus`, `requires_manual_review`, `type_config` (new types), bank/taxonomy columns, `locked_at`, `deleted_at` (soft delete), copy lineage |
| `options` | Answer options with `is_correct` flag |
| `attempts` | One row per attempt: `status` (state machine), timing telemetry, durable `score` / `passed` |
| `answers` | One row per (attempt, question) — unique constraint; single-select via `selected_option_id`, free-text via `text`, structured payloads via `response_json` |
| `answer_options` | Join rows for multi-select selections (unique per answer+option) |
| `attempt_questions` | The frozen per-attempt question paper: one row per selected question, position-ordered, written once inside the start-attempt transaction |
| `grade_overrides` | Append-only grade-correction history (old score, new score, reason, grader, timestamp) |
| `rubrics` | Grader-agnostic grading contract for a question (one-to-one) |
| `rubric_criteria` | Evaluation axes with `label`, `max_points` (fractional), `position` |
| `answer_evaluations` | Durable per-answer grading result (grader-agnostic `mechanism`); `pending` vs `graded` |
| `evaluation_criterion_scores` | Per-criterion awarded points + snapshots of the criterion definition |
| `idempotency_keys` | Tracks in-progress and completed requests by user, operation and client key, with a replay window. |
| `audit_logs` | Immutable, append-only record of sensitive actions |

### Notable design properties

- **Version families via `root_exam_id`** (self-referential foreign key). A family is the root plus every exam whose `root_exam_id` points at it. Attempt limits are enforced across the family; in-progress attempts stay frozen to the version they started.
- **Copy-on-write versioning.** Published exams are immutable. Editing one deep-copies questions, options (including correctness), and grading configuration (weight, bonus flag, manual-review flag, and rubric + criteria) into a new draft version. The old version remains live and gradable while the new draft is edited. Rollback restores content into a new version; versions can be listed and compared.
- **An attempt's paper is frozen at start.** Question selection, pools, and shuffle are computed exactly once — inside the transaction that creates the attempt — and persisted as that attempt's paper. A new exam version gets a fresh paper for *new* attempts; an in-progress attempt keeps the paper it started with.
- **Rubric evidence survives changes.** Criterion scores retain the label, maximum and position used for the evaluation. Reports can recompute objective awards from the attempt’s paper and shared scoring rules.
- **Pending is not zero.** A manual answer awaiting review has `total_awarded = NULL` and is never presented as a numeric score. An attempt stays `SUBMITTED` until every manual evaluation is graded. The attempt has no final verdict while that work is pending.
- **Soft delete only where audit matters.** Questions with student answers (or frozen-paper references) are soft-deleted; ungraded questions are hard-deleted. Exams have no soft-delete column — archiving is a lifecycle state.
- **Review policy is version config.** Each exam version carries its own `review_policy`; copies inherit it, and a historical attempt is always read against the policy of the version it was taken on.

For example, a teacher may correct a bank question after the first class has taken the exam. Attaching the revised item to a new draft changes what the next class sees. The first class’s submissions still refer to the questions and options they received. A rollback likewise produces a new draft without changing those records.

## Assessment lifecycle

Attempt statuses are enforced by a **state machine** (`StateMachineMixin`) at the ORM level — assigning an illegal status raises `InvalidTransitionError` before anything hits the database. `GRADED` is terminal.

```mermaid
stateDiagram-v2
    [*] --> in_progress : start / resume
    in_progress --> paused : pause (if allow_pausing)
    paused --> in_progress : resume
    in_progress --> submitted : submit
    in_progress --> submitted : lazy expiry
    paused --> submitted : lazy expiry
    submitted --> graded : grading complete
    graded --> [*]
```

Lifecycle rules worth calling out:

- **Resume resumes the same paper.** The question set and its order are persisted at start, so a returning student is always handed exactly the paper they began — regardless of exam edits or rule changes since.
- **Resume over restart.** A student with an `in_progress` or `paused` attempt anywhere in the family resumes it (after an expiry check) rather than starting a new one. Availability-window and access-code gates apply only to *new* starts — a frozen attempt is exempt.
- **Lazy expiry, no scheduler.** When an attempt interaction detects that active time or the wall-clock deadline has expired, it records the actual submission time and runs grading in the same transaction. An answered manual item can still require teacher review.
- **Pause stops the active clock, not the wall clock.** `total_paused_seconds` accumulates paused intervals; a configured `deadline_at` keeps advancing while paused.
- **Manual review blocks finalization.** Grading a submitted attempt with any pending manual answer keeps it `SUBMITTED`; the final pending manual evaluation transitions it to `GRADED`.
- **Submission retries.** The service rechecks the attempt state inside its transaction. A completed retry with the same key can replay the original success. A competing in-flight request can receive a conflict.

Published versions can be archived, allowing existing attempts to finish. A draft can enter review before publication. Restoring archived content starts a new draft in the family.

### Timing model

Assessment configuration lives on the exam; attempt telemetry lives on the attempt:

- **`Exam.duration_minutes`** — active-time limit (`NULL` = untimed).
- **`Exam.deadline_at`** — absolute wall-clock cutoff (`NULL` = none).
- **`Attempt.started_at` / `submitted_at`** — `submitted_at` is always the *real* finalization timestamp, never the configured deadline.
- **`Attempt.paused_at` / `total_paused_seconds`** — drive derived `total_elapsed_seconds` and `active_time_seconds`.

Effective remaining time is the smaller of active-duration remaining and wall-clock remaining; `NULL` for a fully untimed attempt; `0` once expired.

## Grading engine

Grading is split into two responsibilities:

1. **Strategies** (one per auto-gradable type) produce a *neutral* verdict — exact-match correctness plus, for multi-select, raw counts. They never award points and never query the database.
2. The **coordinator** owns all scoring rules and applies them in a fixed, documented order.

### Per-question scoring pipeline

```
raw performance
  → base award from exact correctness or a partial-credit fraction
    (multi-select applies the wrong-selection deduction inside that fraction)
  → weight multiplier           (effective = base × weight)
  → bonus constraint            (contribution clamped ≥ 0)
  → exam aggregation
```

### Grading features implemented

| Feature | Behavior |
|---------|----------|
| **Multiple choice / true/false** | All-or-nothing: `points` if correct, else `0`. |
| **Multi-select partial credit** | `fraction = max(0, selected_correct − selected_wrong × penalty) / total_correct`, clamped to `[0, 1]`; awarded as `points × fraction`. The penalty is an **exam-level numeric policy** (`multi_select_penalty`, default `0.0` = no deduction). A `0` penalty is valid and triggers an advisory warning, never a rejection. |
| **Matching** | Automatic grading with partial credit (`correct_pairs / total_pairs`); a submitted mapping must cover each item and use each target once. An unanswered question earns zero. |
| **Ordering** | Automatic grading, exact match only. |
| **Weighted questions** | `effective_points = points × weight` (weight > 0, default `1.0`); applies to normal and bonus questions. |
| **Bonus questions** | Excluded from the normal denominator; earned points are *added* to the score; a bonus can never reduce a score (contribution clamped ≥ 0). Percentage is intentionally **not capped at 100** — a perfect normal score plus earned bonus can exceed 100%. |
| **Manual grading (essay, coding)** | Open-ended answers are graded against a rubric. Rubric scores are normalized onto the question's points (`rubric_fraction = total_awarded / Σ max_points`), then weight/bonus rules apply unchanged. |
| **Per-answer evaluation** | One durable `AnswerEvaluation` per answer (`answer_id` UNIQUE), grader-agnostic via a `mechanism` field (`manual` today; `ai` reserved). Criterion scores are snapshotted for historical reproducibility. |

For example, a teacher awards 6 out of 8 rubric points on a 10-point essay. That earns 7.5 points before weighting. At a weight of 2, the essay contributes 15 points against 20 available. If a teacher later corrects the grade, the evaluation, correction history and recalculated attempt are written together.

### Manual grading flow

1. A question marked `requires_manual_review` accepts free-text (or code) answers instead of option selections.
2. On submit, a durable `pending` evaluation is created — the attempt stays `SUBMITTED`.
3. The teacher pulls the manual-grading queue (oldest-submitted first, teacher-owned exams only).
4. The teacher posts per-criterion `awarded_points` (0 ≤ awarded ≤ max, fractional allowed) to the grading endpoint. The server derives the total, validates every criterion (missing / unknown / duplicate / out-of-range → 422), persists evaluation + snapshots, and re-grades the attempt **in one transaction**. The grade route is idempotent.
5. Grading the final pending answer transitions the attempt to `GRADED`.

Unanswered manual questions score `0` (never "pending"). Rubric regrades update the authoritative evaluation, and an append-only **grade-override** history records every correction (old score, new score, reason, grader, timestamp). Teachers can view the full correction history for any answer, and grade corrections always preserve the audit trail — the current grade and its history are never conflated.

---

## Teacher insight

A teacher can move from a class-level result to the exact paper behind one student’s score.

- **Result inspection.** List attempts for an owned exam version and read one complete historical attempt result, with standard ownership checks. Reads follow the attempt's frozen paper (soft-deleted snapshots included), so later versions, rollbacks, and bank edits never move history.
- **Live analytics.** Per-exam aggregates (totals, completed/pending counts, average score, pass rate, score distribution) plus per-question performance (average awarded vs. available points), computed live in SQL with batched rescoring — `scope=version` by default, `scope=family` only on explicit request. Pending manual work is counted but never averaged. No caching, no background jobs.
- **Streamed grade export.** The export streams one row per attempt. Pending work remains visible, with final score fields left empty. Export and analytics use the same batched scoring functions.
- **Teacher/student visibility is explicitly separated**: shared domain logic, but teacher reads and student reads never share an authorization boundary. Exam review policies build on this separation.

---

## Student experience

The student API covers discovery, participation and individual review.

- **Exam discovery.** A student-only listing of every published exam with its current window state (`upcoming` / `open` / `closed`, same predicates as the start gate) and access-code presence as a boolean. The discovery response omits the access code, questions and teacher-only details.
- **Attempt history.** A student can retrieve attempts across exams with a status summary and a bounded result limit. Each entry retains the historical exam version.
- **Review-gated results.** Each exam carries a `review_policy` (`always` / `after_close` / `never`, default `always`): answer-key feedback (correctness, selections, submitted payloads, rubric detail for supported answer formats) is withheld until the policy allows, while the **finalized score stays visible**. Historical attempts read their own version's policy, so later edits can never rewrite the past.

## Reliability engineering

**Retries and concurrency.** Answer submission, attempt submission, rubric grading and grade correction accept a client idempotency key. A unique database constraint scopes the key to a user and operation. A completed request can replay its response for 24 hours. An overlapping request can receive a conflict while the first is in progress. A cleanup command expires old records and clears stale reservations.

The concurrency test sends ten submissions with the same key from separate clients. More than one client can receive a success through replay. The assertion that matters for a gradebook is the stored outcome: one graded attempt, one completed request record and one submission audit entry. This is evidence for that retry scenario on a shared test database.

- **Atomic transactions.** The `atomic()` context manager is nestable — only the outermost call commits/rolls back — so multi-step operations (e.g., submit + grade + audit) commit or roll back together.
- **State-machine enforcement.** Illegal status transitions raise at the ORM level, not just at the service layer.
- **Immutable audit log.** `audit_logs` rows cannot be updated or deleted: SQLAlchemy `before_update`/`before_delete` listeners raise, and database triggers reject even raw-SQL writes. Used for auth (login/logout), publishing, versioning, attempt submission, manual grading, and grade corrections.
- **Batch-loaded grading.** The coordinator loads options and selections in batches. A strategy can assess a question from those inputs without issuing its own option query.
- **Authorization.** Role gates check eligibility for teacher and student operations. Ownership checks restrict grading and analytics to the teacher’s own exams, and student result reads to their own attempts.

## API surface

Assessment endpoints use the `/api/v1` prefix. The process liveness check is `GET /health`. The paths below are relative to the API prefix. Braces stand for resource IDs.

| Domain | Operations | Behavior |
| --- | --- | --- |
| Accounts | `POST /auth/register`, `POST /auth/login`, `GET /auth/me` | Create a teacher or student account, obtain a token pair, or inspect the current profile. |
| Sessions | `POST /auth/refresh`, `POST /auth/logout` | Refresh within a login session or revoke it. |
| Exam authoring | `GET /exams`, `POST /exams`, `GET /exams/{id}`, `PUT /exams/{id}` | List, create, inspect or revise an exam. |
| Release and availability | `POST /exams/{id}/publish`, `POST /exams/{id}/schedule`, `POST /exams/{id}/archive` | Validate content, manage a publication window or retire a version. |
| Version history | `POST /exams/{id}/version`, `GET /exams/{id}/versions`, `GET /exams/compare`, `GET /exams/{id}/activity` | Create a draft, inspect its family and compare content and activity. |
| Restore and reuse | `POST /exams/{id}/rollback-to/{target}`, `POST /exams/{id}/duplicate`, `POST /exams/{id}/clone-from-template` | Restore content within a family or make an independent exam. |
| Rules | `GET /exams/{id}/rules`, `PUT /exams/{id}/rules` | Read or change delivery and scoring rules. Changes to published content create a draft. |
| Exam questions | `POST /exams/{id}/questions`, `PUT /exams/{id}/questions/{question}`, `DELETE /exams/{id}/questions/{question}` | Manage exam-local items with publication and historical-reference checks. |
| Options | `POST /questions/{id}/options`, `PUT /questions/{id}/options/{option}` | Author and update answer choices. |
| Question bank | `GET /question-bank`, `POST /question-bank`, `GET /question-bank/{id}`, `PUT /question-bank/{id}`, `DELETE /question-bank/{id}` | Search, inspect and manage the teacher’s reusable library. |
| Bank import and attachment | `POST /question-bank/import`, `POST /exams/{id}/questions/from-bank/{item}` | Import CSV rows or copy a bank item onto an exam. |
| Discovery and history | `GET /exams/available`, `GET /attempts/history`, `GET /exams/{id}/attempts` | Discover exams and review personal attempts across exams or within one exam family. |
| Attempt delivery | `POST /exams/{id}/attempts`, `GET /attempts/{id}`, `GET /attempts/{id}/questions` | Start or resume, inspect timing and retrieve the paper. |
| Participation | `POST /attempts/{id}/pause`, `POST /attempts/{id}/resume`, `POST /attempts/{id}/answers`, `POST /attempts/{id}/submit` | Manage active time, answer questions and submit for grading. |
| Student result | `GET /attempts/{id}/result` | Retrieve the student’s result under the historical version’s review policy. |
| Teacher inspection | `GET /exams/{id}/results`, `GET /exams/{id}/results/{attempt}` | List attempts for a version or inspect one learner’s paper and result. |
| Reporting | `GET /exams/{id}/analytics`, `GET /exams/{id}/export/grades.csv` | Analyze performance and stream grades for a version or family. |
| Manual evaluation | `GET /grading/exams/{id}/grading-queue`, `POST /grading/answers/{id}/grade` | Find pending evaluations and record criterion-level awards. |
| Corrections | `PUT /grading/answers/{id}/grade`, `GET /grading/answers/{id}/grade-history` | Correct a graded answer and inspect its history. |

The authenticated student index at `GET /attempts/` identifies the attempts API. Personal attempt history is available at `GET /attempts/history`.

## Testing and engineering quality

Most application tests build a fresh SQLite database from the models. Route tests exercise authorization and response visibility, service tests cover domain rules, and concurrency tests share a temporary database across clients. A separate MySQL suite runs Alembic migrations against a scratch schema, including database-specific behavior that model-created SQLite tables cannot verify.

| Run | Result | What it covers |
| --- | --- | --- |
| Student workflow milestone | 1,116 passed | 1,097 application tests plus 19 migration tests on scratch MySQL 8.0.46. The milestone also recorded 181 subtests. |
| Post-Redis regression | 1,151 passed, plus 164 subtests | Historical application run with the MySQL migration module explicitly excluded. |
| Focused showcase verification | 77 passed, plus 29 subtests | State transitions, multi-select grading, teacher analytics and concurrent submission with disposable SQLite and Redis. |

The focused run exercised four modules. The most recent recorded MySQL result predates the session-revocation migration. Verification of the current migration chain on MySQL remains open.

### Test design and coverage

Factories construct users, exams, questions, options, attempts and answers. Scenario builders compose those records into complete exam-taking workflows. A shared test case creates the application and a fresh SQLite schema for each case. The concurrency harness uses a barrier to start competing clients against a shared temporary database.

| Area | Examples of assertions |
| --- | --- |
| Accounts, roles and sessions | Registration validation, login, refresh, logout, current profile, cross-role refusals, independent logins, session revocation and Redis unavailability. |
| Assessment lifecycle | Frozen papers, pauses and deadlines, submit retries, personal history and review timing. |
| Grading | Multi-select penalties, weights, bonus denominators, pass/fail thresholds, rubric normalization, pending work and corrections. |
| Authoring and reporting | Publish validation, version comparison and rollback, scheduling, bank attachment and CSV import, teacher analytics, grade export and student discovery. |
| Storage and integrity | Model constraints, historical references, state transitions, transaction rollback and append-only audit records. |
| Database migrations | Upgrade to the Alembic head, MySQL-specific types and triggers, and downgrade/upgrade checks using a disposable schema. |

Regression cases preserve behavior discovered during manual QA, including reads after a rollback, a bank edit or a question deletion. Query-sensitive reporting checks also cover batch loading. Application tests that build tables from the models cannot identify drift in the migration chain.

## AI-first direction

The assessment engine currently uses deterministic scoring and teacher judgment. Model inference, embeddings, retrieval and agent orchestration are future work.

### Foundations already in the assessment engine

- **Evaluation contracts.** Rubrics define criteria and maxima, and evaluations record the grading mechanism. Manual grading uses this representation today. A future model suggestion could be compared to teacher judgments on the same criteria before it is allowed to affect a grade.
- **Grounding in an actual assessment.** Version IDs, frozen papers, response history and criterion snapshots identify the evidence behind a result. Taxonomy in the teacher’s bank supplies possible concept labels. Bank labels can change or be absent on historical papers, so topic mastery still requires validated concept mapping.
- **Authority and provenance.** Role checks, ownership, review policies, audit entries and grade-correction history give future workflows boundaries to respect. Model, prompt, source attribution and evaluation traces would need their own implementation.

### Planned AI stages

| Stage | Product direction | Evidence needed |
| --- | --- | --- |
| 3.1 · Assessment authoring | Retrieve attributable passages from approved educational materials, draft questions and check difficulty and answerability. Teachers could review drafts within the existing publishing workflow. | Check retrieval relevance, source attribution, question quality and publication authority. |
| 3.2 · Intelligent evaluation | Explore rubric-based feedback on essays or code. A second reviewer model or a confidence signal are candidates for identifying suggestions that need human review. | Compare suggestions to human judgments. Any impact on an official grade requires explicit authorization. |
| 3.3 · Personalized learning | Relate response evidence to concepts, recommend focused practice and offer reassessment on the same learning objective. | Trace each proposed gap to responses and define how a later attempt measures change. |
| 3.4 · Agent workflows | Candidate roles include exam reviewer, teacher assistant, learning coach and analytics assistant. Orchestration is conditional on a use case that benefits from it. | Define permitted tools, data access, memory, oversight and failure handling for each role. |
| 3.5 · AI engineering | Version prompts and model choices, evaluate groundedness and quality, track latency and cost, and exercise approval and failure paths. | Apply these checks from the first model experiment. Availability and automation decisions depend on measured outcomes. |

## Production and infrastructure

**Implemented infrastructure.** Development, testing and production configurations are separate. Production startup validates required database and Redis configuration and rejects weak secrets. MySQL is the relational target. SQLite provides disposable application-test databases. Redis handles token and session revocation. Alembic manages a migration graph with a single current head. A cleanup command handles expired idempotency records, and `/health` reports process liveness.

**Planned operations.** A background worker and broker for educational jobs, containerized delivery, CI/CD, staging, monitoring, backup and restore verification are roadmap work. The liveness endpoint does not verify dependencies. General caching, global search and object storage are open or deferred. The implemented bank search uses SQL within a teacher’s collection. A production deployment has not been verified.

## Technology stack

Technologies used by the assessment backend and its verification environments:

| Layer | Technology |
|-------|------------|
| Language | Python 3.10 |
| Web framework | Flask 3.x |
| ORM | SQLAlchemy 2.x (Flask-SQLAlchemy) |
| Migrations | Alembic (Flask-Migrate) |
| Auth | Flask-JWT-Extended (JWT access + refresh, HS256) |
| Password hashing | Werkzeug |
| Email validation | `email-validator` |
| Database (dev) | MySQL (PyMySQL) |
| Session revocation | Redis with the Python Redis client |
| Database (tests) | In-memory SQLite, temporary shared SQLite for concurrency checks, and scratch MySQL for migration verification |
| Config | `python-dotenv`, environment-based |
| Testing | `pytest` (unittest-style suites, factories, scenarios, concurrency harness) |

Runtime imports and recorded test environments establish these technology choices. Reproducing a full install from the dependency manifest is a pending milestone.

## Key engineering decisions

| Decision | Consequence and trade-off |
| --- | --- |
| 1. Copy-on-write exam families | A revision duplicates questions, options and rubrics into a draft. The extra storage buys a stable assessment version for every attempt and a meaningful comparison between versions. |
| 2. Separate exam policy from attempt telemetry | The exam defines duration, deadline, availability and pause policy. The attempt records actual start, pauses and finalization. A deadline and the time the system recorded a submission answer different questions. |
| 3. Enforce state transitions in the model | Services express actions such as publish or submit. The ORM checks transitions wherever application code assigns status. The submit service also checks the attempt state within the transaction. |
| 4. Evaluate expiry on access | A returning learner cannot extend a limit by disconnecting. Expired attempts finalize on the next applicable interaction, so a timestamped background event at the deadline is unnecessary. |
| 5. Register a strategy for each objective format | Matching and ordering can interpret different answer structures while using one points policy. A new format also needs input validation, delivery and feedback rules. |
| 6. Batch scoring inputs | The coordinator loads options and selections together and passes them into the strategies. Analytics and grade export share that scoring logic. This avoids a separate lookup per question in a strategy. |
| 7. Specify scoring order | Partial credit and any wrong-selection deduction establish the base award. Weight then scales it. Bonus points add to earned credit without raising the regular maximum. |
| 8. Distinguish pending evaluation from zero | An answered essay in the marking queue cannot count as a failed answer in a class average. An unanswered question can receive zero. |
| 9. Snapshot rubric evidence | The evaluation stores its mechanism and the criterion definitions used at marking time. Later changes to a rubric do not erase the basis of the earlier judgment. |
| 10. Enforce append-only audit records at two levels | ORM guards reject application edits and MySQL triggers reject updates and deletes at the database level. Migration tests exercise database behavior that an in-memory model test cannot cover. |
| 11. Persist retry outcomes | A client key scoped to the user and operation allows completed retries to replay. Tracking reservations and expiring stored responses adds maintenance work but gives clients a way to recover after losing a response. |
| 12. Keep the assessment domains in a modular monolith | Services remain independently testable while submission, grading and audit writes can share a transaction. Redis has a distinct responsibility and availability dependency for authenticated requests. |
| 13. Persist each new attempt’s paper | Recording question identities and positions at start costs storage but makes resume, validation and grading agree even when pooling or shuffling is enabled. |
| 14. Keep corrections alongside current grades | Teachers read the current evaluation directly. A separate append-only record identifies who changed the score, why, when and from what value. |
| 15. Separate teacher and student result views | The teacher needs the full paper to diagnose performance. The student’s answer-key detail follows the historical version’s release policy. Both views can use the same scoring rules. |
| 16. Copy bank questions onto exams | A teacher can continue improving the reusable library. Exams preserve the attached content, and bulk import reuses the individual authoring validators for each row. |

## Current status and roadmap

The assessment backend is complete through Stage 2.5 for the accepted scope. Stage 2.6 is **partially implemented**. The historical stages below describe the application. The forward milestones describe the path from that backend to a usable teacher and independent-student web product.

### Phase 1 — Foundation

Completed and historically verified. The first end-to-end workflow covered registration and login, exam and question authoring, publication and version families, student attempts, submission and initial automatic grading.

### Phase 2 — Assessment platform

| Stage | Delivered scope or next work |
| --- | --- |
| Engineering prerequisites · complete | Role checks, model state machines, idempotency records, transaction boundaries, concurrent-request testing and append-only audit events. |
| 2.1 · Assessment engine · complete | Attempt lifecycle and timing, configurable access and delivery rules, partial credit, weights and bonus, rubrics, manual grading, grade corrections and pass/fail results. |
| 2.2 · Publication and version management · complete | Publication windows, archive, duplication and templates, plus version comparison, rollback and activity history. |
| 2.3 · Question bank and formats · complete for accepted scope | Teacher-owned library, taxonomy, search, copy-on-attach and expanded question types. Seven formats support answer submission. File-upload answers remain deferred. |
| 2.4 · Instructor experience · complete | Version-specific result inspection, performance analytics, streamed CSV grade export and bounded bank CSV import with row-level outcomes. |
| 2.5 · Student experience · complete | Published-exam discovery, personal history across exams and feedback gating by version. |
| 2.6 · Platform services · partial | Session-scoped Redis revocation is implemented. Background workers, further security review and rate limiting are planned. General caching, global search and object storage remain open. |
| 2.7 · Operations · planned | Containerized services and delivery automation, dependency health and monitoring, backups and tested recovery. |

### Phase 3 — Educational AI

The five planned stages cover authoring, evaluation, personalized learning, conditional agent orchestration and AI engineering. Their proposed workflows and verification criteria are described under [AI direction](#ai-first-direction).

### Forward milestones

| Milestone | Status and completion evidence |
| --- | --- |
| A · Development foundation | Complete. Product boundaries, the roadmap and the specification and acceptance workflow are established. |
| B · Reproducible baseline | Next. Reproduce setup in a clean environment, then record the full application result and the actual migration chain result on scratch MySQL separately. |
| C · Background processing | Planned. Exercise an independently running Celery worker, then a bounded educational job with observable status, retries and recovery. |
| D · Educational AI | Planned. Evaluate a bounded model interaction, retrieve attributable material, generate grounded questions, evaluate feedback and test concept-gap evidence and reassessment. Additional automation depends on validated quality and explicit authority. |
| E · Web workflows | Planned. Connect a Vue and TypeScript client to the API, then verify an accessible teacher journey and an independent learner journey with appropriate ownership controls. |
| F · Operational readiness | Planned. Deploy identified revisions to staging, exercise monitoring and failure detection, and restore a usable workflow from backup. |
| G · Pilot and release decision | Planned. Observe both workflows with teachers and learners, assess AI quality, usability and learning evidence, and use those results to decide public availability. |
