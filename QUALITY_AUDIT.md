# Wadding-Card Quality Audit

Audit date: 2026-12-17  
Base branch: `main`  
Audit branch: `fix/full-quality-audit-2026-12-17`

## Scope inspected

This repository is a single-page Framer export served from `index.htm`. The page contains the invitation/details section, six event entries, photo gallery, location/map section, countdown, and WhatsApp RSVP component. The repository also contains the exported Framer runtime modules, fonts, images, and icons.

## Confirmed fixes in this branch

1. **Responsive viewport** — replaced the fixed `width=430` viewport declaration with `width=device-width, initial-scale=1` so the browser can use the real device width and the exported responsive breakpoints can operate.
2. **Event weekday** — corrected all six displayed instances of `29th Aug 2026, Friday` to `29th Aug 2026, Saturday`. 29 August 2026 is a Saturday.
3. **Expired countdown state** — the countdown component previously converted an expired target date into four zero values. It now exposes a polite status message, `The celebration date has passed`, instead of showing a misleading all-zero timer.
4. **RSVP accessibility** — added accessible names to the name and guest-count controls; added listbox/option semantics, selected-state information, and Enter/Space keyboard selection to the event picker.

## Static checks performed

- Inspected the full repository tree and the main HTML export.
- Verified all 36 unique local asset references used by the HTML resolve to paths present in the repository.
- Verified all 39 image elements include an `alt` attribute (including intentionally empty alt text for decorative imagery).
- Inspected the custom countdown and RSVP component implementations in the bundled Framer runtime.
- Confirmed the edited JavaScript bundle parses after removing its static module import/export declarations for a syntax-only check.
- Confirmed the branch is based on the current `main` commit and contains only the intended HTML and runtime-bundle edits so far.

## Items requiring owner confirmation

- The six event entries display **29 August 2026**, while the countdown component targets **28 November 2026 at 16:04 UTC**. Both dates are in the past as of this audit. The countdown now displays an ended state, but the intended event date/time should be confirmed before changing the invitation content.
- The venue text says **Pune, Maharashtra**, while the map component is configured with the fixed coordinate pair **19.2183, 72.9781**. This pair was not changed because the correct venue coordinates must come from the owner.

## Validation limits / manual QA still needed

- No `package.json`, automated test runner, or project-specific test suite is present in this static export.
- A live interactive browser session was not available during this repository audit. Before merging, manually check the page at narrow mobile, tablet, and desktop widths; map recenter/copy controls; RSVP event selection by mouse and keyboard; the WhatsApp handoff; image loading; and motion/reduced-motion behavior.
- The live deployment URL could not be independently loaded by the available web viewer, so this audit does not claim a production-browser pass.

## Merge recommendation

Keep this pull request unmerged until the two owner-confirmation items above and the listed browser checks are reviewed. No production branch was modified.
