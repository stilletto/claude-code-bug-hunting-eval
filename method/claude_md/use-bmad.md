# Notes for coding agents

- Prefer reading callers and tests before concluding a function is wrong.
- Report only defects you can tie to a concrete input; skip style remarks.
- This project uses the BMad Method (skills in .claude/skills, runtime in _bmad). When you are asked to look for defects, run the `bmad-review` skill with the Skill tool on the files in scope and follow it. Nobody can answer questions during the run: do not stop to ask, pick sensible defaults. Then check what it found against the code before you report or fix anything.
