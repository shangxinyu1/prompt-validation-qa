# Example QA Report

## Scope

- Artifact: `index.html`
- Mode: `report-only`
- Focus: `responsive behavior`

## Acceptance criteria used

- Preserve the prompt's main claim and CTA.
- Avoid horizontal scrolling from mobile through wide desktop.
- Keep the primary action visible and usable on mobile.

## Summary

- Status: fail
- Score: 3/5

## Findings

### High

- The CTA row wraps into two uneven lines at narrow mobile widths, which weakens the primary action.

### Medium

- Secondary cards collapse without a clear reading order on tablet landscape.

## Responsive notes

- Mobile compact: CTA overflow observed.
- Tablet: card order needs a clearer grid.
- Desktop and wide: acceptable.

