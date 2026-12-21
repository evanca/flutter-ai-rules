# Logical units and the scale check

Design in Flutter logical units, not HIG points. On the iPhone Duo simulator Flutter reported the inner window as 951×669 and the outer as 466×678, with an 84 right inset for the camera and status column. Apple's illustrations correspond to 1314×924 points. Boards drawn at 1314 wide held about 1.4× more than the app could show, and a right pane drawn at 480 was 336. Draw boards at the size the engine reports and export at 3x. Compare one board with a real simulator screenshot at the same scale before asking for approval.
