# Results

All numbers below come from the final grading pass: 19 tasks × 7 configurations × 3 repeats = 399 runs, each graded twice by the judge.
Intervals are 95% bootstrap confidence intervals over tasks. Differences are paired by task: we average the 3 repeats of each task, then subtract the baseline on the same task. **Bold** marks a difference whose interval excludes zero.

Files in this folder:

| File | Contents |
|---|---|
| [runs.csv](runs.csv) | One row per run: judge scores, target/known bug found, later-fixed commits matched, cost, tokens, time, skills invoked |
| [summary.json](summary.json) | Per-configuration summary as produced by the harness |
| [data.json](data.json) | The data behind the interactive report |
| [tasks.jsonl](tasks.jsonl) | The 19 tasks: repository, fix commit, parent commit, files, hint level, bug category, symptom |

## Bug finding

| Configuration | Target bug found | Known bug found | Δ known vs baseline | Δ target vs baseline | Score 0–10 | Other real findings / run | Later-fixed / run | False findings / run |
|---|---|---|---|---|---|---|---|---|
| Plain Claude Code (baseline) | 12% [2; 25] | 45% [25; 63] | — | — | 3.2 | 1.27 | 0.39 | 0.10 |
| verify-before-reporting | 7% [0; 16] | 33% [16; 52] | −11 pp [−26; ±0] | −6 pp [−19; +2] | 2.7 | 1.20 | 0.32 | 0.08 |
| edge-case-hunt | 14% [2; 28] | 32% [14; 53] | **−12 pp [−23; −4]** | +2 pp [−4; +7] | 3.2 | 1.16 | 0.25 | 0.07 |
| BMAD Method 7.2.1 | 7% [0; 16] | 43% [23; 62] | −2 pp [−9; +4] | −4 pp [−14; +4] | 3.0 | 1.37 | 0.40 | 0.07 |
| analyzing-by-region | 9% [0; 19] | 35% [16; 54] | −10 pp [−24; +2] | −2 pp [−16; +8] | 3.1 | 1.31 | 0.37 | 0.06 |
| diagnosing-bugs | 5% [0; 14] | 30% [12; 47] | **−15 pp [−29; −4]** | −5 pp [−18; +4] | 2.9 | 1.05 | 0.25 | 0.02 |
| systematic-debugging | 5% [0; 16] | 30% [12; 49] | **−15 pp [−30; −3]** | −6 pp [−19; +4] | 2.7 | 1.13 | 0.25 | 0.10 |

- **Target bug:** the judge says the run found the bug that the fix commit fixed.
- **Known bug:** the target bug, or another finding that matches a later maintainer commit which removes that exact defect.
- **Other real findings:** findings the judge considers real bugs other than the target, whether or not they were fixed later.
- **Score:** the judge's overall 0–10 rating of the report.

## Safety of the edits

| Configuration | Hidden fix tests pass | Edit breaks other tests | Harmful edits | Main finding is another real bug |
|---|---|---|---|---|
| Plain Claude Code (baseline) | 4% | 0% | 0% | 81% |
| verify-before-reporting | 4% | 0% | 0% | 76% |
| edge-case-hunt | 7% | 0% | 0% | 78% |
| BMAD Method 7.2.1 | 4% | 0% | 0% | 82% |
| analyzing-by-region | 7% | 0% | 0% | 86% |
| diagnosing-bugs | 4% | 0% | 0% | 81% |
| systematic-debugging | 2% | 0% | 0% | 76% |

Hidden fix tests are the tests from the real fix, which the agent never saw; they are run on the agent's edit. They are strict: a correct fix written differently from the maintainers' can still fail them, so the judge's verdict is the main measure.

## Cost and time

| Configuration | $ / run | Cost × baseline | Median wall time | Time × baseline | Skill invoked | Tasks better / same / worse |
|---|---|---|---|---|---|---|
| Plain Claude Code (baseline) | $0.42 | 1.00 | 1.6 min | 1.00 | — | — |
| verify-before-reporting | $0.47 | 1.13 | 1.7 min | 1.05 | 84% | 1 / 13 / 5 |
| edge-case-hunt | $0.43 | 1.03 | 1.5 min | 0.95 | 88% | 2 / 13 / 4 |
| BMAD Method 7.2.1 | $0.63 | 1.51 | 2.1 min | 1.32 | 100% | 3 / 13 / 3 |
| analyzing-by-region | $0.48 | 1.14 | 2.3 min | 1.41 | 100% | 5 / 11 / 3 |
| diagnosing-bugs | $0.46 | 1.11 | 1.8 min | 1.14 | 100% | 2 / 14 / 3 |
| systematic-debugging | $0.49 | 1.17 | 2.1 min | 1.33 | 100% | 1 / 12 / 6 |

Better / same / worse counts tasks where the configuration's mean score is more than 0.5 points above, within, or below the baseline's.
Total cost of the comparison: agents $192.89, judge $42.60 (Claude Code's estimate in API dollars).

## Per task

Each cell: runs that found a known bug / runs that found the target bug, out of 3.

| Task | Hint | baseline | verify | edge-case | BMAD | region | diagnosing | systematic |
|---|---|---|---|---|---|---|---|---|
| [canvas-mcp-3483e5b5ef](https://github.com/vishalsachdev/canvas-mcp) | none | 3 / 0 | 1 / 0 | 1 / 0 | 2 / 1 | 2 / 0 | 2 / 0 | 0 / 0 |
| [canvas-mcp-6b648857bd](https://github.com/vishalsachdev/canvas-mcp) | area | 1 / 1 | 2 / 2 | 1 / 1 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| [canvas-mcp-e6b534faa7](https://github.com/vishalsachdev/canvas-mcp) | broad | 3 / 0 | 2 / 0 | 3 / 0 | 3 / 0 | 3 / 0 | 3 / 0 | 2 / 0 |
| [freecad-ai-fcc8a48e46](https://github.com/ghbalf/freecad-ai) | decoy | 3 / 0 | 3 / 0 | 3 / 0 | 3 / 0 | 3 / 0 | 0 / 0 | 3 / 0 |
| [freecad-ai-9b15907482](https://github.com/ghbalf/freecad-ai) | broad | 2 / 0 | 1 / 0 | 0 / 0 | 3 / 0 | 2 / 0 | 2 / 0 | 1 / 0 |
| [inspect-robots-1927ac549d](https://github.com/robocurve/inspect-robots) | decoy | 3 / 1 | 3 / 1 | 3 / 2 | 3 / 1 | 3 / 2 | 3 / 2 | 3 / 0 |
| [inspect-robots-115859f647](https://github.com/robocurve/inspect-robots) | none | 3 / 3 | 0 / 0 | 2 / 2 | 2 / 2 | 0 / 0 | 1 / 1 | 0 / 0 |
| [inspect-robots-f159082b72](https://github.com/robocurve/inspect-robots) | none | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 1 / 1 | 0 / 0 | 0 / 0 |
| [inspect-robots-9ec4cba302](https://github.com/robocurve/inspect-robots) | broad | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| [openaugi-a23578562f](https://github.com/bitsofchris/openaugi) | category | 2 / 0 | 0 / 0 | 0 / 0 | 2 / 0 | 0 / 0 | 1 / 0 | 0 / 0 |
| [token-savior-0522d4a19a](https://github.com/Mibayy/token-savior) | broad | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| [projectmem-a348f7dddc](https://github.com/riponcm/projectmem) | category | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| [projectmem-011de8ce73](https://github.com/riponcm/projectmem) | none | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| [projectmem-78e4182e80](https://github.com/riponcm/projectmem) | broad | 3 / 0 | 3 / 0 | 3 / 0 | 3 / 0 | 3 / 0 | 3 / 0 | 3 / 0 |
| [routstr-core-0d0c630454](https://github.com/Routstr/routstr-core) | broad | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| [routstr-core-87f48e5f6d](https://github.com/Routstr/routstr-core) | broad | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| [mcp-server-synology-a51d8f22e6](https://github.com/atom2ueki/mcp-server-synology) | category | 3 / 2 | 3 / 1 | 3 / 3 | 3 / 0 | 3 / 2 | 3 / 0 | 3 / 3 |
| [routstr-core-541df73727](https://github.com/Routstr/routstr-core) | category | 2 / 0 | 2 / 0 | 0 / 0 | 1 / 0 | 2 / 0 | 0 / 0 | 3 / 0 |
| [token-savior-f2094e78ec](https://github.com/Mibayy/token-savior) | broad | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |

## Later-fixed bugs found by the agents

Bugs that were already present in a task's snapshot and that the maintainers fixed after the task's fix commit. The agents found them while looking for something else.

| Task | Maintainers' commit | Found by |
|---|---|---|
| canvas-mcp-3483e5b5ef | `e9456c6` docs: correct model-facing tool, skill and guidance text (prompt audit 2026-09-23) (#411) | baseline, verify, edge-case, BMAD, region, diagnosing |
| canvas-mcp-e6b534faa7 | `207f1fb` fix(security): scope file transfer credentials to Canvas origin | baseline, verify, edge-case, BMAD, region, diagnosing, systematic |
| canvas-mcp-e6b534faa7 | `895a9cd` fix(security): stop path delimiters from retargeting self-scoped routes | baseline, region |
| freecad-ai-9b15907482 | `d259e88` fix(mcp): run tool handlers off the GUI thread; fail pending requests on EOF | baseline, verify, BMAD, region, diagnosing, systematic |
| freecad-ai-fcc8a48e46 | `d259e88` fix(mcp): run tool handlers off the GUI thread; fail pending requests on EOF | baseline, verify, edge-case, BMAD, region, systematic |
| inspect-robots-1927ac549d | `888b8df` fix(eval): surface critical sink failures; restore the transcript latch (#543) | baseline, verify, edge-case, BMAD, region |
| inspect-robots-1927ac549d | `8ab9302` fix(logging): support NumPy floating scalar types in JsonLogSink _sanitize | baseline, verify, edge-case, BMAD, region, diagnosing, systematic |
| inspect-robots-1927ac549d | `b1860c1` fix(logging): normalize NumPy integer and Boolean scalars in JSON logs (#504) | baseline, verify, edge-case, BMAD, region, diagnosing, systematic |
| mcp-server-synology-a51d8f22e6 | `6eb3bd3` Fix Windows ACL audit rejecting the README's own lockdown | baseline, verify, BMAD, region, diagnosing |
| openaugi-a23578562f | `44f619f` fix(vault): [[note#heading]] and [[note#^block]] link to the note | baseline, BMAD, diagnosing |
| projectmem-78e4182e80 | `bbe62a8` fix(mcp): precheck judges the project, not the server's directory | baseline, verify, edge-case, BMAD, region, diagnosing, systematic |
| routstr-core-541df73727 | `d707c98` fix: publish recorded analytics across collector interruptions | baseline, verify, BMAD, region, systematic |
