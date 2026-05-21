# Responsive QA Checklist

## P0

- The target file exists and can be read.
- The report uses the user's prompt or explicit acceptance criteria as the evaluation baseline.
- Compact mobile, tablet, laptop, desktop, and wide desktop behavior are each checked or explicitly noted as unverified.
- Any blocking issue includes file-level evidence and a concrete fix recommendation.

## P1

- Interaction states are checked for the controls that matter on the screen.
- Copy, spacing, and hierarchy issues are prioritized by severity instead of dumped as a flat list.
- Assumptions are listed explicitly when the prompt is underspecified.

## P2

- The summary JSON is easy for another agent or CI task to parse.
- The report distinguishes findings from preferences.

