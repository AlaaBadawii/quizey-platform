# Quizey

Quizey is an assessment backend for teachers and students. A teacher can build an exam from reusable questions, publish it, grade submissions and see which questions students struggled with. Students can find available exams, complete timed attempts and revisit their results when the teacher’s review policy allows.

The teacher-led assessment workflow runs through a Python and Flask API, with SQLAlchemy, MySQL and Redis. Web interfaces and educational AI are planned. The implementation is private. This repository is its public engineering overview.

## From question bank to feedback

| Step | What the backend supports |
| --- | --- |
| Prepare | Teachers can search and filter their question bank, import questions from CSV and reuse them across exams. |
| Publish | A teacher sets availability, time limits and attempt rules. Version history lets the teacher compare papers or bring an earlier version forward as a new draft. |
| Sit the exam | Students discover published exams, receive a stable paper for each attempt, submit answers and track their attempts across exams. |
| Grade | Multiple choice, true/false, multi-select, matching and ordering support automatic scoring. Teachers can assess essays and code manually, use rubrics and record grade corrections. File-upload answers remain deferred. |
| Review | Teachers can inspect individual results, compare score distributions, examine question performance and export grades to CSV. Students receive feedback according to the exam’s review policy. |

## Why assessment history matters

Suppose a teacher corrects a question after one class has taken the exam. The next class needs the correction. The first class still needs a result that can be explained against the paper it received. Quizey keeps the reusable bank question, published exam version and student attempt distinct. Editing bank content leaves existing papers intact, and revising a published exam creates a new draft. Teachers can inspect results for one version or look across related versions.

A mixed-format exam poses a different problem. The objective questions might already have scores while an essay is waiting for a teacher. Quizey keeps the attempt pending until manual assessment is complete. Teachers can see outstanding work without an unfinished grade lowering the class average. If a teacher later corrects a grade, the correction has a reviewable history.

## Architecture and reliability

Quizey uses a modular monolith. Flask handles requests and role checks. Application services coordinate publishing, attempts and evaluation, while SQLAlchemy manages relational records and Alembic tracks schema changes. Keeping these workflows in one application lets a submission and its audit record share a transaction. Separate grading strategies let question formats vary while reporting uses the same scoring rules.

- **Submission retries.** A student who loses the connection after submitting may send the same request again. The submission workflow supports idempotent retries. A concurrency test checks the stored outcome after simultaneous requests with the same key, including a single graded attempt and a single submission audit entry.
- **Timed attempts.** The backend evaluates time limits when an attempt is accessed. This enforces the deadline on the next interaction without requiring a scheduled job to run at the instant time expires.
- **Session control.** Teacher and student roles govern access to assessment workflows. Redis supports session revocation on logout.

## Verification record

The two historical runs below answer different questions. Most application tests build a fresh SQLite database from the models. A separate suite exercises the actual migration chain on a disposable MySQL database.

| Recorded milestone | Passed | Scope |
| --- | ---: | --- |
| Student assessment and review | 1,116 | 1,097 application tests plus 19 migration tests on scratch MySQL. |
| After Redis session revocation | 1,151 | Application regression with the MySQL migration module explicitly excluded. The run also reported 164 subtests, counted separately. |

The earlier MySQL result covers the schema at that milestone. Verification of the subsequent migration on MySQL remains open.

## Learning improvement and the roadmap

**Assess → Understand → Improve → Measure Again → Repeat**

Today, a teacher can use question-level results to decide what to revisit and publish a follow-up assessment. For a learner studying independently, the longer-term goal is to start with their own material, find gaps in understanding and measure progress on a later attempt.

Versioned papers, rubrics and recorded evaluations give future AI suggestions something concrete to refer to. The current engine uses rules and teacher judgment. It has no integrated AI generation, model-based grading or agents.

| Area | Development status |
| --- | --- |
| Assessment backend | Authoring, publication, attempts, grading, teacher reporting and student review are implemented. |
| Platform services | Partially implemented. Redis session revocation is in place. Reproducible setup, renewed regression and migration checks, and background workers are upcoming work. Bank search is available within a teacher’s collection. General caching, platform-wide search and object storage remain open. |
| Educational AI | Planned work includes generating questions grounded in learning materials and evaluating feedback quality with human oversight. Personalized reassessment and any agent orchestration require further validation. |
| Web and operations | Teacher and independent-student web workflows, containerized delivery, CI/CD, monitoring and recovery verification are planned. A pilot would provide evidence for a public release decision. |
