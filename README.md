# Project decision skills

Three reusable, instruction-only skills for deciding what to build and checking whether it worked. Each skill reads the current project's commitments, so different projects can use different rules and targets.

| Skill | Ask it to | What you get |
| --- | --- | --- |
| [design-principles](.agents/skills/design-principles/SKILL.md) | Resolve a tradeoff | A decision, its cost, and what would reverse it |
| [project-goals](.agents/skills/project-goals/SKILL.md) | Define success for a user journey and its subsystems | Metrics, guardrails, evidence gaps, and a verdict |
| [empirical-research](.agents/skills/empirical-research/SKILL.md) | Challenge an idea or proposed fix | A comparison with the baseline, a reproducible check, and a recommendation |

## Try them together

> Use $design-principles, $project-goals, and $empirical-research in order. Should we automatically retry a checkout after a timeout? Identify the user promise, define success and unacceptable outcomes, then test the proposal against the current behavior in a safe environment. Tell me what remains untested.

For example, a retry might improve completion while occasionally creating a duplicate order. If the project promises one order per purchase, a confirmed duplicate blocks rollout even if completion rises. Once the rules and goals are settled, start with `$empirical-research` for the next experiment.

## Install locally in Codex

Download this repository through **Code → Download ZIP** and extract it, or clone it.

```sh
git clone https://github.com/abdullah7041/project-decision-skills.git
```

Choose one scope to avoid duplicate entries.

- **Try this collection.** Open the extracted or cloned folder as your Codex project. It already contains the three folders under `.agents/skills/`.
- **One existing project.** Copy the three folders inside `.agents/skills/` into the project's own `.agents/skills/`.
- **All projects under one OS user.** Copy those same three folders into `%USERPROFILE%\.agents\skills` on Windows or `~/.agents/skills` on macOS or Linux. Keep any unrelated folders. Compare existing copies before replacing them.

Each skill folder should contain its own `SKILL.md` directly. For example, the user-wide path on Windows ends in `.agents\skills\project-goals\SKILL.md`.

Open the intended project in Codex and look for `$project-goals` in the skill picker. Try asking it to define a success metric and a guardrail for one user journey. A local copy stays on that computer. To add a skill to a separate ChatGPT account's online collection, use that account's Skills editor with the corresponding file.

[Codex local skill discovery and scope](https://developers.openai.com/codex/skills/)
