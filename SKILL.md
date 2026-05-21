---
name: prompt-validation-qa
description: Use this plugin when the user wants a reusable QA workflow that validates an existing Open Design artifact against explicit acceptance criteria, especially for responsive web outputs.
license: MIT
metadata:
  author: shangxinyu1
  version: "0.1.0"
---

# Prompt Validation QA

## Purpose

Use this plugin to review an existing artifact against the user's prompt, acceptance criteria, and responsive-web expectations. The workflow should produce a clear report first and only patch files when the user explicitly requests patching through the selected mode.

## Required workflow

1. Read the user's prompt, the selected artifact, and any supplied acceptance criteria before making judgments.
2. If the acceptance criteria or target file are missing, ask only the smallest set of questions needed to continue.
3. Commit to a short todo plan before editing or reporting.
4. Validate the artifact for:
   - prompt alignment
   - information hierarchy
   - responsive behavior across the requested breakpoints
   - interaction fidelity for any controls on the page
   - obvious accessibility and copy issues
5. Write a human-readable report to `qa-report.md`.
6. Write a machine-readable summary to `qa-summary.json` with pass/fail status, issue counts, and the highest-severity findings.
7. If `fix_mode` is `report-and-patch`, apply the smallest useful patch, then rerun the validation and update both reports.
8. Stop when the report is honest, specific, and grounded in the actual artifact.

## Review rules

- Do not invent acceptance criteria. If the prompt is vague, say what was assumed.
- Prefer evidence from the artifact over general taste opinions.
- For responsive web work, explicitly check compact mobile, tablet, laptop, desktop, and wide desktop behavior.
- When a value is unknown, use an honest placeholder or note instead of making up product claims.
- Keep fixes local and minimal. Do not redesign the whole artifact when a focused patch resolves the issue.

## Output contract

Always produce:

- `qa-report.md`
- `qa-summary.json`

When `fix_mode` is `report-and-patch`, also patch the target artifact in place and include a concise "what changed" section in `qa-report.md`.

## Suggested report shape

`qa-report.md` should include:

1. Target artifact and review scope
2. Acceptance criteria used
3. Pass/fail summary
4. Findings grouped by severity
5. Responsive notes by breakpoint family
6. Patch summary when applicable

`qa-summary.json` should include:

- `artifactPath`
- `mode`
- `status`
- `score`
- `issueCounts`
- `topFindings`
- `assumptions`

