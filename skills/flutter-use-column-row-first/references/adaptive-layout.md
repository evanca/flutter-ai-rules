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

- Use closed outer portrait and fully open inner landscape as the default Duo design and review pair unless the project has chosen another orientation. Choose the composition from actual window constraints and available space. Also check inner portrait, book and tabletop poses, and Split View where supported. Honor a game's deliberate orientation lock and fill the available canvas in each supported pose.
- Apple moves toolbars, tab bars and navigation controls into a vertical side column on the outer display and on inner landscape, beside the status bar and camera. Only inner portrait keeps horizontal bars. Don't override the default bar placement. In Split View, account for controls on either outer edge.
- Flutter has no system side bars. A custom bottom nav bar stays at the bottom. On outer portrait and inner landscape, render the tab destinations as a vertical rail on the trailing hardware edge, inside the side column and clear of the status and camera column. Put Back/Close first, then the primary action, then the tab destinations. Keep the same destinations and selected index as the phone bar. Keep controls on the same hardware side in RTL. A two-pane Duo screen that kept the phone's bottom nav contradicted Apple's Mail and Notes figures.
- Place pane-specific controls above the pane they affect, as Mail keeps list controls above the leading pane.
- Use an even number of grid columns so content divides cleanly at the fold.
- Keep the same destinations, active item, editing state and pending work when opening, closing or folding. Prefer small adjustments to extreme changes. The outer display is a compact single pane. The inner display adds the next hierarchy level. Immersive, non-scrolling UI such as a calculator may use the full width. A compact view can show the selected detail alone. When the inner window has room, restore the list alongside the same detail. On return to compact width, preserve a way back to the same list position.
- Treat edge padding and interior obstructions separately. Verify what the pinned engine supplies through `MediaQuery.displayFeaturesOf`. For missing geometry, inspect the target SDK’s reserved-region APIs before considering a native bridge. Map view coordinates into local bounds, reject stale geometry after a resize and clear exclusions when the region disappears.
- The fold region is reserved only while the device is partially folded. Fully open, content may span the centre. Adapt pane widths and margins as the inner display folds. The inner camera region exists only while the camera is active. The outer camera is always present.
- Place dependently arranged panes on opposite sides of a reported fold only if both remain usable. Otherwise use a single usable region with reachable scrolling and the same actions. Recheck the pane against the actual toolbar, keyboard and safe area. Where reserved-region geometry is unavailable, use the normal adaptive layout and reported insets. Keep native fold avoidance unverified until it is observed on the target.

### Design in logical units

Design in Flutter logical units, not HIG points. On the iPhone Duo simulator Flutter reported the inner window as 951×669 and the outer as 466×678, with an 84 right inset for the camera and status column. Apple's illustrations correspond to 1314×924 points. Boards drawn at 1314 wide held about 1.4× more than the app could show, and a right pane drawn at 480 was 336. Draw boards at the size the engine reports and export at 3x. Compare one board with a real simulator screenshot at the same scale before asking for approval.

### Apple illustrations for Duo

Open and view all seven images at the start of every Duo layout task. If the Markdown preview does not show them, open the images in a browser. Keep the references available while working and view them again alongside the final frames before handoff.

**Outer display.** Check compact portrait reachability and asymmetric space for the camera and side controls.

![Apple’s closed iPhone Duo outer display in portrait](https://developer.apple.com/tutorials/images/com.apple.HIG/designing-for-iphone-hero-outside@2x.png)

**Inner display.** Check the fully open landscape layout and side control placement while retaining the same content and actions.

![Apple’s fully open iPhone Duo inner display in landscape](https://developer.apple.com/tutorials/images/com.apple.HIG/designing-for-iphone-hero-inside@2x.png)

**Device poses.** Check the same task as the available width and height change, including partial folds.

![Apple’s illustration of six iPhone Duo poses](https://developer.apple.com/tutorials/images/com.apple.HIG/designing-for-iphone-poses@2x.png)

**Mail.** On the closed display, check that the selected email can be read with its actions at the side. On the open display, check that the same email stays visible as the list expands beside it, and that the tab destinations sit in the side column.

![Apple Mail on the outer display with the selected email and side controls](https://developer.apple.com/tutorials/images/com.apple.HIG/designing-for-iphone-mail-compact@2x.png)

![Apple Mail on the inner display with list, detail and side controls](https://developer.apple.com/tutorials/images/com.apple.HIG/designing-for-iphone-mail-full@2x.png)

**Reserved regions.** Keep critical text and controls clear of the reported fold and the inner camera while it is active.

![Apple’s diagram of the inner camera and folding regions](https://developer.apple.com/tutorials/images/com.apple.HIG/designing-for-iphone-safe-area-inner-camera@2x.png)

**Notes.** Check that both panes adapt to the partial fold, or use one safe pane when both no longer fit.

![Apple Notes with a sidebar and detail across a partially folded inner display](https://developer.apple.com/tutorials/images/com.apple.HIG/designing-for-iphone-notes-sidebar-folded@2x.png)

## Exercise one mounted screen

1. Test just below, at and above each content breakpoint, including an inset that pushes the available width back below it. Also test a short window, split width, long labels and an open keyboard.
2. In a widget test set a known pixel ratio. Set `tester.view.physicalSize` to logical size multiplied by that ratio. Supply padding and keyboard insets in physical pixels. Restore overrides in teardown. Pump the app once, focus a field, enter a draft, select text and record the current route and side-effect counters.
3. Change the same view through compact → expanded → split → keyboard → compact. Pump intermediate frames and check for exceptions. Verify focus, selection, visible text, scroll anchor, reachability and hit testing. Assert no writes during resize and exactly one effect after one tap.
4. Inspect actual rendered frames for title and button alignment, clipping, obscured content, empty bands and subject cropping. On Duo, repeat on the installed build from closed outer portrait to open inner landscape and back, then check a partial fold and other supported poses. Verify native chrome, keyboard behavior and camera clearance against the illustrations above. Confirm the side column is present on outer portrait and inner landscape with the tab destinations in it, grids use an even number of columns and the board-versus-simulator scale check was done. Keep simulated renders separate from device evidence and identify any unverified poses.

## Source guides

- [Apple's iPhone Duo guidelines](https://developer.apple.com/design/human-interface-guidelines/designing-for-iphone-duo) cover side controls, continuity, reserved regions, grids and games.
- [Flutter's adaptive workflow](https://docs.flutter.dev/ui/adaptive-responsive/general) explains shared data, window and local measurements, and branching.
- [Google's animated Flutter layout codelab](https://codelabs.developers.google.com/codelabs/flutter-animated-responsive-layout#0): the rail replaces `NavigationBar` above 600 wide. The list and detail `Flexible` flex grows from 1:1 below 800 to 1:2 by 1200 and 1:3 from 1600. One `AnimationController` drives the bar, rail and list-detail transitions and starts at its endpoint, so launch doesn't animate.
- [flutter/demos `adaptive_scaffold.dart`](https://github.com/flutter/demos/blob/main/web_dashboard/lib/src/widgets/third_party/adaptive_scaffold.dart) feeds one destination list to a `BottomNavigationBar` below 640, a `NavigationRail` from 640 with the FAB in its `leading` slot, and a `Drawer` above 960. On the Duo, put the rail on the trailing edge.
