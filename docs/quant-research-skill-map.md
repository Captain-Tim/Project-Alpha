# Quant Research Skill Map

## Purpose

This map is a general curriculum for quantitative-research training. It is not an options curriculum or a promise of investment performance.

## Ownership

Project Alpha defines the skills, prerequisites, evidence, and review standards.
Project Ygg displays progress after a Project Alpha review has verified a skill.
Project Alpha does not keep a second Ygg checklist or progress record.

## Skill review states

| State | Meaning |
|---|---|
| Not started | No mini-project has submitted evidence for the skill. |
| Pending review | A retrospective links evidence, but the evidence has not passed review. |
| Verified | The skill passed review in one mini-project. |
| Consolidated | The skill passed review in three to five materially different mini-projects, with the required count set per skill. |

Review evaluates evidence, correctness, explanation, and stated limits; submitted evidence alone is not a pass.

## Research design

1. Define the research question and claim boundary. State what the project will investigate and what conclusion it can and cannot support.
2. Write a falsifiable hypothesis. Specify an outcome that could reject the idea.
3. Design a reasonable baseline. Define a simple comparison that the proposed rule or model should beat.
4. Lock the research plan before implementation. Record the success criteria, iteration rules, and planned validation before inspecting final results.

## Data and reproducibility

5. Record data provenance. Document the source, licence, coverage, version, and meaning of the fields used.
6. Check data quality and record cleaning decisions. Inspect missing, duplicate, invalid, and unusual observations.
7. Define when information becomes available. Prevent future-data leakage by making the information set and timestamps explicit.
8. Construct research variables correctly. Build inputs, returns, labels, or targets with documented definitions and units.
9. Create a reproducible research run. Make the environment, data flow, settings, and outputs possible to rerun.

## Implementation and measurement

10. Implement the smallest testable rule or model. Translate the hypothesis into a clear implementation before adding complexity.
11. Run sanity checks on known small cases. Use hand-checkable examples or small tests to confirm calculations and program logic.
12. Define the signal, decision, and execution timeline. Describe when a signal is formed, when a decision is made, and when an action can occur.
13. Model basic cost, turnover, and holding assumptions. Include a documented simplified treatment when the project makes a trading claim.
14. Compare results with suitable metrics and charts. Compare the result with its baseline using measures that fit the research question.

## Validation and interpretation

15. Separate development, adjustment, and final-test periods. Keep final evaluation data out of design decisions.
16. Control parameter selection and iteration. Explain what was tuned, when it was chosen, and how result-shopping was limited.
17. Interpret sample size and uncertainty. Distinguish statistical and economic significance, and state the uncertainty in the evidence.
18. Run pre-defined robustness and sensitivity checks. Test a small, planned set of reasonable alternatives without searching for the best story.

## Risk, limits, and learning

19. Assess risk and applicability limits. Address relevant exposure, drawdown, liquidity, capacity, and market-setting limits.
20. Write a reproducible, evidence-matched conclusion and retrospective. Explain the result, limitations, learning, and next step without claiming more than the evidence supports.

Skills 13 and 19 are required when a project makes an investability claim, but may be explicitly out of scope for a descriptive non-trading study.

## Learning path

```text
Research design -> data and reproducibility -> rule and sanity checks -> timeline, costs, and comparison -> validation -> limits and conclusion
```

Important cross-dependencies are:

- Skill 4 before Skills 15, 16, and 18.
- Skill 7 before Skill 12.
- Skills 10 and 11 before Skills 12 through 14.
- Skills 14 and 15 before Skill 17.
- Skills 17 through 19 inform Skill 20.

## Mini-project contract

Each mini-project must name:

- skills submitted for review;
- deliberately out-of-scope skills;
- planned evidence; and
- prerequisites used but not being verified.
