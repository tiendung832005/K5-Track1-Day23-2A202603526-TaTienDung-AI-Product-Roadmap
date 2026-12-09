# AI Track 1 Roadmap Lab Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Complete the individual Lab 23 submission for an AI study assistant for Track 1 learners, including the group-work sections completed solo.

**Architecture:** Keep the existing Markdown templates and scripts as the source of truth. Fill each deliverable in dependency order, use explicitly labeled estimates where source data is absent, calculate generated score/cost columns with the provided script, and keep the roadmap, review schedule, leadership summary, and one-page slide consistent.

**Tech Stack:** Markdown; existing Python 3.9+ standard-library scripts; one-page PDF/PNG slide output.

**Spec:** `docs/superpowers/specs/2026-12-09-ai-track1-roadmap-design.md`

## Global Constraints

- Product: AI study assistant for Track 1 learners, answering only from course materials permitted for use.
- All six prior inputs are absent from this repository; do not present estimates as measured or sourced facts.
- The learner works alone; README must say `Nhóm: làm một mình`, list only the learner as member, and say `làm một mình` for the shared-group repository.
- Preserve template headings, labels, and table column counts required by the scripts.
- Keep each Markdown table row on one line and do not put a literal `|` inside a cell.
- Day 0 is project kickoff; all day 15/20/30/60/90/120 milestones are relative to it, not invented calendar commitments. Start the M1 learner pilot only after the day-60 gate, then assess it on day 90.
- Do not add learner/customer personal data beyond the submitter's provided identity.
- Do not create/push a GitHub repository or submit on the LMS.

## Review Focus

- **Estimated values mistaken for evidence:** check NV0/NV3 sources say estimate and no real-data bonus is claimed.
- **Invalid sample size for zero-error claims:** check NV3 distinguishes 0/1,000 (about 0.3% upper bound) from 0/3,000 (about 0.1%).
- **Template/script parsing failures:** retain 12 columns in the priority table and 4 in the cost table; run the scripts after the applicable edits.
- **Cross-file contradictions:** check all gate values, cost assumptions, dates, and stop conditions match in NV3, NV4, NV5, and the slide.
- **Misrepresenting solo work or permissions:** check the README and content state solo work, approved materials only, and no fabricated team/source.

---

### Task 1: Identify the submitter and starting evidence

**Files:**
- Modify: `README.md`
- Modify: `ngay-23/0-dau-vao.md`

**Interfaces:**
- Consumes: the learner's provided identity and chosen product.
- Produces: the exact product description and evidence gaps that NV1–NV4 will use.

- [ ] **Step 1: Fill README section 1**
  - Name: Tạ Tiến Dũng; learner ID: 2A202603526; class: Track 1.
  - Group and member fields identify solo work; shared repo field says `làm một mình`.
  - Describe the Track 1 study assistant as grounded only in permitted course materials.
- [ ] **Step 2: Complete all six NV0 inputs**
  - Mark each prior artifact `Chưa`; do not invent links/files.
  - State the corresponding concrete work for missing CS9, requirements, evidence, benchmark, compliance, and metrics tracker.
- [ ] **Step 3: Define metrics**
  - North Star: weekly count/rate of learner questions answered correctly with a cited permitted course source.
  - Three controllable inputs: answerable-question source coverage, response latency, and correct abstention/handoff for unsupported questions.
- [ ] **Step 4: Run the focused NV0/README check**

Run: `py scripts/kiem_nop_bai.py`
Expected: README and NV0 pass; later incomplete sections may still report errors.

### Task 2: Write hypotheses and rank the work

**Files:**
- Modify: `ngay-23/1-danh-sach-viec.md`

**Interfaces:**
- Consumes: NV0 input gaps and metrics.
- Produces: eight numbered hypotheses plus scoring choices for NV3 and NV4 to reference.

- [ ] **Step 1: Fill eight hypothesis rows**
  1. Inventory source materials and usage permissions: 100% of indexed files have owner/permission recorded by day 15.
  2. Create the benchmark: 200 answerable course questions; two reviewers agree on expected answers at least 90% by day 30.
  3. Map risks and data flow: classify 100% of pilot data flows and exclude personal data from the pilot by day 20.
  4. Ground answers in course sources: at least 90% correct-and-cited on 200 answerable benchmark questions by day 60.
  5. Abstain or hand off unsupported questions: at least 95% correct abstention on 100 unanswerable benchmark questions by day 60.
  6. Add privacy-safe traceability: 100% of pilot answers record source/model/version without raw personal data by day 60.
  7. Run a small learner pilot: at least 85% correct-and-cited answers over 300 questions from at least 30 learners by day 90.
  8. Defer personalized study plans: only consider after consent and retention rules are approved; measure 100% consent coverage for any histories considered by day 90.
  Each row must include audience, outcome, “Ta tin rằng … sẽ …”, numeric threshold, and relative verification day.
- [ ] **Step 2: Fill the seven priority factors and choices**
  - Use conservative confidence 0.5 because there is no measured evidence.
  - Use low readiness scores for missing data/evaluation and risk scores justified per task.
  - Keep all factor values in their allowed ranges; choose `Chờ` for personalization and include a day-90 revisit.
  - For the planned inputs, use these values in row order (reach, impact, confidence, effort, data readiness, evaluation readiness, swallowed risk):
    - #1: 4, 4, 0.5, 2, 0.2, 0.2, 0.1
    - #2: 4, 5, 0.5, 1, 0.2, 0.2, 0.2
    - #3: 4, 4, 0.5, 2, 0.1, 0.1, 0.1
    - #4: 5, 5, 0.5, 4, 0.2, 0.2, 0.8
    - #5: 5, 5, 0.5, 2, 0.2, 0.2, 0.5
    - #6: 4, 4, 0.5, 2, 0.2, 0.2, 0.2
    - #7: 3, 4, 0.5, 3, 0.2, 0.2, 0.4
    - #8: 4, 4, 0.5, 2, 0.1, 0.1, 0.8
- [ ] **Step 3: Generate, do not hand-type score and rank**

Run: `py scripts/tinh_diem.py --ghi`
Expected: scores/ranks are generated from the seven factors; #2 ranks first at 5.40, followed by #5 at 2.81.

- [ ] **Step 4: Explain the top rank**
  - Explain that #2 is a prerequisite for safely judging answer quality and ranks first because effort is low while impact is high; cite its 0.5 confidence and low readiness as unresolved uncertainty, not certainty.

### Task 3: Define automation gates and estimated unit economics

**Files:**
- Modify: `ngay-23/2-muc-tu-dong.md`

**Interfaces:**
- Consumes: benchmark, abstention, and pilot hypotheses from Task 2.
- Produces: automation progression, measurable gates, cost table, and financial assumptions for Task 4.

- [ ] **Step 1: Describe four distinct human roles**
  - M0: AI suggests, a human reviews every answer before use (100%).
  - M1: AI drafts answers from approved materials, a course reviewer approves every answer (100%).
  - M2: AI answers only gated common course questions, hands uncertain questions to a person, and samples 20% of other answers.
  - M3: AI operates only in the approved narrow scope, logs answers, samples 5%, and escalates exceptions.
  - For each level, state requirements covering data, infrastructure, compliance, and people; identify reviewer by role.
- [ ] **Step 2: Add numeric gates with sample sizes and sign-off**
  - M1: at least 90% correct-and-cited over 200 answerable benchmark questions and zero critical unsupported answers over 1,000 cases; course-content owner signs off.
  - M2: at least 95% correct-and-cited over 500 held-out questions and zero critical unsupported answers over 1,000 cases; product and course-content owners sign off.
  - M3: at least 98% correct-and-cited over 500 held-out questions and zero critical unsupported answers over 3,000 cases; product and academic owners sign off.
  - State that zero errors on 1,000/3,000 cases only bounds the true rate to about 0.3%/0.1% at 95% confidence; include a rollback to the preceding level.
- [ ] **Step 3: Enter explicitly estimated unit economics**
  - Model: 150 VND/question; infrastructure: 50 VND/question; review: 1.5 minutes at 60,000 VND/hour.
  - Proxy value: 3,333 VND/question, estimated as 4 minutes saved valued at an assumed 50,000 VND/hour; state this is not observed revenue.
  - Review shares: M0 100%, M1 100%, M2 20%, M3 5%.
- [ ] **Step 4: Generate the cost table**

Run: `py scripts/tinh_diem.py --ghi`
Expected: M0 1,700 VND / 49%; M1 1,700 VND / 49%; M2 500 VND / 85%; M3 275 VND / 92%.

- [ ] **Step 5: State the economic conclusion**
  - Mark all inputs as estimates; explain M0–M1 are short validation stages below the 60% target, while M2 is the first estimated level above the target.

### Task 4: Build the roadmap, review calendar, and premortem

**Files:**
- Modify: `ngay-23/3-lo-trinh-ba-tang.md`
- Modify: `ngay-23/4-ra-soat.md`

**Interfaces:**
- Consumes: NV1–NV3 hypotheses, gates, costs, and estimated margins.
- Produces: commitments and stop decisions used verbatim in the leadership summary.

- [ ] **Step 1: Fill all eight “Bây giờ” rows**
  - Include a day-90 delivery milestone from project kickoff for the supervised 30-learner pilot; the learner pilot starts only after the day-60 gate.
  - State hypothesis, thresholds, M0→M1 scope, gate, prerequisites, estimated economics, and stop rule.
  - Stop rule: if at day 90 correct-and-cited answers are below 85% over at least 200 questions, or there is at least one critical unsupported answer in the 1,000-case gate, stop learner-facing auto-response and revert to M0.
- [ ] **Step 2: Fill the other two horizons**
  - “Tiếp theo”: consider M2 only after the numeric gate; decision at day 120.
  - “Sau này”: personalized study plans only if consent/retention controls and adequate approved data exist; no calendar date.
- [ ] **Step 3: Add both roadmap dates**
  - Current-tier delivery: day 90 after project kickoff.
  - Next-tier decision: day 120 after project kickoff.
- [ ] **Step 4: Complete all seven reviews**
  - Day 30, 60, 90; new/retiring model; model price change; competitor/platform feature; regulation/compliance change.
  - Each row names an indicator with numeric trigger, decision, and responsible role.
- [ ] **Step 5: Complete three premortem reasons**
  - Source rights/quality failure points to a Bây giờ prerequisite.
  - Unsupported-answer harm points to the numeric stop gate.
  - Model price/competitor change points to an event-driven review row.

### Task 5: Write the individual leadership slide and AI log

**Files:**
- Modify: `ngay-23/5-slide-lanh-dao.md`
- Modify: `ngay-23/AI_SUPPORT_LOG.md`
- Create: `ngay-23/slide-lanh-dao.pdf` (or `.png` if PDF export is unavailable)

**Interfaces:**
- Consumes: the approved scope, values, gates, and dates from Tasks 1–4.
- Produces: a concise, individual executive summary and a viewable one-page slide.

- [ ] **Step 1: Fill five distinct summary cells**
  - Each cell is at most 60 words.
  - Cell 1 states the recommendation, learner audience, numeric success target, and day-120 decision from project kickoff.
  - Cells 2–5 cover the three horizons, required resources/data, largest risk/early test, and review triggers.
- [ ] **Step 2: Answer the two leadership questions**
  - “Bao giờ xong?” distinguishes day-90 delivery, day-120 decision, and the condition for later work.
  - “Nếu sai thì sao?” uses the NV4 stop rule and explicitly notes the maximum loss is not known without actual budget data; do not invent a cash-loss cap.
- [ ] **Step 3: Create a one-page, readable slide**
  - Use the five cells, place the conclusion first, and save as a PDF or PNG in `ngay-23/`.
  - Add the repository-relative file path to the Markdown slide field.
- [ ] **Step 4: Record AI assistance honestly**
  - State that AI drafted/structured the lab and derived estimates; learner chose the product and supplied identity; scripts verify arithmetic/format only.
  - Say no prior-source figures or external product/legal claims were independently verified.

### Task 6: Run final validation and reconcile the submission

**Files:**
- Verify: `README.md`
- Verify: all seven `ngay-23/*.md` deliverables and slide

- [ ] **Step 1: Recalculate generated values**

Run: `py scripts/tinh_diem.py --ghi`
Expected: exit code 0; all score, rank, cost, and margin values match the assumptions above.

- [ ] **Step 2: Run the complete submission checker**

Run: `$env:PYTHONUTF8 = "1"; py scripts/kiem_nop_bai.py`
Expected: `Sẵn sàng nộp`; review any warnings even when the checker succeeds.

- [ ] **Step 3: Manually reconcile rubric-sensitive claims**
  - Confirm all gates include metric, numeric threshold, sample size, and role.
  - Confirm every “Chờ” choice has a revisit day, all 7 reviews and 3 premortem rows are complete, and no “Sau này” cell promises a date.
  - Confirm the slide opens and its numbers match the Markdown.
  - Confirm no actual source, team, experiment, or legal compliance claim was fabricated.
