---
name: verify-before-reporting
description: Use when reviewing, debugging or fixing code for bugs, and before reporting defects. Confirms each suspected bug against the code (and by running it when possible) before it goes into a report.
---

# Verify before reporting

For every suspected bug, before you put it in your report:

1. Re-read the exact lines, plus every caller you can find with a search, and confirm the faulty path is reachable.
2. Write down one concrete input or state that triggers it.
3. If the project has a test runner, write a throwaway test or script that reproduces it and run it. Then delete it.
4. Drop the finding if you cannot name a trigger or the code already handles it somewhere else.
5. Report confidence honestly: 0.9 or above only when you reproduced it.
