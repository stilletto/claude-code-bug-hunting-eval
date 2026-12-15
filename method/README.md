# Method

This page covers how the tasks were built, how the agents were run, and how the results were graded. The harness code is not part of this repository. What is published here is the configuration, the prompts and our two skills, and the final data is in [../results/](../results/).

## 1. Tasks

### Repositories

We searched GitHub for lesser-known Python projects that are actively developed with coding agents. The criteria:
- 40–1,500 stars;
- created in 2025–2026 and updated after November 1, 2026;
- not a fork.

Of 1,000 such repositories, 465 have commits with `Co-Authored-By: Claude`. We dropped projects whose tests need GPUs, FreeCAD, Home Assistant, databases or external services. We also skipped popular projects, because the model is more likely to have seen them in training.

Eight repositories contributed tasks:
- canvas-mcp
- freecad-ai
- inspect-robots
- openaugi
- token-savior
- projectmem
- routstr-core
- mcp-server-synology

### Building the task set

1. **Mining.** We took commits that look like bug fixes. A candidate changes 1–3 source files and adds tests, has a fix-like subject, and was made after July 1, 2026, the training cutoff of the model under test. We excluded fixes that were later reverted or reworked. We also excluded fixes less than 21 days older than the latest commit, and fixes whose files are longer than 1,200 lines.
2. **Verification in Docker.** The tests from the fix must fail on the parent commit and pass on the fix commit, in an offline container, as in SWE-bench. We dropped candidates whose tests fail only on importing names that did not exist before the fix.
3. **Curation.** Claude Code reads the fix and the surrounding code and history, then decides whether it is a real bug, rather than a feature or a behaviour change, and whether the bug is understandable without outside context. Tasks below 0.7 confidence were dropped. The curator also writes the bug category, hints at several levels of precision, and the symptom. Prompt: [prompts/curate.md](prompts/curate.md).
4. **Hint calibration.** Plain Claude Code was run twice at each hint level, from weakest to strongest. A task got the strongest level at which it still missed the bug every time. Tasks it found with no hint were dropped as too easy. This keeps every task in a range where an add-on has room to beat the baseline.

The funnel: 114 candidate fixes → 84 confirmed by tests → 46 passed curation (39 tasks plus a reserve of 7) → 23 not too easy → 19 in the comparison (4 were used to tune prompts in a pilot). We excluded one repository after the antivirus on the test machine flagged hand-built PDF and DOCX bytes in its test files.

### Hint levels

The hint is one line appended to the agent's prompt.

| Level | Text added to the prompt | Tasks |
|---|---|---|
| none | *(no hint)* | 4 |
| decoy | "A maintainer suspects at least one real defect in this code. They are not sure what kind; it may be related to one of: (…); (…); (…)." One category is correct, two are decoys. | 2 |
| broad | "…related to {broad category, e.g. *error handling*}." | 8 |
| category | "…related to {specific category written by the curator}." | 4 |
| area | "…in {code area written by the curator}." | 1 |

## 2. Agent runs

**Model.** Claude Opus 5.5 in Claude Code 2.1.335, `permissionMode: dontAsk`. Each run has a budget of $8 and 30 minutes.

**Isolation.** Each run gets a fresh Docker container with:
- the repository at the fix's parent commit;
- no git history;
- the project's dependencies installed.

The agent can run tests and install packages.

**Prompt.** [prompts/hunter_audit.md](prompts/hunter_audit.md). The agent is pointed at the files the fix changed. It is asked to find real bugs, fix the ones it is confident about, and finish with a report in a fixed format. False alarms count against it. The prompt is identical for every configuration.

**Configurations.** They differ only in add-ons:
- Skills are installed as a plugin.
- BMAD is installed into the project the way a user would install it.
- A line in CLAUDE.md asks the agent to invoke the skill when looking for defects: [claude_md/](claude_md/).

Without that line, a pilot run did not invoke `analyzing-by-region` at all. Full definitions: [experiment.toml](experiment.toml).

**Repeats.** 3 runs per task and configuration: 19 × 7 × 3 = 399 runs.

## 3. Grading

### Tests
- **Hidden tests.** The tests from the real fix, which the agent never saw, are run on the agent's edit.
- **Regressions.** The project's whole test suite is run with and without the agent's edit. An edit that makes a previously passing test fail counts as breaking something. routstr-core's suite does not finish in 15 minutes even on the original code, so this check is skipped there.

### Judge

The judge is a separate Claude Code instance (Opus 5.5, effort high). It runs in a git worktree at the fix commit, can read the whole history, and cannot change anything. Prompt: [prompts/judge.md](prompts/judge.md).

It sees:
- the real fix and the curator's description, marked as "verify yourself";
- the prompt the agents got;
- every report for the task, anonymised and shuffled, with each run's remaining diff;
- the list of commits made later to the same files.

It does **not** see configuration names, cost or time.

For each report it records:
- whether the target bug was found: yes, partial or no;
- whether the location, the root cause and the fix are right;
- how many other real findings and how many false findings there are;
- which other findings the maintainers fixed later, naming the commit. Only a commit that removes that exact defect counts, not one that merely touches the same code;
- the main outcome of the run, a verdict on the code change, and an overall 0–10 score.

Each task is graded twice with a different order of reports, and the grades are averaged.

### Metrics

- **Target bug found.** The judge answered "yes".
- **Known bug found.** The target bug, or at least one finding the maintainers fixed later.

  We added this metric because in 76–86% of runs the agent's main finding was a real bug other than the target. Counting only the target throws that work away. It also leaves the comparison lost in noise, because only 5–14% of runs find the target.

  Findings that the judge considers real but that nobody fixed are reported separately. They are either undiscovered bugs or judge mistakes.
- **Also reported:** false findings, harmful edits, broken tests, hidden-test pass rate, cost, time and skill invocation. Time, tokens and cost come from Claude Code's own events.

### Statistics

1. For each task, average the 3 repeats.
2. Subtract the baseline's average on the same task.
3. Get the 95% interval by bootstrapping over the 19 tasks.

The interval therefore reflects that tasks differ in difficulty, not only noise within a task. With 19 tasks the interval of a difference is about ±10–15 points wide.

## 4. Not included

- **The harness code and the repository snapshots.** Every task can be reproduced from `repo`, `fix_sha` and `parent_sha` in [../results/tasks.jsonl](../results/tasks.jsonl).
- **Full agent transcripts and the judge's reasoning.** They are large and contain other people's code. The final grade of every run is in [../results/runs.csv](../results/runs.csv).
- **Third-party skills.** They are linked at pinned commits in the [top-level README](../README.md#add-ons-tested).
