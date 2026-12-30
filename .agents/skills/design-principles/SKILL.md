---
name: design-principles
description: "Use to define durable project principles, resolve a product or engineering tradeoff, or check whether a proposal fits past commitments. Return a decision, the rule behind it, and evidence that would change it."
---

# Design principles

Answer **what should win when two good things conflict?** Leave a rule that still helps after the tools, team, or implementation change.

## Find the commitments

1. Name the user, their task, the harm to avoid, and the options, including keeping current behavior. Identify the specific tradeoff.
2. Read the relevant project instructions, contracts, decision records, user evidence, and past failures. Cite the exact source for each binding constraint. Identify dated or conflicting guidance. Distinguish an explicit promise from a pattern in the code.
3. Reuse the project's existing principles and IDs. Label each new rule **proposed** until accepted. If context is thin, state the assumption and proceed provisionally. Ask only if the answer could reverse the decision.

## Write rules that make a choice

Use the fewest principles that separate the options. Start with these proposed defaults where local guidance is silent.

| Conflict | Default decision | What to check |
|---|---|---|
| Speed vs. truthful feedback | Report only the state the system can verify. Show pending work and give users a recovery path. | Interrupt the operation and compare the message with the durable result. |
| Local efficiency vs. user success | Prefer the option that improves the complete task while respecting hard limits. | Check downstream work, failure rates, and affected groups. |
| Convenience vs. user control | Preserve originals and make consequential changes inspectable and reversible where possible. | Exercise cancel, retry, and recovery on real failure paths or safe fixtures. |
| Flexibility vs. complexity | Solve the demonstrated need with the smallest change that preserves known commitments. | Name a second concrete use case before paying for a general mechanism. |

For each relevant rule, give it a stable ID and write **When [conflict], prefer [choice] because [user consequence]. Verify by [observable check]. Revisit if [specific evidence].** State scope and a counterexample. Drop a rule that would justify every option.

## Decide

- Exclude options that violate binding constraints. If those conflict, identify the exact conflict and who can resolve it. Never average a violation into a favorable score.
- Compare remaining options against the same user outcome and guardrails from project-goals, if available. Name the strongest case for the runner-up and the cost of the choice. For a close call, prefer a reversible trial.
- Separate value judgments from factual uncertainties. Hand the latter to empirical-research with the smallest observation that would change the choice. Keep the decision provisional until that observation exists.
- Keep exceptions narrow. Record the reason, affected scope, compensating check, and expiry or review trigger. Propose revisions to the project's existing decision record only when warranted. Keep project-specific commitments out of this reusable skill.

## Return

Lead with the decision and status. Follow with the deciding principle IDs and sources, alternatives and costs, the verification check, and the reversal condition. For a request to define principles, return a short register with one real decision each rule resolves.

**Example.** A document editor can acknowledge a local write immediately. If “Saved” promises cross-device availability, show “Saved on this device” until the server confirms. Check by disconnecting and opening a second device. A local-only editor can truthfully use “Saved” after a durable local write.
