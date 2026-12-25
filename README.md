# Murghi Counter prototype

This mobile-friendly prototype has three modes:

- **Poultry gate:** detects the COCO model's `bird` class and counts a tracked crossing.
- **Student gate:** detects the `person` class and counts outward crossings. It does not identify faces or students.
- **Assembly estimate:** analyzes one live camera frame and counts detected `person` boxes. This is only a rough lower-bound estimate; a general-purpose object detector can miss many people in a dense assembly.

None of these modes has been validated for an official count. Compare results with a manual tally.

## Run on a phone

The browser only allows camera access on HTTPS websites or `localhost`. Opening `index.html` directly from a phone's file manager will usually not allow camera access.

1. Put these files on an HTTPS static host (for example, a GitHub Pages site or another host you control).
2. Open the HTTPS address in the phone's browser and allow camera access.
3. For either gate mode, keep the phone fixed, frame the passage, adjust the yellow line, and select the outward direction.
4. For an assembly estimate, mount the camera high and stable, frame the group, then press **Assembly ka estimate**.
5. Test against a manual tally before relying on any result.

The TensorFlow.js scripts and model are downloaded from public CDNs. Camera frames are processed in the browser and are not uploaded or saved by this page. Internet access is needed to load those scripts/model. Do not use the assembly estimate as official attendance; use only with school approval and follow the school's student privacy rules.

## Known limitations

- The general-purpose model labels objects as `bird` or `person`; it has not been trained or tested on this farm or school.
- A dense crowd can be substantially undercounted because people hide one another and the detector is not a crowd-counting model.
- Fast movement, poor light, camera shake, and overlapping objects can cause missed or repeated gate detections.
- Tracking is intentionally simple and needs calibration on real footage.
- Reset starts a new session count. There is no history or export yet.

Use a short test, compare with a human tally, and do not rely on the result for an official count until accuracy has been measured and accepted by the farm.
