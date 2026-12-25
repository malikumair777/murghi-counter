# Murghi Counter prototype

This mobile-friendly prototype detects the COCO model's `bird` class and counts a detection when its tracked center crosses the configured line. It is an experiment, not a verified poultry counter; validate every session against a manual count.

## Run on a phone

The browser only allows camera access on HTTPS websites or `localhost`. Opening `index.html` directly from a phone's file manager will usually not allow camera access.

1. Put these files on an HTTPS static host (for example, a GitHub Pages site or another host you control).
2. Open the HTTPS address in the phone's browser and allow camera access.
3. Keep the phone fixed, frame the passage, adjust the yellow line, and select the outward direction.
4. Start the camera and test with a small group while comparing against a manual tally.

The TensorFlow.js scripts and model are downloaded from public CDNs. Camera frames are processed in the browser and are not uploaded or saved by this page. Internet access is needed to load those scripts/model.

## Known limitations

- The general-purpose model labels objects as `bird`; it has not been trained or tested on this farm's chickens.
- Similar-looking birds close together, fast movement, poor light, and camera shake can cause missed or repeated detections.
- Tracking is intentionally simple and needs calibration on real footage.
- Reset starts a new session count. There is no history or export yet.

Use a short test, compare with a human tally, and do not rely on the result for an official count until accuracy has been measured and accepted by the farm.
