# Panes and the fold

- Treat edge padding and interior obstructions separately. Verify what the pinned engine supplies through `MediaQuery.displayFeaturesOf`. For missing geometry, inspect the target SDK’s reserved-region APIs before considering a native bridge. Map view coordinates into local bounds, reject stale geometry after a resize and clear exclusions when the region disappears.
- Place dependently arranged panes on opposite sides of a reported fold only if both remain usable. Otherwise use a single usable region with reachable scrolling and the same actions. Recheck the pane against the actual toolbar, keyboard and safe area. Where reserved-region geometry is unavailable, use the normal adaptive layout and reported insets. Keep native fold avoidance unverified until it is observed on the target.
- Keep critical text and controls clear of the reported fold and the inner camera while it is active.
