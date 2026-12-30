---
name: project-goals
description: "Use to define or assess success for a project and its subsystems, select metrics, set acceptance criteria, or investigate conflicting indicators. Return a measurable user outcome, linked subsystem checks, and a verdict with evidence gaps."
---

# Project goals

Start with **who needs to accomplish what, under which conditions, and how would we know it worked?** Keep one primary outcome for each distinct user journey. Track harms separately.

## Define success before looking at results

1. Read the brief, commitments, existing measures, relevant design-principles, and available evidence. Cite sources. Separate adopted goals from proposals, observed baselines from targets, and hard requirements from preferences.
2. Define the unit of work, eligible population, start and end events, deadline, and the observable evidence of a correct result. Include retries under the same task ID when they serve the same intent. Specify exclusions in advance.
3. Choose the smallest set of measures that would change a decision. For a completion rate, use verified successful tasks divided by all eligible starts. Report the raw counts. For other outcomes, specify units, direction, aggregation, and the population measured. Pair speed or volume with a quality check that exposes shortcuts.
4. Set guardrails for credible harms, such as lost work, duplicate charges, accessibility regressions, or cost per successful task. State what blocks release and what prompts investigation. Apply existing thresholds. Label new ones as proposals with a reason. If the baseline is missing, specify how to collect it and leave the current value unknown.

## Connect the parts

Trace the journey through actual subsystems and handoffs. For each critical step, state what it contributes, how it can fail, and one diagnostic that would explain a change in the parent outcome. Include a countercheck for a local win that could hurt users. Remove measures with no decision attached.

Use stable goal IDs. Return a compact table with these columns, splitting long definitions into notes.

| Goal and parent | Metric and population | Baseline → target by date | Evidence and review cadence | Status and action |
|---|---|---|---|---|
| G1 · User outcome | Correctly completed tasks / eligible starts within the agreed window | Observed value → agreed threshold | End-to-end record and owner if known | Compare to target |
| G1.1 · Critical step | Step failures / eligible step entries | Baseline → limit | Linked traces | Investigate contribution to G1 |
| H1 · Guardrail | Harmful events / exposed tasks, plus count | Baseline → allowed limit | Independent check | Hold if the limit is breached |

## Judge the evidence

- Compare like populations and versions. Break out material segments, including small groups an average could hide. Report sample sizes, spread or uncertainty where relevant, and the measurement window.
- Reconcile eligible starts with verified successes, known failures, pending outcomes, and missing evidence. Keep these categories disjoint. Show exclusions separately. If unresolved cases could change the conclusion, show lower and upper bounds. A zero denominator is unmeasured.
- Mark each required goal **met**, **missed**, or **unknown**. A demonstrated breach remains a miss even with missing evidence elsewhere. Report an overall pass only when required outcomes and guardrails are supported. Keep any stricter project rules.
- End with the most useful next action, who owns it if known, and when to recheck. Send uncertain causal explanations to empirical-research as hypotheses.

**Illustration.** For a shared editor, measure edits visible intact on another device within a minute per eligible save. Track local write failures, sync delay, and cross-device read errors separately. Count false “Saved” messages as a guardrail. With 90 verified successes, 6 failures, and 4 unknown outcomes in 100 starts, success is bounded by 90–94%. A 95% target would already be missed. These numbers are illustrative.
