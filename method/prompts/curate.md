You are preparing one benchmark task from the history of this git repository. The current directory is a checkout of commit {{fix_sha}}.

Commit {{fix_sha}} (parent {{parent_sha}}) has this message:
---
{{subject}}

{{body}}
---
Production files it changed: {{src_files}}
Test files it changed: {{test_files}}

What happened later to the lines this fix touched (computed with reverse git blame up to the newest commit):
{{later}}

Inspect the commit and the code around it with git, for example `git show {{fix_sha}}`, `git show {{parent_sha}}:<path>`, `git log` and `git log {{fix_sha}}..HEAD -- <path>`. Do not modify any files.

The task will show an agent the code at {{parent_sha}} only, with no history, and ask it to find and fix the defect. A good task is a real, self-contained defect that the fix resolved for good.

1. is_real_bug: does this commit fix a real defect that already existed in production code at {{parent_sha}}? A real defect means incorrect behaviour, a crash, a security problem, a resource leak, data corruption and the like. Features, refactors, performance tweaks, test-only, documentation, build/CI, dependency and style changes do not count.
2. feature_or_external_change: true if the change mainly adds new behaviour or a new option, or adapts the code to something that changed outside it (a new version of a dependency, an external API or service, a new platform, a new requirement), even if the message calls it a fix.
3. self_contained: true if a careful reviewer could tell from the code, tests, documentation and comments at {{parent_sha}} alone that the behaviour is wrong, without knowing anything that happened later and without production data or external services.
4. fix_is_final: true if the fix resolved this defect for good. Look at the later history above and at later commits to the same code: a follow-up commit that fixes the same defect again, completes the fix, or reverts it makes this false. Later refactors or unrelated changes to the same lines do not.
5. Describe the defect as it existed at {{parent_sha}}:
   - bug_summary: precise ground truth for a grader. Say where it is (files, functions, approximate lines at the parent commit), what is wrong, under which inputs or conditions it shows, and what the correct behaviour is. 3-8 sentences.
   - symptom: how a user or a failing test would notice it, written as a bug report. Do NOT name files, functions or line numbers, and do not hint at the fix. 1-4 sentences.
   - hint_area: one short phrase naming the feature or behaviour the defect lives in, as a maintainer would say "have a look at how X works". Do NOT say what is wrong, and do not name functions or lines. Example: "how environment variables override the indexer limits".
   - hint_category: one short phrase naming only the general kind of defect, with nothing specific to this code. Example: "input validation" or "error handling for malformed responses".
   - locations: where the defect is at the parent commit.
   - category, difficulty (1 = obvious to a careful reviewer reading the code, 5 = very hard), detectable_by_reading (true if a careful reviewer could find it from the code alone, without running anything).
6. Give confidence (0-1) that this is a good task by all the points above, and a one-sentence reason.

Return only the structured result.
