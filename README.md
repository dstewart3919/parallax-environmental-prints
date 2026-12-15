# Parallax Environmental Prints

Live: https://dstewart3919.github.io/parallax-environmental-prints/

Draw boot prints, dog paw prints, tyre tracks and finger lines into sand, snow, mud or dirt, rendered in real time with parallax occlusion mapping on a single flat quad. It's a companion to the [Parallax texture generator](https://dstewart3919.github.io/parallax-texture-generator/).

Open `index.html` in a browser with WebGL 2. It's a single file that loads three.js r160 from jsDelivr, with no build step.

## Controls
- **Draw:** drag (mouse) or one finger (touch). Right-drag or two fingers orbit and zoom.
- **Surface:** sand, snow, mud, dirt. **Tool:** finger, boot, paw, tyre, smooth.
- **Walk a trail** lays down a path of prints with the current tool.
- Debug views: height, normals, ray cost. Sun direction and height sliders.

## How it works
- **Height field** = a tiling 2 m procedural base material (generated on the GPU) + a 1024² deformation map over the 4 m tray.
- **Stamping:** each stroke is a GPU pass that presses a signed-distance shape (boot sole with lugs, paw pads and claws, tyre chevrons, round finger groove) into the map, raises a capped rim of displaced material, and marks the pressed area.
- **Settling** per material: sand slumps to its angle of repose, dirt crumbles less steeply, mud oozes and fills deep prints with water, snow stays crisp.
- Build notes and next steps: [docs/NOTES.md](docs/NOTES.md).
- **Rendering:** the view ray marches in world space through the height field, refines the hit with a secant search, then marches toward the sun for a soft self-shadow. Depth-based tint (blue deep snow, damp sand, wet mud), sun colour by elevation, and dynamic resolution while moving.
