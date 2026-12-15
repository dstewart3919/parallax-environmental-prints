# Parallax Environmental Prints: how it's built

Live artifact: https://claude.ai/artifact/TiMLKXEYvYyuJe2gLNUdmC
Repo: https://github.com/dstewart3919/parallax-environmental-prints (`index.html`). Hosted at https://dstewart3919.github.io/parallax-environmental-prints/
Companion to the Parallax texture generator (https://dstewart3919.github.io/parallax-texture-generator/). It uses the same stack (three.js r160 from jsdelivr, a single HTML file) and the same look.

## Height field
- Total height = base material + deformation.
- Base material: a tiling 2 m patch generated on the GPU into 1024² half-float targets (albedo; height, roughness, sparkle) with mipmaps. Sand ripples, snow drifts, lumpy mud with pebbles, and crumbly dirt with clods and stones. Colours are authored in sRGB and stored linear.
- Deformation: a ping-pong 1024² RGBA half-float map over the 4 m tray (3.9 mm per texel).
  - r = height offset in metres
  - g = pressed/compacted mask (drives tint and roughness)
  - b = rim already raised (stops overlapping rims stacking)
  - a = water seeped in (mud)
- Coarse copy: a 4×4 box downsample to 256², used for cavity AO.

## Stamping (GPU pass, up to 16 stamps per pass)
- Each tool is a signed-distance shape with a depth profile: finger (round groove), boot (forefoot + arch + heel, chevron lugs), dog paw (pad, toes, claws), tyre (swept box, chevrons keyed to distance travelled), smooth.
- Press: `r = mix(r, min(r, -depth*profile), mask)`, so a press never lifts ground that's already deeper.
- Rim: a ring outside the outline, height = rimK × depth, with noise lumps and a forward kick-out for feet. It's suppressed where ground is already pressed and capped through channel b.
- Footprints alternate left/right with gauge, stride and toe-out. A stylus's pressure scales depth.

## Material behaviour
| | rim | edge | tread kept | settling |
|---|---|---|---|---|
| Sand | 0.4 | soft 4 mm | 25% | talus slump to about 34° for 2.5 s |
| Snow | 0.07 | crisp 1.2 mm | 90% | none (compacts; blue-grey, no sparkle) |
| Mud | 0.8 | 2.5 mm | 75% | yield-stress ooze for 7 s, water seeps into prints deeper than about 1 cm |
| Dirt | 0.5 | 3 mm | 60% | crumbles to about 45° for 1.6 s; lumpy rims and kicked-out clods |

## Rendering: parallax only
Decision (Dec 2026): parallax occlusion mapping is the only render path. The vertex-displacement and hybrid (coarse grid + parallax shell) paths were built, compared side by side and removed, because parallax looked far better.
- The tray is a flat 2-triangle quad. The view ray marches in world space from the top to the bottom of the height range. Step length is about one deformation texel or the pixel footprint, capped by max steps (default 64). Then 5 secant refinements.
- A heightfield soft shadow marches toward the sun. Normals come from central differences of base + deformation.
- Debug views: height, normals, and ray cost (blue to yellow to red at the cap).
- Depth tint: prints shade by depth (deepTint over deepScale): blue in deep snow, damp darker sand, wetter mud.
- Sun colour, intensity and sky tint follow sun elevation (warmer and dimmer when low).
- Dynamic resolution: pixel ratio drops (down to 50%) during continuous interaction if frames take over 26 ms, and snaps back to full for still frames. The camera is kept above the height slab.

## Not yet done (candidate next steps)
- Max-height hierarchy (maximum mipmaps) to skip empty space in the view and shadow rays.
- Scissor settling and stamp passes to a dirty rectangle, then raise the deformation map to 2048² on desktop.
- Mipmapped deformation map for filtered distant prints; LEAN/GGX specular anti-aliasing.
- Progressive jittered accumulation for anti-aliased still frames.
- A real water surface level in mud prints, with depth-based transmission.
