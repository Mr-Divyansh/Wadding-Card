# Wadding-Card Quality Audit

Audit date: 2026-12-17  
Base branch: `main`  
Audit branch: `fix/audit-followup-2026-12-17`

## Scope inspected

This repository is a single-page Framer export served from `index.htm`. The page contains the invitation/details section, six event entries, photo gallery, location/map section, countdown, and WhatsApp RSVP component. The repository also contains the exported Framer runtime modules, fonts, images, and icons.

## Confirmed fixes now present on main

The first set of fixes was merged through PR #6:
1. **Responsive viewport** — the fixed `width=430` viewport was replaced with `width=device-width, initial-scale=1`.
2. **Event weekday** — all six instances of `29th Aug 2026, Friday` were corrected to `29th Aug 2026, Saturday`. 29 August 2026 is a Saturday.
3. **Expired countdown state** — expired countdowns now show `The celebration date has passed` rather than an all-zero timer.
4. **RSVP accessibility** — the name and guest-count controls have accessible names; the event picker has listbox/option semantics, selected-state information, and Enter/Space keyboard selection.

## Follow-up fix in this branch

- Corrected the accessibility attribute keys in the generated Framer runtime bundle to valid JavaScript string property names. The previous version used invalid template-literal property keys, which caused a syntax parse error. The updated bundle passes a syntax-only parse check after static module imports/exports are stripped.

## Static checks performed

- Inspected the full repository tree and main HTML export.
- Verified all 36 unique local asset references used by the HTML resolve to paths present in the repository.
- Verified all 39 image elements include an `alt` attribute (including intentionally empty alt text for decorative imagery).
- Inspected the custom countdown and RSVP component implementations in the bundled Framer runtime.
- Confirmed the final edited JavaScript bundle parses after removing static module import/export declarations for a syntax-only check.
- Confirmed this follow-up branch is based on the current `main` branch.

## Items requiring owner confirmation

- The six event entries display **29 August 2026**, while the countdown component targets **28 November 2026 at 16:04 UTC**. Both dates are in the past as of this audit. The countdown now displays an ended state, but the intended event date/time should be confirmed before changing the invitation content.
- The venue text says **Pune, Maharashtra**, while the map component is configured with the fixed coordinate pair **19.2183, 72.9781**. This pair was not changed because the correct venue coordinates must come from the owner.

## Validation limits / manual QA still needed

- No `package.json`, automated test runner, or project-specific test suite is present in this static export.
- A live interactive browser session was not available during this repository audit. Before merging, manually check the page at narrow mobile, tablet, and desktop widths; map recenter/copy controls; RSVP event selection by mouse and keyboard; the WhatsApp handoff; image loading; and motion/reduced-motion behavior.
- The live deployment URL could not be independently loaded by the available web viewer, so this audit does not claim a production-browser pass.

## Merge recommendation

Keep the follow-up pull request unmerged until the two owner-confirmation items above and the listed browser checks are reviewed. No production branch was modified by this follow-up.
