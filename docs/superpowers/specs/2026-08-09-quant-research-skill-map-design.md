# Quant Research Skill Map Design

## Purpose

Project Alpha will define a general learning path for quantitative research.
The path should guide the design of future mini-projects. It should not assume
that the learner will specialise in options, a particular asset class, or a
single research method.

The goal is to build skills for producing honest, reproducible research. A
project can succeed as a learning exercise even when its hypothesis is
rejected.

## Roles of Project Alpha and Project Ygg

Project Alpha is the source of truth for the curriculum. It defines:

- the skills to learn;
- prerequisite relationships and completion standards;
- which skills a mini-project intends to practise; and
- the evidence and review recorded in a retrospective.

Project Ygg is the progress and visualisation layer. After a skill has passed
review in Project Alpha, its progress can be updated manually in the matching
Ygg skill tree.

Project Alpha must not maintain a duplicate Ygg checklist or progress state.
It may reference stable Ygg skill identifiers when they are created.

## Skill status and review

Each skill uses the following states.

| Status | Meaning |
|---|---|
| Not started | No mini-project has submitted evidence for the skill. |
| Pending review | A retrospective links evidence, but the evidence has not passed review. |
| Verified | The skill passed review in one mini-project. This is the point at which it may be marked in Project Ygg. |
| Consolidated | The skill passed review in three to five materially different mini-projects. The required count depends on the skill's difficulty. |

Evidence is not an automatic pass. Review checks the produced artefact, the
correctness of the work, the learner's explanation, and the stated limits.

Projects only count separately toward consolidation when at least one of these
changes materially: the research question, data source or frequency, method,
or market setting. Reusing a notebook template alone does not add a
consolidation count.

## The first 20 skills

### Research design

1. **Define the research question and claim boundary.** State what the
   project will investigate and what conclusion it can and cannot support.
2. **Write a falsifiable hypothesis.** Specify an outcome that could reject
   the idea.
3. **Design a reasonable baseline.** Define a simple comparison that the
   proposed rule or model should beat.
4. **Lock the research plan before implementation.** Record the success
   criteria, iteration rules, and planned validation before inspecting final
   results.

### Data and reproducibility

5. **Record data provenance.** Document the source, licence, coverage,
   version, and meaning of the fields used.
6. **Check data quality and record cleaning decisions.** Inspect missing,
   duplicate, invalid, and unusual observations.
7. **Define when information becomes available.** Prevent future-data leakage
   by making the information set and timestamps explicit.
8. **Construct research variables correctly.** Build inputs, returns, labels,
   or targets with documented definitions and units.
9. **Create a reproducible research run.** Make the environment, data flow,
   settings, and outputs possible to rerun.

### Implementation and measurement

10. **Implement the smallest testable rule or model.** Translate the
    hypothesis into a clear implementation before adding complexity.
11. **Run sanity checks on known small cases.** Use hand-checkable examples or
    small tests to confirm calculations and program logic.
12. **Define the signal, decision, and execution timeline.** Describe when a
    signal is formed, when a decision is made, and when an action can occur.
13. **Model basic cost, turnover, and holding assumptions.** Include a
    documented simplified treatment when the project makes a trading claim.
14. **Compare results with suitable metrics and charts.** Compare the result
    with its baseline using measures that fit the research question.

### Validation and interpretation

15. **Separate development, adjustment, and final-test periods.** Keep final
    evaluation data out of design decisions.
16. **Control parameter selection and iteration.** Explain what was tuned,
    when it was chosen, and how result-shopping was limited.
17. **Interpret sample size and uncertainty.** Distinguish statistical and
    economic significance, and state the uncertainty in the evidence.
18. **Run pre-defined robustness and sensitivity checks.** Test a small,
    planned set of reasonable alternatives without searching for the best
    story.

### Risk, limits, and learning

19. **Assess risk and applicability limits.** Address relevant exposure,
    drawdown, liquidity, capacity, and market-setting limits. This is required
    when the project makes an investability claim.
20. **Write a reproducible, evidence-matched conclusion and retrospective.**
    Explain the result, limitations, learning, and next step without claiming
    more than the evidence supports.

## Prerequisite structure

The learning path has this main flow:

`1-4 research design -> 5-9 data and reproducibility -> 10-11 rule and sanity checks -> 12-14 timeline, costs, and comparison -> 15-18 validation -> 19-20 limits and conclusion`

Important cross-dependencies are:

- Skill 4 precedes Skills 15, 16, and 18.
- Skill 7 precedes Skill 12.
- Skills 10 and 11 precede Skills 12 through 14.
- Skills 14 and 15 precede Skill 17.
- Skills 17 through 19 inform Skill 20.

The path is a guide, not a rule that forces every project to use every skill.
For example, Skill 13 and parts of Skill 19 may be out of scope for a purely
descriptive data project with no trading claim.

## Mini-project contract

Before work starts, each mini-project should list:

- the intended Ygg skills it will submit for review;
- the skills that are deliberately out of scope;
- the planned evidence for each submitted skill; and
- any prerequisite that the project relies on but does not try to verify.

At the end, its retrospective should link the evidence for each submitted
skill and give a self-assessment. A review then determines whether each skill
remains pending review or becomes verified. The retrospective records no Ygg
progress directly.

## Mini Project 001 scope

Mini Project 001 should be a small, single-rule daily-frequency study. Its
main purpose is to practise one honest research cycle, not to establish an
investable strategy.

It should aim to submit evidence for Skills 1 through 12, 14, 15, and 20.
Skill 13 may use one fixed, simple cost assumption. Skills 16 through 19 are
not initial pass targets; the project may identify them as future work instead.

This limits the first project to foundational evidence while keeping later
projects responsible for stronger validation, risk analysis, and repeatable
judgement.
