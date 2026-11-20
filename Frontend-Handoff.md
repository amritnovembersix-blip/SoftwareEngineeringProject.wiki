*Agentic outputs, configuration and views.* Justin Keck, 2026-11-20 (draft 3).

**Draft 3, for iteration.** This tells the frontend team what data the agentic workflow produces, what can be configured, what the LMS offers besides student essays, and which screens each role (admin, teacher, principal, and possibly student) needs. Open questions are marked **Q:** and collected at the end. File paths such as `contracts/` and `db/migrations/` refer to the agentic lab repo; their team-repo copies live under `AgenticAI/`.

Three rules shape every screen:

- **No student text is stored.** Screens show ids, standard codes, levels, short agent-written reasons (at most 12 or 40 words), counts and dates. To show an essay, the backend fetches it from the LMS at view time.
- **Findings are immutable.** Teachers annotate a finding (agree, disagree or dismiss, with a reason). They never edit or delete it.
  - The "findings are immutable" rule assumes that the sweep runs perfectly. A carve-out is drafted in this report (4.1) for the event that a student submits the wrong assignment.
- **No scores or percentages for students.** Show levels (Meets, Approaching, Developing, Beginning) and counts like "2 of the last 3". User-facing words come from the `display_label` table, never hard-coded.

The frontend never calls the agentic service directly. The team backend (FastAPI, `Backend/`) reads the shared Postgres tables below and calls the agentic API (`contracts/agentic-api.yaml`) for actions such as starting a review.

## What the professor asked for

The MVP feedback lists what the final delivery must show. Each item maps to a screen below; the frontend should treat these as must-haves.

| Professor's ask | Where it appears | Data ready? |
| --- | --- | --- |
| Several assignments per class, each student's trend, where they are consistently weak | 5.2 concept list with sparklines; 5.1 concept over the term | Yes (`concept_status_latest`, `class_concept_week_latest`) |
| A class summary: most common gaps and which students share them | 5.1 class summary (landing page), reteach groups | Yes |
| Statistical analysis presented in an innovative way | 5.1 heatmap and term chart; 8.1 change vs noise; root-cause chains | Yes, charts to design |
| Statistics include the review's own run-to-run variation | 8.2 run-to-run consistency; trends ignore changes smaller than `review_flip_rate` | Setting yes; measured value from sampling (8.2) |
| A confidence level on every finding | 5.2 findings, confidence band | Yes (`finding.confidence`, `verdict.confidence`) |
| The measured accuracy | 8.2 accuracy in real use: teacher agreement, spot checks, missed growth areas | Agreement: yes (`teacher_response`). Spot checks and missed reports: new. Lab answer-key accuracy stays internal |
| Link each finding to its place in the essay | 5.2 submission view, evidence paragraphs highlighted | Yes (`verdict.segments`, `observation.chunk_index`) |
| Teacher dismisses a finding with a reason | 5.2 findings: agree / disagree / dismiss + reason | Yes (`teacher_response`) |
| One clear reason to switch, backed by a measurement | 8.1 time to group; 8.2 teacher agreement rate | Needs a timed study or ten teacher-marked essays |
| Show strengths for every student; wording "growth area" and "support level" | 5.2 strengths; labels from `display_label` | Yes |

## 1. What the agentic workflow outputs

The workflow writes two kinds of results to Postgres: **per-submission review results** (one review of one student's work) and **trend analysis snapshots** (class and student patterns over time, computed from saved reviews). Both are tagged with a `review_run` row, which is what an admin "sweep" is.

### 1.1 Runs (sweeps): `review_run`

| Field | Meaning | Screen use |
| --- | --- | --- |
| `id` | Run id | Link to a run's detail |
| `run_type` | `submission_review` or `trend_analysis` | Filter in admin run list |
| `trigger_type` | `on_grade`, `on_due_date`, `scheduled`, `manual`, `after_review` | Why the run happened |
| `status` | `queued`, `running`, `succeeded`, `failed` | Status badge, progress |
| `scope` | JSON, e.g. classroom id, `as_of` date | What the run covered |
| `submission_count`, `completed_count`, `skipped_count` | Progress counters | Progress bar (completed / total) |
| `skips` | List of skipped submissions with a reason | Admin detail table |
| `error` | Short operator message (500 chars max) | Admin detail, failed runs |
| `created_at`, `started_at`, `finished_at` | Timing | Duration, last run time |

### 1.2 Per-submission review

**`submission`** (one row per reviewed attempt): `lms_submission_id`, `attempt`, `assignment_id`, `student_id`, `submitted_at`, `cached_due_date`, `late`, `review_status` (`in_progress` / `succeeded` / `failed`), `reviewed_at`, `superseded_at` (a newer attempt replaced it), plus audit fields `pipeline`, `models`, `prompt_versions`, `usage` (tokens per reviewer), `settings_hash`, `tuning_hash`.

**`verdict`** (one row per standard judged, about 350 per submission; this is where strengths live):

| Field | Values | Screen use |
| --- | --- | --- |
| `standard_id` | Link to `standard` (code, grade, strand, description) | Row label |
| `verdict` | `meets`, `growth_area`, `not_evident` | Main color/label |
| `support_level` | `approaching`, `developing`, `beginning` (growth areas only) | How much help is needed |
| `working_grade` | Grade the work shows for this standard | "Working at grade 5" |
| `notable_strength`, `strength_note` | Flag + agent note (max 40 words) | Strengths list for every student |
| `segments` | Paragraph/segment indexes used as evidence | Jump to the place in the essay |
| `confidence` | 0 to 1 | Confidence band: High / Medium / Low (cutoffs are an admin setting, see 2.2) |
| `reviewer` | Reviewer id, e.g. `6+-writing` | Admin/debug only |

**`finding`** (growth areas, immutable): `summary` (max 40 words), `support_level`, `confidence`, `condition` (e.g. "with a prompt"), `pattern` (`consistent` / `occasional`), `skill_state` (`missing` / `misapplied`), linked standards (`finding_standard`) and evidence observations (`finding_observation`).

**`finding_link`** (root cause): ties a grade-level finding to the lower-grade finding it grows from, with a `rationale` (max 40 words). This is the core of the pitch: "this grade 9 gap comes from a grade 6 skill".

**`observation`** (evidence): `chunk_index`, `level` (`sentence`, `paragraph`, `item`, `answer`), `standard_id`, `reason` (max 12 words).

**`teacher_response`** (written by the backend): `finding_id`, `teacher_id`, `stance` (`agree` / `disagree` / `dismiss`), `reason`, `responded_at`.

### 1.3 Trend analysis (class summary, trends, statistics)

Read these through the `*_latest` views, which pick the newest successful analysis.

| Table / view | One row per | Key fields | Screen use |
| --- | --- | --- | --- |
| `concept_status_latest` | Student × concept (e.g. `7.W.1.A`) | `status` (`needs_attention`, `emerging`, `secure`, `too_little_evidence`), `current_level` 0–3, `basis` ("2/3"), `points` (levels oldest first), `trend` (`improving`, `steady`, `declining`, `unclear`), `as_of` | Student grid, alerts (FR6), sparklines |
| `class_concept_week_latest` | Class × concept × week | Count of students at each level 0–3 and `n_too_little` | Stacked bar / heatmap over the term |
| `reteach_group_latest` | Group member | `root_concept`, `grade_concept`, `student_id` | "Who to reteach together" cards |
| `peer_pair_latest` | Suggested pair | `concept_code`, `tutor_id`, `tutee_id`, `status` (`suggested`, `approved`, `rejected`), `decided_by`, `decided_at` | Pairing approval (FR7) |
| `trend_insight` | Student or class insight | `summary`, `window_start`, `window_end`, linked standards | Plain-language headline |

Levels: 0 Meets, 1 Approaching, 2 Developing, 3 Beginning. A student **needs attention** on a concept at level 2 or worse on 2 of the last 3 points (team issue #14).

## 2. What can be configured

Configuration lives in three tiers. Only the first two belong in the UI; the third is for developers tuning the reviewer.

| Tier | Where it lives | Who changes it | In the UI? |
| --- | --- | --- | --- |
| Review policy (when reviews run) | `review_policy` table, via `GET/PUT /review-policy` | Admin | Yes |
| Review settings (how results are judged) | TOML defaults + `review_setting_override` (history kept), via `GET /settings`, `PUT /settings/{key}`, `GET /settings/{key}/history` | Admin (the school decides; not per teacher) | Yes |
| Deployment and tuning (model, keys, reviewer profiles, prompts) | `.env`, `agentic/config/*.toml`, `agentic/prompts/` | Developer | Read-only display at most |

### 2.1 Review policy (`/review-policy`)

| Field | Type | Meaning |
| --- | --- | --- |
| `submission_review.on_grade` | bool | Review when the LMS reports a submission graded |
| `submission_review.on_due_date` | bool | Review when each student's due date passes |
| `submission_review.schedules` | list of cron strings | Scheduled sweeps, e.g. `0 2 * * *` (2 AM daily) |
| `trend_analysis.after_review` | bool | Re-run class analysis after new reviews land |
| `trend_analysis.min_new_findings` | int ≥ 1 | How many new findings trigger that re-run |
| `trend_analysis.schedules` | list of cron strings | Scheduled analyses |
| `timezone` | IANA name | e.g. `America/Chicago` |

Bad cron or timezone returns 422 (`invalid_cron`, `invalid_timezone`) and changes nothing. The UI should offer a schedule picker (daily at, weekly on) that writes cron, not a raw text box.

### 2.2 Review settings (`/settings`)

Each setting returns its type, default, current value, bounds or choices, and a plain description, so the frontend can **render the form from the API** rather than hard-coding fields.

| Key | Type (default, range) | What it controls |
| --- | --- | --- |
| `attention_hits` / `attention_window` | int (2 of 3) | When a concept "needs attention" (FR6 alert) |
| `secure_hits` / `secure_window` | int (3 of 4) | When a concept counts as "secure" (peer tutor eligible) |
| `trend_window` | int (3, 2–10) | Reviews compared to call improving / steady / declining |
| `review_flip_rate` | float (0.10, 0.01–0.35) | Expected run-to-run noise; changes smaller than this are not called trends |
| `group_min_size` | int (2, 2–30) | Smallest reteach group |
| `max_tutees` | int (2, 1–5) | Most students one peer tutor helps |
| `mc_finding_min_picks` | int (2, 1–10) | Wrong multiple-choice picks on one standard before it counts |
| `root_cause_enabled` | bool (true) | Trace growth areas to lower-grade roots |
| `notable_strengths_enabled` | bool (true) | Show strengths per student |
| `extension_check_enabled` | bool (false, not built) | Above-grade check; show disabled with "coming later" |

**Proposed new settings** (not in `review-settings.toml` yet): `confidence_high` (default 0.80) and `confidence_low` (default 0.50). Confidence at or above `confidence_high` shows High, below `confidence_low` shows Low, Medium between. Defaults are placeholders until we check, from teacher responses, whether High findings really are agreed with more often (8.2).

Every change appends a history row (`key`, `value`, `changed_by`, `changed_at`), so the admin screen can show "who changed what, when" and revert by writing the old value. Reviews snapshot settings at start, so a change affects the next run, not past results.

### 2.3 Deployment and tuning (developer only)

Worth showing read-only on an admin "About this system" panel: LLM provider and model (`LLM_PROVIDER`, `LLM_MODEL`), embedding model, review pipeline (`REVIEW_PIPELINE`, default v2), reviewer profile (`BANDS_PROFILE`: full, lean, supervised), reading strands reviewed (`REVIEW_STRANDS`), and rate limits. Never show keys. Per-run token use (`submission.usage`) plus `config/pricing.toml` gives an estimated cost per class, which matters because quota is a real limit (about one class of 20 essays a day on a free tier).

## 3. LMS fields the frontend can use (not student work)

The mock LMS is Canvas-shaped (`contracts/mock-lms-api.yaml`). Everything below is safe to show and to cache. Essay `body` and item `answers` are student work: fetch them only to display one submission on demand, never store them.

| Object | Field | Notes / screen use |
| --- | --- | --- |
| Course | `id`, `name` ("English 9, Period 1"), `course_code` | Class picker, headers |
| Course | `subject` (`ela`, `math`), `grade_level` (0–12) | Sets which standards are in scope |
| Course (synthetic data) | `teacher_id`, `period`, `start_date`, `curriculum`, `twin` + `arm` (control / intervention) | Term timeline; twin comparison is a demo-only study |
| Module (synthetic curriculum) | `id`, `title` ("Choices and Consequences"), `strand` (RL, RI), `weeks` [first, last] | Group assignments by unit; shade the term timeline |
| Assignment | `id`, `name`/`title`, `description` (HTML, teacher's instructions), `prompt` | Assignment detail; not used to judge work |
| Assignment | `due_at`, `module`, `week` | Timeline placement |
| Assignment | `submission_type` (`essay`, `paragraph`, `short_answer`, `multiple_choice`) | Icon, filters |
| Assignment | `targets` (standard codes the assignment aims at) | "This assignment targets…" chips |
| Assignment | `items` (id, standard, stem, choices) | Quiz structure; item stems are teacher content, fine to show |
| Assignment | `rubric` (criterion, description, points) | Show as reference only |
| Submission | `user_id`, `attempt`, `submitted_at`, `workflow_state` (`unsubmitted`, `submitted`, `graded`, `pending_review`) | Status column |
| Submission | `cached_due_date`, `late`, `missing`, `excused` | Late/missing badges; excused work is skipped by the review |
| Submission | `score`, `grade` | The grade the teacher gave this submission in the LMS ("87", "B+"). Shown read-only as its own "LMS grade" column in the assignment list and on the submission view, beside SASS levels but never combined with them. SASS itself never scores |
| Roster | `student_hash` / `lms_user_id` | Students are anonymous ids in the synthetic data; screens show those ids for now |
| Intervention (synthetic) | `week`, `kind` (`class_lesson`, …), `students`, `standards`, `description` | Marks reteaching on trend charts ("lesson given here") |

**Decided:** all of these lab-draft fields (modules, `week`, `targets`, `items`, interventions) go into the shared contract for now; the team prunes later.

## 4. Admin views

The admin is a superuser: they set the school's configuration, manage sweeps, and can see everything a teacher or principal sees. Seeing results is needed for support: when a teacher reports a finding that looks wrong, the admin opens that submission and sees exactly what the review produced and why. Every admin view of student data should be logged.

The admin also owns every setting in section 2, including the "needs attention" and "secure" rules. Teachers cannot change them; the school decides.

| Tab | What it shows | Actions | Data source |
| --- | --- | --- | --- |
| **Review schedule** | On-grade and on-due-date toggles, sweep schedules, trend-analysis schedule, timezone | Edit and save; show next scheduled time | `GET/PUT /review-policy` |
| **Review settings** | Form built from `/settings`: each key with its description, default, current value and bounds | Change a value; reset to default; view history | `/settings`, `/settings/{key}`, `/settings/{key}/history` |
| **Runs (sweeps)** | Table of runs: type, trigger, scope, status, progress (completed / total), skipped, started, duration, error | Filter by class, status, type; open a run | `review_run` |
| **Run detail** | Counts, skipped submissions with reasons, failed submissions, models and prompt versions used, token use and estimated cost | **Retry failed** (see 4.1) | `review_run`, `submission`, `POST /sweeps` |
| **Inspect a review** | One submission: every verdict and finding with confidence, evidence segments, reviewer id, model, prompt version, settings used, and the essay fetched live from the LMS | **Place or release a resubmission hold** (see 4.1) | `submission`, `verdict`, `finding`, `observation` |
| **Start a sweep** | Pick all classes, one class, or one assignment | Start; watch progress | `POST /sweeps`, `GET /runs/{id}` |
| **Start an analysis** | Pick a class (or student) and an optional as-of date | Start; watch progress | `POST /trend-analyses` |
| **Users and roles** | Teachers, principals, admins; class assignments | Create, deactivate, assign classes | Backend (not agentic) |
| **System** | Health, LMS connection, model and pipeline in use (read-only), usage this week vs quota | None | `/health`, `.env` values minus keys |
| **Audit log** | Every policy and settings change, every resubmission hold, every admin view of student data: who, when, what | Export | `review_setting_override` + a new backend log |

### 4.1 When a review goes wrong

Each submission attempt is reviewed at most once, and results are never edited. Recovery therefore means "review again" or "set this review aside", never "fix the result".

**Case 1: the LMS had bad data, the sweep failed, the LMS fixed it.** This already works. A failed review leaves no partial results, and the submission is marked `failed`. Any later sweep retries failed submissions. If a whole course couldn't be read, the sweep skips it and lists it in `unreadable_courses`. So the admin opens the failed run and presses **Retry failed**, which starts a sweep with the same scope (`POST /sweeps`). Already-reviewed work is skipped, so retrying is always safe. The run list should show the retry linked to the original run.

**Case 2: a student submits again after the review.** We don't own the LMS, so assume a student can resubmit at any time, for any reason: the wrong paper (a history essay), a revised draft a week or two later, or a new attempt the teacher reopened. The LMS records each one as a new attempt of the same submission.

**Rule: the newest reviewed attempt is the one that counts.**

1. The next sweep (or grading event) reviews the new attempt like any other.
2. When it succeeds, the older attempt is marked superseded (`superseded_at`). Its results stay in the database for history but leave trends, groups, pairs and alerts. Teacher screens show the current attempt with a "2 attempts" link to the older one.
3. Step 2 is now built in the agentic results writer (2026-11-20), in the same transaction that saves the review; an older attempt saved late is superseded at once. The team backend's findings query must add `superseded_at IS NULL` (or show older attempts behind the "attempts" link), or its Findings page will list both.

**Teacher action: Request resubmission.** On a submission the teacher presses **Request resubmission** and picks a reason (wrong work, incomplete, other). That:

- Holds the current review: its results leave trends and alerts right away and show "awaiting resubmission" instead of findings.
- Tells the student (and reminds the teacher to reopen the assignment in the LMS if it is locked; SASS cannot do that itself).
- Clears when the new attempt is reviewed, which then supersedes the held one by the rule above.

If no new attempt ever arrives, the teacher can release the hold, or leave it held so the work never counts. **Not built:** the hold needs a backend table (submission, reason, teacher, date, cleared) that the trend analysis reads.

A voluntary late resubmission needs no action: it is reviewed and supersedes the old one automatically. **Q:** in trends, does it sit at the assignment's original week or at the week it was resubmitted? Original week keeps the assignment timeline clean; resubmitted week shows real growth over time.

Teachers can still dismiss single findings. Dismissing says "the review was wrong"; a resubmission request says "this was the wrong work".

A real delete stays a developer command (`reset-reviews`) for demos only. It is not in the admin UI.

## 5. Teacher views

The teacher's main question is "what do I reteach, and to whom?" Lead with the class summary, not a student list. The professor's feedback asked for exactly this: common gaps and who shares them, trends across assignments, confidence on every finding, and dismiss with a reason. Teachers see only their own classes.

### 5.1 Class

| Panel | What it shows | Source |
| --- | --- | --- |
| **Class summary** (landing page) | Top 3–5 concepts by students needing attention, each with a count ("6 of 17") and the students; one plain-language headline per concept, citing the standard code | `concept_status_latest`, `trend_insight` |
| **Reteach groups** | Cards: "5 students share a grade 6 root (6.W.1.A) behind a grade 9 growth area (9-10.W.1.A)" with members | `reteach_group_latest` |
| **Class heatmap** | Students (rows) × concepts (columns), cell = current level 0–3, grey for too little evidence; sort by most gaps | `concept_status_latest` |
| **Concept over the term** | Per concept, stacked bars by week: how many students at each level; module bands and intervention markers on the timeline | `class_concept_week_latest`, curriculum, interventions |
| **Class strengths** | Concepts most students meet; notable strengths | `verdict` (meets, `notable_strength`) |
| **Assignments** | Grouped under a module or a concept (teacher toggles), with the assignment details listed underneath; see the layout below this table | LMS (modules, assignments) + `concept_status_latest` + `submission` |
| **Peer pairing** | Suggested peer tutor and study buddy pairs; see 5.3 | `peer_pair_latest` |
| **Alerts** | New "needs attention" students since last visit (FR6), with a schedule-meeting button | `concept_status_latest` |

**Assignments, grouped by module or by concept.** The teacher picks how to group; each group header carries a class-level summary, and its assignments are listed underneath.

- **By module** (the unit as taught, e.g. "Choices and Consequences", weeks 1–5, RL)
  - Header: weeks, strand, standards targeted across the module, and how many students need attention on them now vs at the module's start.
  - Under it, one row per assignment: title, type (essay, paragraph, short answer, multiple choice), week and due date, targets, reviewed / submitted / late / missing counts, LMS grade summary, and the top growth area it surfaced.
- **By concept** (e.g. 9-10.W.1.A, writing claims)
  - Header: plain name and code, students needing attention, trend, reteach group if any, and the lower-grade root.
  - Under it, every assignment that gave evidence on that concept, oldest first, with the class's level counts on each, so the teacher sees how the concept moved from one assignment to the next.

Opening an assignment shows its description and prompt (teacher content), its items for a quiz, and per-student results for that assignment.

### 5.2 Student

| Panel | What it shows | Actions |
| --- | --- | --- |
| **Profile header** | Status counts: needs attention, emerging, secure; strengths count; last reviewed | — |
| **Concept list** | Each concept: status, current level, basis ("2 of 3"), trend arrow, sparkline of `points` | Open concept detail |
| **Findings** | Each growth area: standard, support level, summary, confidence band, pattern (consistent / occasional), skill state (missing / misapplied), condition, root-cause link | Agree / disagree / dismiss with a reason; jump to the paragraph; "SASS missed this" (8.2) |
| **Root cause chain** | Grade 9 gap → grade 7 → grade 6 root, with rationale | — |
| **Strengths** | Notable strengths with notes; shown for every student | — |
| **Submission view** | Essay fetched live from the LMS with evidence paragraphs highlighted; LMS grade | Request resubmission (see 4.1). The essay is not stored |
| **Teacher notes** | Free-text notes on the student and on each finding | Add, edit own notes |
| **Meetings** | Scheduled meetings and status (FR6) | Schedule |

**Decided:** `teacher_response.reason` holds notes on a finding. General notes on a student or a class live in a new backend table (`teacher_note`: teacher, student or class, text, created, edited). Notes are the teacher's own words about the student, so they follow the same access rules as student data.

### 5.3 Peer tutors and study buddies

One **Pairings** tab, two kinds of pair. The teacher must approve every pair (FR7); students see a pair only after approval.

| Kind | Who is paired | Status |
| --- | --- | --- |
| **Peer tutor** | A student who is **secure** on a concept with one or two (`max_tutees`) who **need attention** on it | Built: `peer_pair_latest` (`suggested`, `approved`, `rejected`) |
| **Study buddy** | Two or three students with the **same growth area at a similar level**, or the same lower-grade root, who work on it together | Planned (decided 2026-11-20). Built in the trend analysis beside peer tutors: split each reteach group, or students sharing a growth area at the same support level, into groups of 2–3; stored like peer pairs so the teacher's decision sticks |

Each pair card shows the concept (standard code and plain name), each student's level and trend, and why they were matched. Actions: approve, reject (with an optional reason), swap a student. A decision sticks across later analyses: a rejected pair is not suggested again.

### 5.4 Teacher metrics

See section 8 for the full list. On the teacher's screens, the most useful are: students needing attention per concept, trend direction per concept, reteach group sizes, the review's agreement with this teacher (share of findings they agreed with), and "did reteaching work" (levels before vs after an intervention).

## 6. School administration (principal) views

The principal sees everything a teacher sees, read-only, across every class, plus school-level rollups. They cannot respond to findings, approve pairs or change settings.

| Panel | What it shows | Source |
| --- | --- | --- |
| **School overview** | Classes, students reviewed, assignments reviewed this term, share of students with at least one concept needing attention | Rollup of `concept_status_latest`, `submission` |
| **Gaps across the school** | Concepts ranked by students needing attention, school-wide and by grade | `concept_status_latest` grouped by classroom grade |
| **Root causes across classes** | Lower-grade roots that show up in many classes ("grade 6 sentence boundaries behind gaps in 5 of 8 classes"): a curriculum signal for earlier grades | `reteach_group_latest` |
| **Class comparison** | Same course, different periods or teachers: distribution of levels per concept | `class_concept_week_latest` |
| **Intervention results** | Before vs after a reteach, intervention class vs its twin control | Analytics study output |
| **Teacher adoption** | Per teacher: findings responded to, agree / disagree / dismiss rates, alerts acted on, pairs approved | `teacher_response`, `peer_pair_suggestion` |
| **Drill-down** | Open any class or student and see the teacher's screens, read-only | Same as section 5 |

Decided for now: SASS serves **one school**. The principal sees student ids (anonymous in the synthetic data) at every level, not only after drilling in, and sees the teacher-adoption numbers.

## 7. Student portal (FR8–FR10, may be dropped)

The requirements still list a student portal, so it is sketched here. The team may drop these FRs. A student sees **only their own data**; any request for another student's record returns 403 (NFR6).

| Panel | What it shows | Source |
| --- | --- | --- |
| **My strengths** (landing page) | Notable strengths first, with the agent's note | `verdict` (`notable_strength`) |
| **What I'm working on** | Growth areas in plain words, with support level and trend; no confidence numbers, no root-cause jargon | `concept_status_latest`, `finding` |
| **My progress** | Each concept over the term as a simple line or step chart | `concept_status_latest.points` |
| **My assignments** | Each assignment with its review date and a link to its findings | LMS + `submission` |
| **Meetings** | Meetings the teacher proposed; accept or book (up to the prior day) (FR6) | Backend |
| **Study partners** | Approved peer tutor or study buddy pairs only | `peer_pair_suggestion` (approved) |
| **Usage guide** | Shown after login (FR10) | Static |

**Decided:** a student sees a submission's findings only after the teacher marks that submission reviewed, so a wrong finding can be dismissed first. The teacher can mark a whole assignment reviewed at once. Strengths follow the same rule, so a student never sees a half-checked result.

## 8. Metric ideas

All of these can be computed from the saved tables without student text. They follow the review rules: counts and levels, never a percent-correct score for a student. Percentages are fine for system-level numbers (agreement, consistency).

### 8.1 Learning metrics (teacher and principal)

| Metric | How it's computed | Who | Why it matters |
| --- | --- | --- | --- |
| Students needing attention per concept | Count `status = needs_attention` | T, P | What to reteach first |
| Gap prevalence over time | Weekly level counts per concept | T, P | Is the class getting better on this concept? |
| Trend mix | Improving / steady / declining / unclear per concept | T, P | Momentum, not just the current state |
| Root-cause concentration | Students per lower-grade root; roots per class | T, P | One lesson can fix several grade-level gaps |
| Reteach effect | Level change before vs after an intervention, intervention class vs twin control | T, P | "Did reteaching work?" (the pitch) |
| Change vs noise | A change counts only if bigger than `review_flip_rate` | T, P | Stops chasing changes that are just review variation |
| Working grade | Median `working_grade` per concept vs course grade | T, P | "This class writes claims at a grade 7 level" |
| Strength coverage | Notable strengths per student; concepts most students meet | T, P | Every student has something positive to show |
| Evidence coverage | Share of concepts with too little evidence | T, P | Where assignments don't test a standard yet |
| Time to group | Minutes to form reteach groups with vs without SASS | T | The professor's "one measurable reason to switch" |

### 8.2 Trust metrics (teacher, principal, admin)

A real school has no answer key, so the product measures accuracy against the people who know the students: the teachers. The lab's answer-key accuracy stays an internal tool (and a possible separate showcase), not part of this app.

| Metric | How it's computed (no answer key) | Who | What it stands in for |
| --- | --- | --- | --- |
| Confidence band per finding | `finding.confidence` cut into High / Medium / Low (2.2) | T | The professor's "confidence on every finding" |
| Teacher agreement rate | Agree ÷ (agree + disagree + dismiss), per teacher, standard and term | T, P, A | Precision: how often a flagged growth area is real |
| Spot check | Each term, ask each teacher to judge about 10 random findings and 10 random "meets" verdicts (a few minutes, shown without confidence) | T, P, A | Unbiased agreement; responses to findings the teacher chose to open lean negative. Also the professor's "agreement with a teacher on ten essays" |
| Missed growth areas | Teacher marks "SASS missed this" on a student and standard; count per standard | T, A | Recall: what the review fails to flag |
| Run-to-run consistency | Silently re-review a small random sample (e.g. 5% of submissions) and count verdicts that change | P, A | The review's own variation; sets `review_flip_rate` from real data. Costs tokens |
| Confidence calibration | Agreement rate within each band; High should be agreed with clearly more than Low | A | Whether the bands mean anything; tunes the cutoffs |
| Dismiss reasons | Top dismiss reasons by standard | T, A | Which standards the reviewer gets wrong, and why |
| Change after an update | Agreement and consistency before vs after a model, prompt or settings change (`settings_hash`, `tuning_hash`) | A | Catches a release that made reviews worse |

Spot checks and "missed" reports need small new UI pieces and a backend table; agreement, consistency and calibration come from data that already exists or is already planned.

### 8.3 Operations metrics (admin)

| Metric | How it's computed | Why it matters |
| --- | --- | --- |
| Review coverage | Reviewed / eligible submissions per class | Are reviews keeping up? |
| Failures and skips | Failed and skipped counts, with reasons | What to rerun |
| Run duration | `finished_at − started_at` per run and per submission | Capacity planning |
| Tokens and cost | `submission.usage` × `pricing.toml`, per class and per week | Quota is a hard limit |
| Time to result | Submission time → review finished | How early teachers get alerts |

## 9. Open questions

**Decided (2026-11-19):** admins are superusers who see everything; the "needs attention" and other rules are admin settings the school decides, not per-teacher; the principal sees student ids and teacher-adoption numbers; one school; students stay anonymous ids for now; a student section is included though FR8–FR10 may be dropped.

**Decided (2026-11-20):** who builds what is left to the team; the newest reviewed attempt counts and teachers can request a resubmission (4.1); study buddies will be built; the LMS grade is shown beside SASS levels but never combined; general teacher notes go in a backend table; all lab-draft LMS fields go into the contract for now; confidence shows as High / Medium / Low bands; accuracy in the product comes from teachers, not the lab's answer key (8.2); students see findings only after the teacher reviews them.

Still open:

- [ ] Team backend: filter superseded attempts out of the Findings page query (the agentic side now sets `superseded_at`, 4.1).
- [ ] A resubmitted paper in trends: the assignment's original week, or the week it was resubmitted?
- [ ] Confidence cutoffs: are 0.80 / 0.50 right? Check against teacher agreement once there is data.
- [ ] Spot checks: how many items per teacher per term, and when to ask?
- [ ] Run-to-run consistency sampling: what share of submissions, given token cost?
- [ ] New backend tables to agree with the team: resubmission hold, `teacher_note`, spot-check answers, "missed" reports, study buddy groups.
