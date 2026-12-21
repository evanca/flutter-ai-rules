# Adaptive Flutter layouts

Use this workflow for a view that can resize while somebody is using it.

## Choose a layout from the space it receives

1. List the content, primary task, actions and navigation destinations. Keep a single source for the selected item, back behavior, drafts, scroll anchors, focus and in-flight work. Resize changes presentation. It must never submit a form, repeat a purchase, reload a route or advance a game.
2. Measure the live window with `MediaQuery.sizeOf(context)`. Measure a pane with `LayoutBuilder` inside the parent that allocates its space. Use logical pixels. Account for each inset once. A resized `Scaffold` body already excludes the keyboard. Consult `viewInsetsOf` above it if a keyboard should change the layout.
3. Derive a breakpoint from the minimum usable widths of both panes, the gap and any navigation rail. Check height independently with real titles, controls and wrapped content. For example, 264 + 16 + 340 needs 620 logical pixels **after** insets. A 640-wide window with 36 occupied at the side still needs one pane. Material’s 600 navigation example is a starting point for that component.
4. Choose the simplest arrangement that fits. Reflow or bound a reading column before adding a pane. A list and its detail can coexist at larger sizes. When collapsing, keep the active detail visible with a path back to the same list position. Keep navigation outside the content rearrangement.

## Review radii, padding, and sibling gaps

- Use the project's theme tokens for spacing and one radius per surface level. Use a shared gap between equivalent siblings, internal padding between a surface and its content, and outer spacing between groups. Check each separately so adjacent widgets do not silently double the intended gap.
- For nested rounded surfaces designed to follow the same curve, use `innerRadius = max(2, outerRadius - inset)` in logical pixels. Measure the inset from the visible outer frame edge to the visible inner edge. Transparent asset margins and shadows can make the painted edges differ from widget bounds. Independent controls can keep their own component shape tokens.
- Resolve system insets per edge, once. Derive nested corners from the actual painted inset after the layout settles. When a corner has different horizontal and vertical offsets, use per-axis radii if the design calls for an elliptical corner. If the surfaces no longer share a deliberate curve, use the appropriate surface token.
- For a theme with a 24-point outer radius and 8 points between painted edges, the inner radius is 16. With a 24-point outer radius and insets of 8 horizontally and 12 vertically, the matching corner uses `Radius.elliptical(16, 12)`. With a 12-point radius and a 12-point inset, the minimum gives a 2-point inner radius. These values illustrate the calculation. Use the actual theme values.
- At each layout breakpoint, test the resolved shape values and edge-to-edge gaps where widget geometry represents the painted frame. Use a rendered frame or golden for clipped surfaces and assets with transparent margins. Check both asymmetric inset directions, larger text, keyboard, and compact/expanded layouts for crowded corners, touching siblings, doubled gaps and controls that remain reachable.

## Preserve continuity

- Keep controllers and state above the switch. For a row that becomes a column, prefer one `Flex` with a changing axis and stable keyed siblings. Moving a local key under a different parent can still destroy its state. Keep only one live editor and one active input target.
- For adaptive navigation, feed the same destination data and selected index to the bar and rail. If motion clarifies the change, drive complementary size and opacity from a single reversible controller. Start at the correct endpoint, react only when the mode changes and dispose the controller. Check reversals mid-transition for duplicated taps, overflow and lost focus.
- For continuous resizing, let constraints move the boundary directly. Keep text and controls readable while changing image crop, available lines or pane proportions. Preserve the subject and avoid stretching an entire interface to fill the window.

## iPhone Duo and foldable windows

For the iPhone Duo (side column, trailing rail, fold, Apple illustrations), use the [flutter-for-iphone-duo](../../flutter-for-iphone-duo/SKILL.md) skill.

## Exercise one mounted screen

1. Test just below, at and above each content breakpoint, including an inset that pushes the available width back below it. Also test a short window, split width, long labels and an open keyboard.
2. In a widget test set a known pixel ratio. Set `tester.view.physicalSize` to logical size multiplied by that ratio. Supply padding and keyboard insets in physical pixels. Restore overrides in teardown. Pump the app once, focus a field, enter a draft, select text and record the current route and side-effect counters.
3. Change the same view through compact → expanded → split → keyboard → compact. Pump intermediate frames and check for exceptions. Verify focus, selection, visible text, scroll anchor, reachability and hit testing. Assert no writes during resize and exactly one effect after one tap.
4. Inspect actual rendered frames for title and button alignment, clipping, obscured content, empty bands and subject cropping. Keep simulated renders separate from device evidence and identify any unverified poses. For the iPhone Duo, follow the [flutter-for-iphone-duo](../../flutter-for-iphone-duo/SKILL.md) checklist.

## Source guides

- [Flutter’s adaptive workflow](https://docs.flutter.dev/ui/adaptive-responsive/general) explains shared data, window and local measurements, and branching.
- [Google’s animated Flutter layout codelab](https://codelabs.developers.google.com/codelabs/flutter-animated-responsive-layout#0): the rail replaces `NavigationBar` above 600 wide. The list and detail `Flexible` flex grows from 1:1 below 800 to 1:2 by 1200 and 1:3 from 1600. One `AnimationController` drives the bar, rail and list-detail transitions and starts at its endpoint, so launch doesn't animate.
- [flutter/demos `adaptive_scaffold.dart`](https://github.com/flutter/demos/blob/main/web_dashboard/lib/src/widgets/third_party/adaptive_scaffold.dart) feeds one destination list to a `BottomNavigationBar` below 640, a `NavigationRail` from 640 with the FAB in its `leading` slot, and a `Drawer` above 960.
