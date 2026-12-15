---
name: edge-case-hunt
description: Use when looking for, debugging or fixing bugs in code. A systematic pass that compares what each function promises with what it does, then probes the input classes where implementations usually break.
---

# Edge-case hunt

Work through the code in scope function by function. Keep notes short; the goal is to find a real defect you can trigger, not to list worries.

## 1. Promise versus behaviour
For each function or class, write one line: what it promises (name, docstring, comments, type hints, the tests that exist, how callers use it). Then read the body and check that it keeps that promise on every path, including early returns, fallbacks and error handlers. A mismatch between the documented intent and the code is the most common real bug.

## 2. Probe the usual weak spots
For every input the function takes, ask which of these classes it could receive and whether the code handles them:

- **Missing or empty:** None, empty string, whitespace-only string, empty list or dict, zero.
- **Text:** case handling, non-ASCII and Unicode (case folding, normalisation, unusual whitespace), escaping and quoting, separators inside values.
- **Numbers:** float rounding and binary representation, integer division, negative values, NaN and infinity, very large values, units.
- **Time:** time zones and naive versus aware datetimes, local versus UTC, which file timestamp is read, DST and day boundaries.
- **Boundaries:** off-by-one, first and last element, limits and truncation, inclusive versus exclusive ranges.
- **Configuration:** precedence between arguments, environment variables, config files and defaults; values read once at import time.
- **State:** caches and memoisation keys, shared mutable defaults, state carried between calls, cleanup on error.
- **Errors and resources:** exceptions swallowed or converted wrongly, files and handles not closed, partial writes.
- **Paths and I/O:** relative versus absolute paths, user home, separators, encodings, missing files.
- **Security-relevant input:** untrusted text reaching regexes, HTML, shell commands, file paths or logs.

## 3. Confirm before you act
For each suspect, name one concrete input that triggers it. If the project has tests, write a small failing test that shows it, then fix the code and make the test pass. Drop suspects you cannot trigger.
