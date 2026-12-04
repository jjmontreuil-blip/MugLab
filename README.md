# MugLab — Prototype 01

A self-contained browser-based 3D facial reference tool. No build step, external libraries, model downloads, accounts or network requests.

## Run
Open `index.html` in a browser that permits local HTML/JavaScript, or publish it as a static website (e.g. GitHub Pages). For iPad, a hosted HTTPS page is recommended; the Files app's preview may not execute JavaScript.

## Controls
- Drag to orbit; scroll/pinch to zoom; shift-drag/two-finger drag to pan.
- Choose Whole, Upper, Lower, Right, Left or a quadrant, then select an expression and adjust intensity. Left/right are the character's own.
- Changing intensity on mixed selected regions preserves their individual presets. Choosing a new preset replaces them. The jaw is shared; region recipes blend across the center.
- Set eye direction, key-light azimuth/elevation and ambient fill. Use view and material presets. Export the current viewport as PNG.
- Saved expressions (including gaze) are stored locally in the browser when permitted, otherwise retained for that session.

## Implementation and limitations
The head is a procedural 3D surface with separately generated eyelid/eye, brow, lip, teeth and ear meshes, not a sculpted JMinim model or production facial rig. The mouth is an approximate curved surface rather than a fully modeled oral cavity. No GLB/VRM import or character editor yet. The current renderer uses native WebGL where available and a depth-buffered JavaScript/Canvas fallback elsewhere. The fallback is lower-resolution and may be slower on mobile. Native WebGL and physical iPad testing remain outstanding; Chromium software-rendering controls have been tested.

The expression library is defined in `presets` and the model in `makeHead()` in the single HTML file. Future versions can replace the procedural model with a custom sculpted head and facial blend shapes.
