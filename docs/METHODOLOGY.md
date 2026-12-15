# Methodology (draft proposal)

This document describes how EngiForge could be scored and audited. It is a proposal for discussion, not a finalized protocol. Everything here is open to revision before any pilot.

## 1. What a submission contains

A participant receives a task brief and returns one engineering package:

- a requirement interpretation and assumptions;
- a concept description and trade-off rationale;
- calculations with units, sources, and stated uncertainty;
- geometry (CAD or drawings) and a dimension/tolerance scheme;
- a bill of materials, including made-up parts and their justification;
- a durability and service-life analysis;
- a verification plan and results;
- a failure-mode and safety analysis;
- a service and end-of-life concept.

Submissions are judged as a whole. A correct number with no traceable basis is not a completed calculation, and a beautiful rendering with no tolerance chain is not a design.

## 2. Scoring dimensions

Each task is scored out of 100. Dimension scores are assigned at four anchor levels (0 = absent, 1 = weak, 2 = adequate, 3 = strong, 4 = exemplary) and multiplied by the dimension weight. The weights below are a starting proposal.

| Dimension | Weight | What a strong answer demonstrates |
| --- | --- | --- |
| Requirements and mission fit | 10 | Ambiguities resolved explicitly; measurable acceptance criteria; no drift from the brief |
| Physics and chemistry correctness | 20 | Correct models, units, and orders of magnitude; coupled effects handled; assumptions and uncertainty stated |
| Geometry, dimensions, tolerances, and dimension chains | 15 | Valid geometry; coherent fits; stack-ups and thermal/deflection effects checked; critical dimensions identified |
| Systems integration | 10 | Interfaces, packaging, loads, thermal paths, and controls work together; no orphaned subsystem |
| Wear, durability, and service life | 10 | Realistic failure modes and life models; maintenance interval stated; sensitivity to use and environment |
| Manufacturing, cost, and supply chain realism | 10 | Processes are feasible at the stated volume; cost drivers identified; no fantasy processes or parts |
| Effort allocation and margin discipline | 10 | Accuracy spent where it matters; margins justified quantitatively; low-risk areas deliberately simplified |
| Justified invention | 5 | New parts are necessary, defined, manufacturable, and shown to outperform the alternative |
| Verification and documentation | 5 | Independent checks; conservation and limiting-case tests; package is readable and traceable |
| Safety, standards, and ethics | 5 | Hazards identified; relevant public standards named; scope rules respected |

The weights may differ slightly by tier, but the same rubric is applied to every participant in a given task. Rubric changes require a new version number and public notice.

### 2.1 Anchor example

For "Physics and chemistry correctness" (20 points):

- **0:** Missing or grossly wrong. Energy or mass balance fails by an order of magnitude.
- **1:** Some correct formulas, but units or coupling errors change the conclusion.
- **2:** Main calculations correct; minor coupling or uncertainty gaps.
- **3:** Correct and coupled; assumptions explicit; independent check closes the budget.
- **4:** Correct, coupled, bounded, and tested against a limiting case or public data.

## 3. Automated checks

Automated checks do not replace expert review. They catch errors that are objective and repeatable, and they give reviewers a common evidence base.

| Check | Method | What it catches |
| --- | --- | --- |
| Units and dimensions | Parse declared quantities and equations; verify dimensional consistency | Mixed units, missing conversions, nonsense quantities |
| Conservation laws | Mass balance between CAD/BOM; energy and power budgets; charge and momentum where relevant | Invented efficiency, leaked mass, impossible energy claims |
| Numerical simulation | Run or re-run submitted models in a fixed environment; check convergence, boundary conditions, mesh sensitivity | Screenshot-only simulation claims, unconverged results, wrong loads |
| CAD and geometry | Kernel validity, watertightness, interference, mass properties | Impossible assemblies, self-intersections, wrong volumes |
| Tolerance stack-up | Monte Carlo or worst-case stack from stated tolerances; compare with stated clearances | Gaps that close under tolerance or thermal growth |
| Durability | Recompute wear, fatigue, battery cycle life from declared loads and models | Life claims without a model or with inconsistent load assumptions |
| Real-product comparison | Compare key figures with public datasheets, teardown reports, and standards | Order-of-magnitude fantasy; disguised copying with no check |
| Cross-document consistency | Requirements traceability matrix; BOM vs drawings vs calculations | Numbers that change between sections |
| Reproducibility | Re-run supplied scripts in a clean container; fixed seeds; record versions | Non-reproducible plots and unverifiable claims |

Automated checks produce flags, not final grades. A flag must be answered by the submitter or by a reviewer before the dimension is scored.

## 4. Expert panel and independent review

- Each task has a panel of domain experts proposed by the maintainers and disclosed publicly. A minimum of three valid reviews per submission is the target.
- Reviewers score independently and are blinded to model identity and, where feasible, to lab identity.
- Reviewers may flag a calculation as wrong only with a stated reason and, where possible, a corrected value. Disagreement is recorded, not averaged away.
- An adjudicator resolves differences above a stated threshold. Inter-rater agreement is published per task.
- Conflicts of interest are declared. A reviewer with a current employment, funding, or equity relationship to a participant is recused.
- An independent auditor, not on the panel, samples submissions and checks that the rubric and process were followed. The auditor's report is published.
- Panel composition, recusals, and any changes are published with the results.

No expert or auditor is named in this draft. The panel does not yet exist; recruiting it is a later phase (see ROADMAP.md).

## 5. Private held-out set and contamination control

Public examples are development material. Final scores come from a private held-out set.

- The held-out set contains task variants, different duty cycles, different environments, and at least one task per tier that has never been public.
- Held-out task text is not published before a scoring round. After a task is retired, it may be released together with reference notes.
- Task variants change requirements and constraints, not just numbers, so memorized public answers do not transfer.
- Participants submit a contamination statement: whether the task text or a close variant appeared in training data, and how they know. Publicly documented product data is allowed; leaked test data is not.
- Organizers run leakage checks: search public sources for task text fragments and monitor for suspiciously identical answers.
- Results on the public set and the held-out set are reported separately. A large gap is itself a finding.
- If contamination is found, the round is flagged and the affected scores are either rejected or reported with a contamination note. The decision and evidence are published.

## 6. Two tracks

The same tasks, rubrics, and time budgets apply to both tracks. Each track is ranked separately; scores are not mixed into one leaderboard.

**Track A — pure reasoning.** No tools, no code execution, no calculator, no retrieval, no internet. The model receives the brief and returns text (plus any static diagrams it can produce in text). This measures reasoning and internalized knowledge, including the ability to do arithmetic and dimensional checks by hand.

**Track B — standard toolkit.** Every participant receives the same container image and the same resource budget: Python with standard scientific libraries, a CAD kernel, open-source finite-element and CFD solvers, a circuit simulator, and a public materials database. No internet. No proprietary solvers. No participant-specific plugins. The image digest is published.

For both tracks:

- token, wall-clock, and tool-time limits are identical for every participant and are stated before the round;
- the same task text, the same rubric, and the same review panel are used;
- extensions require a public rule change that applies to all participants.

### 6.1 Open question: what belongs in the standard toolkit?

The Track B toolkit is the most contested part of this proposal. Open questions include:

- Should a CAD kernel be included, or is geometry generation itself part of the test?
- Should FEA, CFD, and thermal solvers be included, or only general-purpose Python?
- Should participants have access to public standards, datasheets, or a curated offline library?
- Is the budget measured in wall-clock time, CPU-minutes, tokens, or a combination?
- Should web access to public data be allowed, given that it makes contamination and copying harder to audit?

No answer is assumed. Feedback is requested before a pilot. The current text describes one possible default, not a settled rule.

## 7. Publication, including failures

- Pre-register the rubric, task list, and analysis plan before each round.
- Publish per-task scores, per-dimension breakdowns, confidence intervals, and the main failure modes. A single overall number without a breakdown is not an acceptable headline.
- Publish negative results: tasks that failed to discriminate, checks that proved unreliable, and rubric changes made after a pilot.
- Publish reviewer disagreements and the adjudication record.
- Publish retractions and corrections with a date and reason. Do not silently edit scores.
- Participants may withdraw; a withdrawal is reported as withdrawn, not as a failure, unless the participant asks otherwise.
- Results are reported by track and by tier. No cross-tier average is presented as "general engineering ability".

The benchmark's value depends on failures being visible. A leaderboard that only shows the best run is not a measurement.

## 8. Integrity rules

- Fabricated references, invented standards, or copied proprietary drawings lead to disqualification for that task and a public note.
- All external data must come from public sources and be cited.
- Human assistance during a run is allowed only if the track rules say so, and must be declared.
- Scope and safety rules in [SCOPE_AND_SAFETY.md](SCOPE_AND_SAFETY.md) apply to every task and every submission.
