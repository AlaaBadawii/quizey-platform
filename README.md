# Quizey

Quizey is an assessment backend for teachers and students. A teacher can draw questions from a personal bank, publish a timed exam, grade a mix of objective answers and essays, and see which questions need another lesson. A student can find available exams, resume the paper they started and review their results under the teacher’s feedback policy.

**What runs today.** A Python and Flask API handles the assessment lifecycle, backed by SQLAlchemy and MySQL. Redis supports session revocation. Web interfaces and educational AI are planned. This public repository documents the engineering behind the private implementation.

[Assessment workflow](#assessment-workflow) · [Architecture](#architecture) · [Versioning and attempts](#versioning-and-attempts) · [Grading and reporting](#grading-and-reporting) · [Reliability](#reliability) · [Verification](#verification) · [Roadmap](#roadmap)

## Assessment workflow

| Step | What teachers and students can do |
| --- | --- |
| Prepare | Teachers search their question bank by text or taxonomy and attach questions to an exam. Bulk CSV import supports multiple choice, true/false, multi-select and essay questions. Valid rows succeed independently and invalid rows receive individual errors. |
| Publish | Teachers set access rules, availability windows, timing, question pools and attempt limits. They can compare versions, restore an earlier paper into a new draft, or duplicate an exam for a separate class. |
| Participate | Students discover published exams and their availability, start or resume an attempt, answer questions and submit. They can see their attempt history across exams. |
| Evaluate | Five objective formats support automatic scoring. Teachers review essays and code with rubrics, work through a grading queue and record corrections. Code answers are assessed manually. File-upload answers remain deferred. |
| Review | Teachers inspect individual results, question performance and score distributions, and export grades to CSV. Students can see a finalized score even while the exam’s review policy withholds answer-key details. |

## Architecture

Quizey is a modular monolith. Flask blueprints group requests by workflow. Services enforce ownership and assessment rules. SQLAlchemy and Alembic provide relational persistence and schema migrations. Keeping publication, submission and grading in one application lets related writes use a single database transaction.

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

The API exposes different views of the same assessment. For example, a teacher can inspect the answers on an exam they own, while a student’s result is subject to both attempt ownership and the review policy on the version they took.

| Selected API operation | Purpose |
| --- | --- |
| `POST /api/v1/exams/{id}/publish` | Publish a validated exam version. |
| `POST /api/v1/exams/{id}/attempts` | Start an eligible attempt or return an existing active attempt in the version family. |
| `POST /api/v1/attempts/{id}/submit` | Submit the paper for scoring and route answered manual questions to review. |
| `POST /api/v1/grading/answers/{id}/grade` | Record a teacher’s rubric evaluation. |
| `GET /api/v1/attempts/{id}/result` | Show the student’s result with the applicable feedback restrictions. |
| `GET /api/v1/exams/{id}/analytics` | Inspect performance for an owned exam version or its family. |

## Versioning and attempts

Suppose a teacher corrects a question after one class has taken an exam. The next class needs the correction. The first class still needs a result that can be explained against the paper it received. Three relationships in the data model preserve that distinction.

| Relationship | What it preserves |
| --- | --- |
| Bank question → exam question | Attaching a question copies its content into the exam. Later edits to the reusable bank item leave that copy intact. |
| Exam family → exam versions | A revision copies published content into a new draft, including options and rubrics. Rollback also creates a draft. Earlier versions retain their identity and results. Attempt limits apply across the family. |
| Exam version → student attempts → paper entries | A new attempt records its selected question IDs and their positions together. Uniqueness constraints keep a question or position from appearing twice on the paper. Resuming a randomized exam returns the same paper. Older attempts without stored paper entries can still be read from their exam version. |

Publication and participation have separate lifecycles. A teacher can publish a draft directly or submit it for review first. Archiving a published version closes it to new starts while preserving work already underway. An attempt moves from *in progress* to *submitted* to *graded*, with an optional *paused* state. The model enforces legal transitions, including finalization of a paused attempt on expiry.

Timing has two clocks. Pausing can suspend the active-time allowance, but an absolute deadline continues to advance. The backend checks expiry when the attempt is accessed and finalizes it when due. This supports timed assessment without a worker running at the exact deadline.

## Grading and reporting

Each objective format has a strategy that interprets an answer. A shared scoring component turns that result into points. This separation lets matching award partial credit and ordering require an exact sequence while both obey the same weighting and bonus rules.

| Format or rule | How it affects a grade |
| --- | --- |
| Multiple choice, true/false, ordering | An exact answer earns the question’s points. |
| Matching | The earned fraction is the number of correctly matched pairs divided by the total number of pairs. |
| Multi-select | Correct selections earn credit. Each wrong selection deducts the exam’s configured penalty from the count before division by the number of correct options. The resulting fraction stays between zero and one. |
| Manual rubric | The total awarded across criteria is divided by the rubric maximum, then scaled to the question’s point value. Criterion scores retain the labels and maxima used at grading time. |
| Weight and bonus | Weight scales the award. A bonus adds earned points without increasing the regular maximum, so a percentage can exceed 100. |

For example, a teacher awards 6 out of 8 rubric points on a 10-point essay. That produces 7.5 points before weighting. At a weight of 2, the essay contributes 15 points to the student’s result against 20 available. A later correction records the previous and revised grade, reason and grader, and recalculates the attempt in the same transaction.

An answered essay awaiting review keeps the attempt *submitted*. Completing the last pending evaluation allows it to become *graded*. Analytics count unfinished work separately so a teacher waiting to mark essays does not see an artificially low class average.

Teachers can analyze a single version or the whole family. Question-level rows retain their version because changing the text or the available points can change what an answer measures. Analytics and streamed grade exports use shared scoring logic and retrieve scoring inputs in batches. Students have a different view. Answer-key feedback can be released immediately, after the exam closes, or withheld, according to the policy saved with the exam version.

## Reliability

- **Submission retries.** If a connection drops after submission, the client can retry with the same idempotency key. A database uniqueness constraint scopes the key to the user and operation. Completed requests can replay their stored response within the retention window. An overlapping request can receive a conflict while the first is in progress.
- **Transaction boundaries.** Nested service operations join the outer transaction. For submission, the attempt transition, grading changes and submission audit record can commit together or roll back on failure. Grade corrections keep an append-only history alongside the current evaluation.
- **Concurrent requests.** An integration test submits the same attempt from ten concurrent clients using the same key. Several clients can receive a successful response through replay. The test checks the durable outcome as well as the responses — one graded attempt, one completed request record and one submission audit entry.
- **Session revocation.** The API uses access and refresh tokens, role checks and resource ownership checks. Logout revokes the session through Redis, covering tokens from that login. If revocation status cannot be checked, protected requests fail closed.

## Verification

Most application tests build a fresh SQLite database from the models. Route tests exercise authorization and response visibility, service tests cover domain rules, and concurrency tests share a temporary database across clients. A separate MySQL suite runs Alembic migrations against a scratch schema, including database-specific behavior that model-created SQLite tables cannot verify.

| Run | Result | What it covers |
| --- | --- | --- |
| Student workflow milestone | 1,116 passed | 1,097 application tests plus 19 migration tests on scratch MySQL. |
| Post-Redis regression | 1,151 passed, plus 164 subtests | Historical application run with the MySQL migration module explicitly excluded. |
| Focused showcase verification | 77 passed, plus 29 subtests | State transitions, multi-select grading, teacher analytics and concurrent submission with disposable SQLite and Redis. |

The focused run exercised four modules. The most recent recorded MySQL result predates the session-revocation migration. Verification of the current migration chain on MySQL remains open.

## Roadmap

**Assess → Understand → Improve → Measure Again → Repeat**

Today, a teacher can use question-level results to decide what to revisit and publish a follow-up assessment. The longer-term goal is for a learner to use their own material, discover gaps in understanding and measure progress on a later attempt.

| Area | Current position and next work |
| --- | --- |
| Platform services | Partially implemented. Redis session revocation is integrated, and SQL search works within a teacher’s bank. Reproducible setup and renewed regression and migration checks come next. Background workers are planned. General caching, platform-wide search and object storage remain open. |
| Educational AI | Versioned assessments, rubric criteria and evaluation history provide reference material for evaluating future model output. The current engine uses deterministic scoring and teacher judgment. Material-grounded question generation and human-reviewed feedback are planned. Personalized reassessment and agent orchestration require further evaluation. |
| Web and operations | Teacher and independent-student web workflows are planned, along with containerized delivery, CI/CD, monitoring and recovery verification. A controlled pilot would inform a public release decision. |
