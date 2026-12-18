# Air Ink

**Draw in the air with your finger.** Air Ink tracks your hands live through your phone or computer camera and turns your fingertip into a brush. A cinematic tracking display locks onto your hands, and you can paint glowing lines, patterned shapes and particle trails over the live video, then record it.

**Live app:** [ordinarypeople1018-sketch.github.io/air-ink](https://ordinarypeople1018-sketch.github.io/air-ink/)

> Everything runs on your device. Your camera video is never uploaded, and recordings and photos save only to your own phone or computer.

---

## Features

### Live hand tracking
- Tracks **both hands** at once, in real time, with smoothing so your lines stay steady
- Works with the front (selfie) and back camera, and you can switch between them
- Optional hand skeleton overlay

### Tracking display (HUD)
- Lock-on boxes with corner brackets that follow your hand and fingertips
- Animated dashed links between tracked points, guide lines and a scan sweep
- Pixel glitch blocks when your hand moves fast
- **Four themes:** Sci-fi blue, Red target (crosshairs and "LOCKED"), Matrix green (falling characters) and Minimal

### Drawing modes
| Mode | What it does |
| --- | --- |
| **Line** | Draws a stroke wherever your index finger goes |
| **Fill** | Draws a shape; lift your finger and it closes and fills |
| **Hand shape** | Pinch both hands shut to make a glowing string, then open your thumbs and index fingers to stretch it into a window. Stretch it past half the screen and the effect fills the whole screen; pinch both hands shut again to close it. Under **More**, switch corners to **Every finger** to use each raised fingertip, so you can make squares, triangles, arrows or stars, and turn on **3D cube** for depth. Tap **Stamp** to keep it |

### Brushes
- **Pattern fills:** Holographic rainbow, blue diagonal Hatch and red Halftone dots, pinned to the shape so they move with your hands
- **Glow brushes:** Neon, Rainbow, Sparkle, Light trail and Solid
- **See-through shapes:** with the camera on, every shape shows you through it, styled by the brush: rainbow colours, holographic shimmer, hatch lines, halftone dots, or a tint in your chosen colour. The Dot lens brush turns what is behind the shape into glowing halftone dots. Heat, Negative and Blue tone recolour you like a heat map, a photo negative or a blue filter, and with two hands the window splits corner to corner into two looks. Each time you open the string, these three take turns. Shapes stay live while you move, and a hidden face stays hidden inside them
- **Particle trails:** Fire, Lightning, Smoke and Embers that glow, fade and throw particles from your fingertip
- Eight colours and an adjustable brush size

### Gesture shortcuts
Control the app without touching the screen. A small guide on the left of the screen shows these while the camera is on, and a ring fills up before a held gesture takes effect.

| Gesture | Action |
| --- | --- |
| Index finger up | Draw |
| Pinch, or any other hand pose | Pen up |
| Hold two fingers up (✌️) | Next brush |
| Quick pinch (🤏) | Next colour |
| Hold a fist (✊) | Undo |
| Hold an open hand still for 2 seconds (✋) | Clear all (Undo brings it back) |
| Pinch near your other hand, pull back and let go (🏹) | Shoot a glowing arrow, like a bow |

Shortcuts can be turned off under **More**.

### Voice commands

Tap the 🎤 button at the top, then say what you want. Air Ink keeps listening until you tap it again.

| Say | What happens |
|---|---|
| A brush: *fire*, *lightning*, *smoke*, *embers*, *sparkle*, *neon*, *rainbow*, *holo*, *hatch*, *halftone*, *dots*, *heat*, *negative*, *blue tone*, *light trail*, *solid* | Switches to that brush |
| A colour: *pink*, *blue*, *cyan*, *green*, *yellow*, *purple*, *orange*, *white* | Changes the colour |
| *line*, *fill*, *hand shape* | Changes the drawing mode |
| *undo*, *clear*, *stamp*, *photo*, *record*, *stop* | Does that action |
| *flip camera*, *cube*, *flat* | Switches camera, or turns the 3D cube on or off |

Voice commands work in Chrome and need an internet connection.

### Face effects
Found under **More**. The face is tracked live and the effect follows it.
- **Blur:** softly blurs the face
- **Mosaic:** pixelates the face
- **Redact:** blurs the face and adds scan lines, a glitch bar and an "IDENTITY HIDDEN" tag
- **Shades:** glowing sunglasses that stick to your face
- **Visor:** a sci-fi scanning visor across your eyes

### Record and share
- **Record** up to 60 seconds of video with the drawing, effects and tracking display included (MP4 where the browser supports it, otherwise WebM)
- **Photo** saves a still image of the current frame
- **Undo** and **Clear** buttons, plus a button to hide the controls for a clean recording

---

## How to use

1. Open the [live app](https://ordinarypeople1018-sketch.github.io/air-ink/) in Chrome (Android) or any modern browser.
2. Tap **Start camera** and allow camera access when your browser asks.
3. The camera opens right away. Hand tracking loads in the background, and a small bar shows its progress. The first load downloads about 17 MB, and later visits start quickly because the browser keeps a copy.
4. Hold up your hand:
   - **Line** or **Fill:** raise your index finger to draw, and pinch or open your hand to lift the pen.
   - **Hand shape:** show both hands and spread your thumbs and index fingers, then tap **Stamp** to keep the shape.
5. Pick brushes and colours in the bottom panel. Face effects, display themes and gesture settings are under **More**.
6. Tap **Record** to capture a video, or **Photo** for a picture.

**No camera?** Tap **Draw with touch instead** on the start screen to draw with your finger on the screen.

### If the camera does not start
- Tap the icon to the left of the web address, open **Permissions**, set **Camera** to **Allow**, then tap **Try again**.
- Close any other app, or other Air Ink tab, that is using the camera. Air Ink lets go of the camera when you switch away from it, and reconnects by itself if the picture stops.
- If you opened the link inside another app, open it in Chrome instead.

---

## Privacy

- All hand and face tracking runs **inside your browser, on your device**.
- The camera video is **never uploaded** to any server.
- Voice commands are off until you tap the mic. While they are on, Chrome sends what you say to Google's speech service to turn it into words.
- Recordings and photos save only to your device.
- There are no accounts, no analytics and no ads. The page only downloads its own files, the tracking models and its fonts (Google Fonts).

---

## Built with

- **HTML, CSS and JavaScript** in one page (`index.html`), with no build step
- **[MediaPipe Tasks Vision](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker)** by Google: the Hand Landmarker model for hand tracking and the Face Detector model for face effects, running on WebAssembly with GPU acceleration where available
- **Canvas 2D** for the drawing, particles, patterns and tracking display
- **MediaRecorder** for video recording
- **GitHub Pages** for hosting

### Project layout
```
index.html        The whole app
mp/0.10.14/       MediaPipe library, WebAssembly files and the hand and face models
README.md         This file
```

The `mp/` folder holds Google's MediaPipe Tasks Vision 0.10.14 library, its WebAssembly files and the hand landmarker and face detector models, copied unchanged under the Apache License 2.0. They load from the same site as the page, and if they can't load, the page falls back to the public CDN copies.

### Run it yourself
The camera only works on a secure (https) address or on `localhost`. To run Air Ink on your own computer:

```bash
git clone https://github.com/ordinarypeople1018-sketch/air-ink.git
cd air-ink
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

---

## Browser support
Works best in recent Chrome on Android and desktop. It also runs in Edge, Firefox and Safari, though recording formats and speed vary by browser and device.
