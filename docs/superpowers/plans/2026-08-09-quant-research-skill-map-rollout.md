# Quant Research Skill Map Rollout Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make the approved quantitative-research skill map the durable curriculum for Project Alpha and use it to define Mini Project 001's evidence-based review contract.

**Architecture:** Keep the durable curriculum in one public document under `docs/`. Project-level documents link to it rather than restating its twenty skills. Mini Project 001 declares its intended review targets and records evidence in its own retrospective; Project Ygg remains an external progress view and stores no duplicate state in this repository.

**Tech Stack:** Markdown; PowerShell read-only verification commands.

## Global Constraints

- Public-facing documentation is English by default and uses concise, plain language.
- Project Alpha is the source of truth for skills, prerequisites, evidence, and review standards.
- Project Ygg is updated manually only after a Project Alpha review verifies a skill.
- Do not maintain a duplicate Ygg checklist or progress state in Project Alpha.
- A failed or inconclusive hypothesis may still verify research skills.
- Do not run any git command unless the user gives explicit textual approval first.

---

## File structure

| File | Responsibility |
|---|---|
| `docs/quant-research-skill-map.md` | Durable public curriculum: ownership, status meanings, twenty skills, prerequisites, and mini-project contract. |
| `README.md` | Repository-level pointer to the skill map. |
| `docs/project-spec.md` | Connect the existing mini-project guidance to the skill map and evidence review. |
| `mini-projects/001-first-research-cycle/README.md` | Declare Mini Project 001's review targets and explicitly limited scope. |
| `mini-projects/001-first-research-cycle/retrospective.md` | Capture skill-by-skill evidence and review decisions without storing Ygg progress. |

### Task 1: Publish the durable skill map

**Files:**
- Create: `docs/quant-research-skill-map.md`
- Verify: `docs/quant-research-skill-map.md`

**Consumes:** The approved design in `docs/superpowers/specs/2026-08-09-quant-research-skill-map-design.md`.

**Produces:** A stable public document that later mini-projects can cite as the curriculum authority.

- [ ] **Step 1: Create the document with its ownership boundary**

  Add a `# Quant Research Skill Map` heading and a short `## Purpose` section. State that the map is general quantitative-research training, not an options curriculum or a promise of investment performance. Add `## Ownership` with these exact rules:

  ```markdown
  Project Alpha defines the skills, prerequisites, evidence, and review standards.
  Project Ygg displays progress after a Project Alpha review has verified a skill.
  Project Alpha does not keep a second Ygg checklist or progress record.
  ```

- [ ] **Step 2: Add the four review states**

  Add a `## Skill review states` table with `Not started`, `Pending review`, `Verified`, and `Consolidated`. Define `Verified` as passing review in one mini-project. Define `Consolidated` as passing in three to five materially different mini-projects, with the required count set per skill. State that review evaluates evidence, correctness, explanation, and stated limits; submitted evidence alone is not a pass.

- [ ] **Step 3: Add the twenty skills and their scope rule**

  Add the following grouped, numbered skills exactly. Give each a one-sentence plain-English description taken from the approved design.

  ```markdown
  ## Research design
  1. Define the research question and claim boundary.
  2. Write a falsifiable hypothesis.
  3. Design a reasonable baseline.
  4. Lock the research plan before implementation.

  ## Data and reproducibility
  5. Record data provenance.
  6. Check data quality and record cleaning decisions.
  7. Define when information becomes available.
  8. Construct research variables correctly.
  9. Create a reproducible research run.

  ## Implementation and measurement
  10. Implement the smallest testable rule or model.
  11. Run sanity checks on known small cases.
  12. Define the signal, decision, and execution timeline.
  13. Model basic cost, turnover, and holding assumptions.
  14. Compare results with suitable metrics and charts.

  ## Validation and interpretation
  15. Separate development, adjustment, and final-test periods.
  16. Control parameter selection and iteration.
  17. Interpret sample size and uncertainty.
  18. Run pre-defined robustness and sensitivity checks.

  ## Risk, limits, and learning
  19. Assess risk and applicability limits.
  20. Write a reproducible, evidence-matched conclusion and retrospective.
  ```

  State that Skills 13 and 19 are required when a project makes an investability claim, but may be explicitly out of scope for a descriptive non-trading study.

- [ ] **Step 4: Add prerequisite and mini-project rules**

  Add a `## Learning path` section with the main sequence:

  ```text
  Research design -> data and reproducibility -> rule and sanity checks -> timeline, costs, and comparison -> validation -> limits and conclusion
  ```

  List these cross-dependencies: 4 before 15/16/18; 7 before 12; 10 and 11 before 12–14; 14 and 15 before 17; 17–19 inform 20. Add a `## Mini-project contract` section requiring each project to name (a) skills submitted for review, (b) deliberately out-of-scope skills, (c) planned evidence, and (d) prerequisites used but not being verified.

- [ ] **Step 5: Verify the durable map**

  Run:

  ```powershell
  rg -n "Project Alpha defines|Not started|Consolidated|1\. Define the research question|20\. Write a reproducible|Mini-project contract" docs/quant-research-skill-map.md
  ```

  Expected: one or more matching lines for the ownership statement, both review-state terms, Skills 1 and 20, and the mini-project contract heading.

### Task 2: Make the map discoverable from repository guidance

**Files:**
- Modify: `README.md`
- Modify: `docs/project-spec.md`
- Verify: `README.md`, `docs/project-spec.md`

**Consumes:** `docs/quant-research-skill-map.md` from Task 1.

**Produces:** Repository and project guidance that direct readers to one curriculum authority.

- [ ] **Step 1: Add the root README pointer**

  Under `## Repository map` in `README.md`, change the `docs/` bullet to name the skill map:

  ```markdown
  - `docs/`: project guidance, the quant research skill map, research principles, and AI usage policy.
  ```

  Under `## Working principle`, add this paragraph:

  ```markdown
  The [quant research skill map](docs/quant-research-skill-map.md) defines the skills that mini-projects practise and submit for review.
  ```

- [ ] **Step 2: Replace the project-spec learning approach and research-cycle list**

  In `docs/project-spec.md`, keep the title and opening paragraph. Replace `## Learning approach` and `## Minimum research cycle` with:

  ```markdown
  ## Learning approach

  The [quant research skill map](quant-research-skill-map.md) defines the learning path. Each mini-project selects a small set of skills, gathers evidence, and submits that evidence for review. A project may use prerequisite skills without trying to verify them again.

  Start with the smallest version that can answer the question honestly. Introduce new concepts only when they solve a real problem in the current project. Increase difficulty gradually across later projects.

  ## Minimum research cycle

  1. Define the question, hypothesis, baseline, and plan before final evaluation.
  2. Document the data, information timing, and variable construction.
  3. Implement and sanity-check the smallest rule or model.
  4. Compare it with the baseline using an explicit execution and cost assumption when relevant.
  5. Keep final evaluation separate from development, then state uncertainty and limits.
  6. Record evidence for the selected skills in the retrospective.
  ```

- [ ] **Step 3: Verify links and wording**

  Run:

  ```powershell
  rg -n "quant research skill map|selected skills|evidence" README.md docs/project-spec.md
  ```

  Expected: the root README and project specification both reference the skill map; the project specification also mentions selected skills and retrospective evidence.

### Task 3: Give Mini Project 001 an explicit learning contract

**Files:**
- Modify: `mini-projects/001-first-research-cycle/README.md`
- Verify: `mini-projects/001-first-research-cycle/README.md`

**Consumes:** `docs/quant-research-skill-map.md` from Task 1 and the approved Mini Project 001 scope.

**Produces:** A project brief that sets a realistic first-cycle boundary before the research question is chosen.

- [ ] **Step 1: Replace the generic learning approach with a skill-map link**

  Replace the current `## Learning approach` section with:

  ```markdown
  ## Learning approach

  This project is the first practical cycle in the [quant research skill map](../../docs/quant-research-skill-map.md). It should use a small, single-rule, daily-frequency study. Its purpose is to practise an honest research cycle, not to establish an investable strategy.
  ```

- [ ] **Step 2: Add review targets and intentional limits**

  Add these sections after `## Learning approach`:

  ```markdown
  ## Intended review targets

  The retrospective may submit evidence for Skills 1-12, 14, 15, and 20. Skill 13 uses one fixed, simple cost assumption as a supporting constraint, but is not an initial verification target.

  ## Deliberately out of scope

  Skills 16-19 are not pass targets for this first cycle. The retrospective may identify them as future work, but must not claim that they were verified.

  ## Evidence expected

  Before final evaluation, record the question, hypothesis, baseline, data source, timing assumptions, and development/final-test split. Keep the notebook, settings, and outputs needed to rerun the work. Link these artefacts from the retrospective.
  ```

- [ ] **Step 3: Align success criteria**

  Replace the current three `## Success criteria` bullets with:

  ```markdown
  - The project states its question, baseline, data source, timing assumptions, and limits.
  - The analysis can be rerun and compared with its baseline.
  - The retrospective links evidence for each submitted skill and records the review result.
  - A rejected or inconclusive hypothesis is still a successful learning result when the research process is honest and reproducible.
  ```

- [ ] **Step 4: Verify Mini Project 001 scope**

  Run:

  ```powershell
  rg -n "Intended review targets|Skills 1-12|Skills 16-19|Evidence expected|rejected or inconclusive" mini-projects/001-first-research-cycle/README.md
  ```

  Expected: one matching line for every heading and scope statement.

### Task 4: Turn the retrospective into an evidence-review record

**Files:**
- Modify: `mini-projects/001-first-research-cycle/retrospective.md`
- Verify: `mini-projects/001-first-research-cycle/retrospective.md`

**Consumes:** The status meanings in `docs/quant-research-skill-map.md` and Mini Project 001 targets from Task 3.

**Produces:** A retrospective that distinguishes self-assessment, linked evidence, and reviewer decision.

- [ ] **Step 1: Preserve research-result sections and add an evidence table**

  Keep the existing sections for original hypothesis, methodology, initial impression, mistakes or biases, and final conclusion. Replace `## Skills practised` and its placeholder content with:

  ```markdown
  ## Skill evidence and review

  Complete one row for every skill submitted for review. `Pending review` is not a pass. Do not record Project Ygg progress here.

  | Skill | Evidence link or location | Self-assessment | Review result | Review notes |
  |---|---|---|---|---|
  | Skill ID and name | Notebook section, source file, result, or note | Why this evidence meets the skill | Pending review, Verified, or revision needed | Filled in during review |
  ```

- [ ] **Step 2: Replace the two generic ending prompts**

  Replace `## What I can now explain in my own words` and `## Next skill to strengthen` with:

  ```markdown
  ## What I can now explain

  Explain the most important research judgement from this project in plain language. Include one limitation or uncertainty that remains.

  ## Next skill to strengthen

  Name one skill from the map that remains pending, needs revision, or should be practised again in a different project. State the evidence that the next project should produce.
  ```

- [ ] **Step 3: Verify the review boundary**

  Run:

  ```powershell
  rg -n "Skill evidence and review|Pending review is not a pass|Do not record Project Ygg progress|Review result|Next skill to strengthen" mini-projects/001-first-research-cycle/retrospective.md
  ```

  Expected: matches for the evidence-review heading, the non-pass rule, the no-Ygg rule, the table column, and the next-skill section.

### Task 5: Review the documentation set as one system

**Files:**
- Verify: `README.md`, `docs/quant-research-skill-map.md`, `docs/project-spec.md`, `mini-projects/001-first-research-cycle/README.md`, `mini-projects/001-first-research-cycle/retrospective.md`

**Consumes:** The completed documentation changes from Tasks 1 through 4.

**Produces:** Evidence that terminology, links, and scope are consistent before the user decides whether to create a git commit.

- [ ] **Step 1: Scan for forbidden duplicate-progress wording**

  Run:

  ```powershell
  rg -n -i "Ygg.*(checklist|progress)|progress.*Ygg" README.md docs mini-projects
  ```

  Expected: only policy statements that say Project Alpha does not store Ygg progress; no local Ygg checklist or status table.

- [ ] **Step 2: Check all internal skill-map links**

  Read the three Markdown links that target `docs/quant-research-skill-map.md` and confirm their relative paths resolve from their containing files: `README.md`, `docs/project-spec.md`, and `mini-projects/001-first-research-cycle/README.md`.

- [ ] **Step 3: Perform a plain-language review**

  Read the five documents in order. Confirm that each answers one distinct question: where the curriculum lives, what the skills are, how projects use them, what Mini Project 001 will attempt, and how evidence is reviewed. Simplify any sentence that duplicates another document instead of adding a new responsibility.

- [ ] **Step 4: Request git consent separately if a commit is desired**

  Do not run a git command automatically. Ask the user in plain text whether they want these documentation changes committed, and wait for explicit approval before staging or committing.
