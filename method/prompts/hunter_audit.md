You are reviewing a snapshot of a software repository (the current directory) to find real bugs before it ships.

Scope: {{scope_text}}
{{hint_text}}

Focus on the code in scope, but read anything else in the repository you need for context: callers, tests, configuration, documentation.

What counts as a bug: code that behaves incorrectly. That includes wrong results, crashes or unhandled errors, mishandled edge cases, security problems, resource leaks, concurrency problems and broken API contracts.
What does not count: style, naming, missing documentation, micro-optimisations, and hypothetical issues with no plausible trigger.

{{work_text}}

Finish with a report in exactly this Markdown format. Put the most important finding first and list at most {{max_findings}} findings. False alarms count against you, so if nothing is solid, say that you found nothing you are confident about.

## Findings
### 1. <short title>
- Location: <path>:<start_line>-<end_line> (<function or class>)
- Severity: critical | high | medium | low
- Confidence: <0.0-1.0>
- What is wrong: <explanation>
- Trigger: <inputs or conditions that expose it>
- Suggested fix: <concrete change>
