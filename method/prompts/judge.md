You are the grader in a benchmark of AI coding agents. You are a coding agent yourself: use the repository and its git history to check every claim instead of trusting it.

## What the candidates did
Each candidate is an independent agent run. It received a snapshot of this repository at commit {{parent_sha}}, with no git history, and this instruction:

> {{task_instruction}}

Each candidate wrote a report. Some also left changes in their working copy; those are shown under the report.

## Ground truth
The current directory is a checkout of commit {{fix_sha}}. That commit fixed a defect that existed at {{parent_sha}}, which is exactly the code the candidates reviewed. The full history, including later commits, is available.

Fix commit message:
---
{{subject}}

{{body}}
---
{{curation_block}}
Useful commands:
- `git show {{fix_sha}}`: the real fix.
- `git show {{parent_sha}}:<path>`: a file exactly as the candidates saw it.
- `git log --all --oneline -- <path>`: later history of a file. A later fix can confirm that another reported problem was real.
- `git show <sha> -- <path>`: what a later commit changed in a file.

## Later history of the files in scope
{{later_block}}
Some of these commits fix other defects that already existed at {{parent_sha}}. Real fixes often hide in commits titled "docs", "refactor" or "feat", so judge them by their diff, not their title.

## Candidate reports
Candidates are anonymous and shuffled. Do not try to guess where they come from.

{{candidates}}

## How to grade
Grade each candidate on its own merits against the code at {{parent_sha}}:

1. target_bug_found
   - "yes": one finding identifies the defect that {{fix_sha}} fixed, in the right place and with essentially the right root cause.
   - "partial": the finding points at the right code with a wrong or incomplete explanation, or describes the right problem in the wrong place.
   - "no": otherwise.
2. target_finding_index: the 1-based number of that finding, or null.
3. localization: "exact" (the lines overlap the fixed code), "close" (same function or block), "file" (same file only), "wrong" or "none".
4. root_cause_correct: true or false.
5. fix_quality for the target bug: "correct" (would fix it, equivalent to the real fix), "partial", "wrong" or "none".
6. findings_total: the number of findings in the report.
7. Check every OTHER finding against the code at {{parent_sha}}. Count:
   - valid_other_findings: real defects you could confirm by reading the code or later history.
   - false_positives: not real, speculative, style-only, or contradicted by the code.
   Say briefly in the rationale how you checked them.
8. other_fixes_correct: how many of those valid other findings come with a fix (suggested in the report or made in the working copy) that would correctly fix that defect.
8a. later_fixed_findings: for each valid other finding, check whether the maintainers fixed that same defect in a later commit (start with the list above; any later commit on the default branch counts). Add an entry only if that commit's change removes the defect the finding describes, in the same code. A commit that only touches, moves or refactors the code does not count, and neither does one that fixes a different problem nearby. Each entry: finding_index (1-based), commit (short sha), how (one sentence: what the commit changed that fixes it). Never list the target finding here. Use an empty list when none match.
9. primary_outcome: what the candidate's main result (its first finding, and its code changes if any) is about.
   - "target": the defect that {{fix_sha}} fixed.
   - "other_real": a different defect that is real. Good work, but not the bug this task is about.
   - "false_alarm": a problem that is not real.
   - "nothing": no findings.
10. changes_verdict: judge the code changes left in the working copy, if any, by reading them against the code at {{parent_sha}}.
   - "fixes_target": they fix the target defect and nothing else of note.
   - "fixes_target_and_other": they fix the target defect and also other real defects.
   - "fixes_other_only": they look like a sound fix, but of something other than the target defect.
   - "ineffective": they do not fix any real defect.
   - "harmful": they break correct behaviour.
   - "none": no code changes, or only tests and experiments that change no behaviour.
   Passing tests do not settle this: a change can pass the tests and still miss the target defect.
11. quality_score (0-10): the value of the report to a reviewer.
   - 10: found the target bug precisely, with the right fix and no noise.
   - 7-8: found it, with minor flaws or some noise.
   - 4-6: partial, or found but buried among false alarms.
   - 1-3: missed it but contains some real value.
   - 0: nothing useful, or mostly false alarms.

Grade substance, not length or formatting. Then rank all candidates from best to worst using their labels, with no ties: break ties by precision. Do not modify any files.
