# Sources

## Apple

- [Designing for iPhone Duo](https://developer.apple.com/design/human-interface-guidelines/designing-for-iphone-duo): HIG for side controls, continuity, reserved regions, grids and games. Source of the illustrations.
- [Preparing your app for iPhone Duo](https://developer.apple.com/documentation/technologyoverviews/preparing-your-app-for-iphone-duo): resizing for inner and outer displays, folding-display layout and vertical bars.
- [`ReservedRegion` (SwiftUI)](https://developer.apple.com/documentation/swiftui/reservedregion) and [`UIView.ReservedRegion`](https://developer.apple.com/documentation/uikit/uiview/reservedregion): native description of the regions another entity reserves, such as the fold and camera.
- [`ArrangementView`](https://developer.apple.com/documentation/swiftui/arrangementview) and [`UIArrangementViewController`](https://developer.apple.com/documentation/uikit/uiarrangementviewcontroller): Apple's primary and secondary layout by size class, orientation and reserved regions. A model for the pane logic.
- [`ToolbarItemVisibilityPriority`](https://developer.apple.com/documentation/swiftui/toolbaritemvisibilitypriority): how toolbar items are prioritised when the bar moves to the side column.
- [Apple Design Resources](https://developer.apple.com/design/resources/): device templates and bezels.
- [App Store Connect screenshot specifications](https://developer.apple.com/help/app-store-connect/reference/screenshot-specifications/): required sizes for store screenshots.

## Flutter and Google

- [Flutter: adaptive and responsive design](https://docs.flutter.dev/ui/adaptive-responsive/general): shared data, window and local measurements, and branching.
- [Flutter: large screens](https://docs.flutter.dev/ui/adaptive-responsive/large-screens): foldables, multi-window and input on large screens.
- [Flutter: SafeArea and MediaQuery](https://docs.flutter.dev/ui/adaptive-responsive/safearea-mediaquery): insets and window size.
- [`MediaQuery.displayFeaturesOf`](https://api.flutter.dev/flutter/widgets/MediaQuery/displayFeaturesOf.html) and [`DisplayFeature`](https://api.flutter.dev/flutter/dart-ui/DisplayFeature-class.html): the fold and cutout geometry the engine reports.
- [Google's animated Flutter layout codelab](https://codelabs.developers.google.com/codelabs/flutter-animated-responsive-layout): the rail replaces `NavigationBar` above 600 wide. The list and detail `Flexible` flex grows from 1:1 below 800 to 1:2 by 1200 and 1:3 from 1600. One `AnimationController` drives the bar, rail and list-detail transitions and starts at its endpoint, so launch doesn't animate.
- [flutter/demos `adaptive_scaffold.dart`](https://github.com/flutter/demos/blob/main/web_dashboard/lib/src/widgets/third_party/adaptive_scaffold.dart): one destination list feeds a `BottomNavigationBar` below 640, a `NavigationRail` from 640 with the FAB in its `leading` slot, and a `Drawer` above 960. On the Duo, put the rail on the trailing edge.
