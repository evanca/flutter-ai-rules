---
name: flutter-for-iphone-duo
description: Use when building, reviewing or testing a Flutter app for the foldable iPhone Duo, including outer and inner display layout, the side column and trailing rail, the fold and reserved regions, Duo screenshots or simulator checks.
license: MIT
---

# Flutter for iPhone Duo

Adapt a Flutter app to the foldable iPhone Duo: a closed outer display, a fully open inner display and poses between. Share generic adaptive guidance with [flutter-use-column-row-first](../flutter-use-column-row-first/SKILL.md). This skill holds only what is specific to the Duo.

## Workflow

1. Open and view all seven [Apple illustrations](references/apple-illustrations.md) before working. Open them in a browser if Markdown does not display them. Review them again beside the resulting frames before handoff.
2. Choose the design and review pair, then the poses to check: [Displays and poses](references/displays-and-poses.md).
3. Place navigation in the side column, with tab destinations in a trailing rail: [Side column and trailing rail](references/side-column-and-rail.md).
4. Divide the content across panes and around the fold: [Panes and the fold](references/panes-and-fold.md).
5. Draw boards in logical units and run the scale check: [Logical units and the scale check](references/logical-units.md).
6. Keep state stable while the device opens, closes and folds: [Continuity](references/continuity.md).
7. Test and review the mounted screen: [Testing and review checklist](references/testing-and-review.md).
8. Cite and check against the [official sources](references/sources.md).

## Rules

- Use closed outer portrait and fully open inner landscape as the default pair unless the project has chosen another orientation.
- Don't override Apple's default bar placement. Flutter doesn't move a bottom bar to the side by itself, so render the side column yourself and swap the bottom bar for `NavigationRail` on the trailing edge.
- Keep the same destinations, selection, drafts and pending work across every pose.
- Treat verified device evidence and simulated renders as separate, and name any pose left unverified.
