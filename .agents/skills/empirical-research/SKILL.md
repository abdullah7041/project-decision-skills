---
name: empirical-research
description: "Use to investigate a new request or idea, challenge a proposed fix, or compare alternatives against project principles, goals, and relevant skills. Run a discriminating check when possible and give an evidence-backed recommendation with reproducible details."
---

# Empirical research

Answer **what observation would change the decision?** Match the effort to the uncertainty, stakes, and reversibility of the change.

## Frame the decision

1. Identify the user's underlying need, current behavior, proposed change, credible alternative, and cost of doing nothing. Distinguish evidence of a real problem from evidence that the proposed solution works.
2. Read the applicable design-principles, project-goals, and relevant domain skills, including their checks and exceptions. Cite the rule or goal IDs that matter. If absent, derive provisional criteria from project commitments, label assumptions, and continue. Avoid circular calls between skills.
3. State the strongest competing explanation. Write a prediction before testing. **For [population], changing [one factor] from [baseline] to [candidate] should move [outcome] by [meaningful amount] within [window], while [guardrails] hold.** Define a result that would refute it. For a qualitative question, specify observable behaviors and a consistent rubric.

## Gather and test

- Inspect existing traces, user reports, decisions, and prior attempts. For external claims, consult relevant primary sources and seek counterevidence. Cite links, dates or versions, limitations, and applicability. Keep outside findings distinct from observations in this project.
- Choose the cheapest safe check that can separate explanations. Reproduce a bug on the baseline, replay matched cases for a proposed fix, compare prototypes on the same tasks for usability, or analyze a cohort for prevalence. Use an appropriate control. Include a known-good case and a case that should be refused or fail where relevant.
- Set eligibility, sample size or stopping rule, evaluation criteria, and exclusions before comparing. Preserve a fresh challenge case when tuning. Keep input, version, environment, and scoring method comparable. Vary only the claimed cause when attributing an effect. For noisy results, repeat, counterbalance order, or report uncertainty. Use blind review for subjective judgments when feasible.
- **Run the available check.** Use authorized, low-risk evidence or an isolated fixture. Keep private data out of examples and logs. Stay within the request's scope for spend, live changes, and contact with users. If blocked, report the precise gap, any narrower check completed, and the minimum next experiment. Label an unrun prediction **untested**.
- Preserve the first result, retries, missing cases, and unexpected effects. Report counts and denominators by relevant segment. Check that the measuring tool detects a known failure. Separate product behavior from input, instructions, implementation, test, and environment issues. Narrow causal claims to what the comparison isolates.

## Return a decision

Lead with **adopt**, **pilot**, **revise**, **reject**, or **inconclusive** and state the scope. A hard constraint violation rules out adoption as tested. An inconclusive result calls for the smallest check likely to change the decision.

Include a short table of **criterion and source | prediction | baseline | candidate | verdict**. Then give the strongest contrary evidence, uncertainty, and a reproduction note with inputs, versions, exact steps or query, and evidence locations. Distinguish measured results from inferences. Name a rollback or reconsideration trigger. Recommend changes to a principle or goal explicitly if justified. Never silently relax one after seeing results.

**Illustration.** Test an optimistic “Saved” label by interrupting sync after a local write. Compare the displayed state with a second device's read, then reconnect and check for lost or duplicate edits. A simulated interruption can expose a false claim. It cannot establish how often users lose work or which label they understand best.
