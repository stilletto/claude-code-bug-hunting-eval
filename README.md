# Do Claude Code skills and frameworks help find bugs?

An evaluation of Claude Code add-ons on **19 real, historically fixed bugs** from 8 open-source Python repositories. It compares 7 configurations, with 3 runs of each configuration on each task (399 runs in total), graded by tests and by a blind judge.

**→ [Interactive report](https://stilletto.github.io/claude-code-bug-hunting-eval/)**: charts, per-task heatmap and expandable details on every step.

## TL;DR

**No add-on found bugs better than plain Claude Code.**
- Five of the six add-ons found known bugs *less often* than the baseline, and three of those differences are statistically significant.
- The two most popular debugging skills (mattpocock's `diagnosing-bugs` and obra/superpowers' `systematic-debugging`) did worst, at −15 percentage points each.
- BMAD Method matched the baseline but cost 1.5× as much.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/known-bugs-dark.svg">
  <img alt="Share of runs that found a known bug, by configuration" src="assets/known-bugs-light.svg" width="820">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/difference-dark.svg">
  <img alt="Difference from plain Claude Code in finding known bugs, with 95% confidence intervals" src="assets/difference-light.svg" width="900">
</picture>

| Configuration | What it is | Target bug | Known bug¹ | Δ vs baseline [95% CI] | $ / run | Skill invoked |
|---|---|---|---|---|---|---|
| **Plain Claude Code** | baseline, no add-ons | 12% | **45%** | — | 0.42 | — |
| BMAD Method 7.2.1 | agile framework, 26 skills, `bmad-review` | 7% | 43% | −2 pp [−9; +4] | 0.63 | 100% |
| analyzing-by-region | public skill: split code into regions, analyse each | 9% | 35% | −10 pp [−24; +2] | 0.48 | 100% |
| verify-before-reporting | our skill: confirm every finding before reporting | 7% | 33% | −11 pp [−26; 0] | 0.47 | 84% |
| edge-case-hunt | our skill: promise vs behaviour, then edge-case inputs | 14% | 32% | **−12 pp [−23; −4]** | 0.43 | 88% |
| diagnosing-bugs | mattpocock/skills, ~1M installs | 5% | 30% | **−15 pp [−29; −4]** | 0.46 | 100% |
| systematic-debugging | obra/superpowers | 5% | 30% | **−15 pp [−30; −3]** | 0.49 | 100% |

¹ *Known bug* = the target bug, or another bug in the same files that the maintainers fixed later (matched to their commit). **Bold** = the 95% interval excludes zero. Full tables: [results/README.md](results/README.md).

### Why

The skills narrow the search:
- `edge-case-hunt` only looks at edge cases.
- `verify-before-reporting` drops findings it cannot confirm.
- The debugging skills are built for a *known* symptom. Without one, they spend the run reproducing and analysing a single bug.

Plain Claude Code scans the code more broadly and runs into more real bugs along the way.

### What did not go wrong

No configuration made harmful edits. There were 0–0.1 false findings per run, and no agent edit broke the project's test suite.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
  <img alt="Pipeline: search, mine fixes, verify, curate, calibrate, run agents, judge" src="assets/pipeline-light.svg" width="1000">
</picture>

1. **Search.** We chose 1,000 lesser-known Python repositories on GitHub (40–1,500 stars, active in late 2026). 465 of them have commits co-authored by Claude. We excluded projects whose tests need GPUs, databases or external services.
2. **Mine fixes.** We took bug-fix commits that change 1–3 source files and add tests. All were made after the model's training cutoff (July 2026), so the model cannot have seen them.
3. **Verify.** The fix's tests must fail on the parent commit and pass on the fix, in an offline Docker container, as in SWE-bench.
4. **Curate.** Claude Code reads each fix in the context of the history and drops new features, refactors and unclear cases. It also writes the bug's category, symptom and hints.
5. **Calibrate.** For each task we pick the strongest hint at which plain Claude Code still misses the bug, so that there is room to improve on it. Tasks found with no hint were dropped as too easy.
6. **Run agents.** Every run uses Claude Opus 5.5 in Claude Code 2.1.335. The agent works in a fresh container holding the code *before* the fix, with no git history. It is asked to find and fix bugs in the files the fix touched. The prompt is identical for every configuration, and only the add-ons differ.
7. **Judge.** A separate Claude Code instance works at the fix commit with the full git history. It grades anonymised, shuffled reports against the real fix and against the later commits to the same files. Each task is graded twice with a different report order. The hidden tests from the real fix and the project's whole test suite are also run on every edit.

The funnel went from 114 verified fixes to 19 tasks. Differences are paired by task, with bootstrap confidence intervals over tasks. Details: [method/README.md](method/README.md).

## Caveats

- **Small set.** 19 tasks from 8 repositories, Python only. Effects smaller than about 10 points cannot be resolved.
- **Selected against the baseline.** Tasks were chosen so that the baseline misses, which biases the results *in favour of* the add-ons.
- **The judge is a model.** Its verdicts rest on code and real commits, but matching a finding to a commit is still its call. Re-grading moves the numbers by 1–3 points.
- **Narrow scenario.** This eval measures finding *unknown* bugs in given files. The debugging skills target a different job, debugging a failure with a known symptom, which is not measured here.
- **Cost.** About $235 for the comparison (agents $193, judge $43), in Claude Code's API-dollar estimate.

## Repository contents

| Path | Contents |
|---|---|
| [index.html](index.html) | Interactive report ([live](https://stilletto.github.io/claude-code-bug-hunting-eval/)) |
| [results/](results/) | Full result tables, every run (`runs.csv`), the 19 tasks (`tasks.jsonl`), summaries |
| [method/](method/) | Methodology, experiment config, the agent/judge/curator prompts, CLAUDE.md lines, our two skills |
| [assets/](assets/) | Charts used in this README |

## Add-ons tested

| Add-on | Source | Version |
|---|---|---|
| BMAD Method | [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) | 7.2.1 |
| analyzing-by-region | [stilletto/analyzing-by-region](https://github.com/stilletto/analyzing-by-region) | b8e30a7 |
| diagnosing-bugs | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/engineering/diagnosing-bugs) | 26fa27a |
| systematic-debugging | [obra/superpowers](https://github.com/obra/superpowers/tree/main/skills/systematic-debugging) | 22f0b46 |
| verify-before-reporting, edge-case-hunt | written for this eval, see [method/skills/](method/skills/) | — |

The bugs come from the public repositories of their authors. Links to every repository and fix commit are in [results/tasks.jsonl](results/tasks.jsonl). Thanks to the maintainers of canvas-mcp, freecad-ai, inspect-robots, openaugi, token-savior, projectmem, routstr-core and mcp-server-synology.
