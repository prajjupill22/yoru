# AGNES 2D AR

GitHub Pages-ready webcam + hand-tracking + procedural 2D character demo.

## Files
- `index.html`
- `assets/agnes.png`

## Deploy
Put `index.html` and `assets/` in the repository root and enable GitHub Pages.
Open the HTTPS Pages URL, allow camera permission, and press START CAMERA.

The camera starts before MediaPipe loads. If the vision CDN/model is unavailable, the camera and UI remain usable instead of freezing at a boot screen.

## Controls
- Point: Agnes follows the index finger.
- Pinch: grab/move Agnes.
- Palm: happy wave motion.
- Fist: alert/recoil.
- Peace: excited bounce.
- Index + middle together: Agnes climbs to the two-finger platform and sits there.

The supplied artwork is a single raster illustration, so this version uses procedural 2D animation (squash/stretch, bounce, lean, climb, sit, recoil, spin-like motion). True independent limb/eye animation would require layered artwork or a rigged 2D source.
