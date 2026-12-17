# Air Ink

Draw in the air with your finger. Air Ink tracks your hand live on the camera and turns your fingertip into a brush.

- Index finger up: draw
- Pinch or open hand: pen up
- Hold an open hand still for 2 seconds: clear (Undo brings it back)
- Effects: neon, rainbow, sparkle, light trail, solid

Hand tracking runs in your browser with MediaPipe. The camera video never leaves your device.

## What's new in version 2

- Cinematic tracking HUD: lock-on boxes with corner brackets, live x/y readouts, dashed links between points
- Three modes: Line, Fill (lift your finger to close and fill the shape) and Hand shape (a live shape between your fingers, or between both hands; tap Stamp to keep it)
- Pattern styles: holographic rainbow, blue diagonal hatch, red halftone dots, plus neon, rainbow, sparkle, light trail and solid
- Two-hand tracking, video recording (up to 60 seconds) and photo capture

## What's new in version 3

- Particle trail brushes: Fire, Lightning, Smoke and Embers
- Gesture shortcuts, with a small legend on screen: hold two fingers up for the next brush, quick pinch for the next colour, hold a fist to undo, hold an open hand to clear
- Face effects (tap More): Blur, Mosaic and Redact hide your face; Shades and Visor stick to your face as you move
- Tracking display themes: Sci-fi blue, Red target, Matrix green and Minimal

## Tracking files

The `mp/` folder holds Google's MediaPipe Tasks Vision 0.10.14 library, its WebAssembly files and the hand landmarker and face detector models (Apache License 2.0), copied unchanged. They load from the same site as the page, and the phone keeps a saved copy after the first load, so later starts are quick. If they can't load, the page falls back to the public CDN copies.
