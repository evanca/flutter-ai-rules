# Adaptive Flutter layouts

Use this workflow for a view that can resize while somebody is using it.

## Choose a layout from the space it receives

1. List the content, primary task, actions and navigation destinations. Keep a single source for the selected item, back behavior, drafts, scroll anchors, focus and in-flight work. Resize changes presentation. It must never submit a form, repeat a purchase, reload a route or advance a game.
2. Measure the live window with `MediaQuery.sizeOf(context)`. Measure a pane with `LayoutBuilder` inside the parent that allocates its space. Use logical pixels. Account for each inset once. A resized `Scaffold` body already excludes the keyboard. Consult `viewInsetsOf` above it if a keyboard should change the layout.
3. Derive a breakpoint from the minimum usable widths of both panes, the gap and any navigation rail. Check height independently with real titles, controls and wrapped content. For example, 264 + 16 + 340 needs 620 logical pixels **after** insets. A 640-wide window with 36 occupied at the side still needs one pane. Material’s 600 navigation example is a starting point for that component.
4. Choose the simplest arrangement that fits. Reflow or bound a reading column before adding a pane. A list and its detail can coexist at larger sizes. When collapsing, keep the active detail visible with a path back to the same list position. Keep navigation outside the content rearrangement.

## Preserve continuity

- Keep controllers and state above the switch. For a row that becomes a column, prefer one `Flex` with a changing axis and stable keyed siblings. Moving a local key under a different parent can still destroy its state. Keep only one live editor and one active input target.
- For adaptive navigation, feed the same destination data and selected index to the bar and rail. If motion clarifies the change, drive complementary size and opacity from a single reversible controller. Start at the correct endpoint, react only when the mode changes and dispose the controller. Check reversals mid-transition for duplicated taps, overflow and lost focus.
- For continuous resizing, let constraints move the boundary directly. Keep text and controls readable while changing image crop, available lines or pane proportions. Preserve the subject and avoid stretching an entire interface to fill the window.

## iPhone Duo and foldable windows

- Expect compact and regular layouts, intermediate widths, short windows and Split View. A game can retain its chosen orientation. Fill the changing canvas and keep its controls usable. Avoid model checks, fixed screen dimensions, assumed posture or a permanent center gap.
- Follow actual system placement. Side controls and the outer camera can consume one edge. The inner camera can become active. Check asymmetric margins on either side. Native bars may adapt automatically. Verify custom Flutter bars separately, including Back, Close, primary actions and overflow.
- Edge padding and interior obstructions are different inputs. Check what the pinned engine supplies through `MediaQuery.displayFeaturesOf`. Verify actual platform support. For missing geometry, inspect the target SDK’s reserved-region APIs before considering a native bridge. Map view coordinates into local bounds, discard stale geometry after a resize and clear exclusions on removal.
- Keep critical controls and text out of an active fold or camera region. Prefer placing dependent panes on opposite usable sides when they fit. Otherwise keep the task in a usable region with reachable scrolling. Preserve the ordinary layout when the obstruction disappears. Avoid shifting unrelated content with every hinge angle.

## Exercise one mounted screen

1. Test just below, at and above each content breakpoint, including an inset that pushes the available width back below it. Also test a short window, split width, long labels and an open keyboard.
2. In a widget test set a known pixel ratio. Set `tester.view.physicalSize` to logical size multiplied by that ratio. Supply padding and keyboard insets in physical pixels. Restore overrides in teardown. Pump the app once, focus a field, enter a draft, select text and record the current route and side-effect counters.
3. Change the same view through compact → expanded → split → keyboard → compact. Pump intermediate frames and check for exceptions. Verify focus, selection, visible text, scroll anchor, reachability and hit testing. Assert no writes during resize and exactly one effect after one tap.
4. Inspect actual rendered frames for title and button alignment, clipping, obscured content, empty bands and subject cropping. On Duo, repeat on the installed build across both displays and a partial fold. Verify native chrome and keyboard behavior. Keep simulated renders separate from device evidence and identify any unverified poses.

## Source guides

- [Apple’s iPhone Duo guidelines](https://developer.apple.com/design/human-interface-guidelines/designing-for-iphone-duo) cover continuity, reserved regions, games and side controls.
- [Flutter’s adaptive workflow](https://docs.flutter.dev/ui/adaptive-responsive/general) explains shared data, window and local measurements, and branching.
- [Google’s animated Flutter layout codelab](https://codelabs.developers.google.com/codelabs/flutter-animated-responsive-layout#0) demonstrates bar and rail transitions and list-detail composition.
