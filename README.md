# Realistic Nouka Game — রিয়েলিস্টিক নৌকা 🚣

A realistic-looking browser 3D boat game on a golden-hour Bangladeshi river.
Row your wooden nouka (নৌকা) past kashful banks, palm trees and village houses,
touch 5 checkpoint buoys, and reach the ghat (ঘাট).

**Made by Kausar Mia** — Software / Web Developer.

> Honest scope: this is a realistic-*looking* browser game built with Three.js,
> not an AAA game. All code and assets are original and procedural — no copied
> prompts, models, textures or audio files.

## ▶ Play

**Live: https://realistic-nouka-game.vercel.app/**

Or open `index.html` in a browser. No build step — Three.js loads from a CDN.

## 🎮 Controls

| Control | Action |
|---|---|
| `W` / `▲` | Row forward (এগিয়ে যাও) |
| `S` / `▼` | Slow down / reverse (ধীরে / পেছনে) |
| `A` `D` / `◀` `▶` | Steer left / right (বাঁয়ে-ডানে) |
| Mouse drag | Look around (চারদিকে তাকাও) |
| Touch buttons | On-screen controls on mobile |

Goal: reach the ghat 900 m downriver. Touch the 5 orange checkpoint buoys on
the way for a perfect run. HUD shows speed, time, checkpoints and distance.

## ✨ Implemented techniques

- **PBR textures** — procedural canvas-generated wood, thatch, rusty tin, grass
  and mud textures used as `map` + `roughnessMap` + `bumpMap` on
  `MeshStandardMaterial`.
- **Volumetric light (feel)** — warm exponential fog matched to the horizon,
  additive sun sprite, faint light shafts at the banks, floating dust
  particles, procedural cloud bands in the sky shader plus soft cloud planes,
  and a CSS vignette + film-grain grade overlay.
- **Water reflection** — custom water shader: multi-octave procedural ripple
  normals (no chequered glitter), Fresnel reflection of a sunset sky gradient,
  an elongated sun-glitter path with fine sparkle, darker deep water away from
  the sun, foam lace at the banks and churn around the hull.
- **Procedural instancing** — hundreds of palm trees (alpha-cutout fronds,
  coconut clusters), leafy trees and ~1,500 kashful (কাশফুল) clumps on both
  banks via `InstancedMesh`; vertex-coloured banks blend sand/mud/grass and
  rise inland; procedurally placed village houses with varied walls,
  thatch/rusty-tin roofs, verandas and framed lit windows.
- **Boat detail** — planked hull with gunwale rim, ribs and upswept bow/stern,
  woven-bamboo ছই canopy with bamboo strips, caged glowing lantern, foam wake
  trail and oar/bow spray particles synced to the rowing stroke.
- **Game feel** — responsive acceleration/steering, speed-sensitive camera
  FOV, checkpoint chime + HUD flash, bank push-back collision, win screen
  with time and checkpoint count, restart.
- **Gerstner waves** — four Gerstner waves displace the water vertices in the
  shader; the same wave math runs on the CPU so the boat, buoys and sail boats
  bob on the actual waves.
- **Ambient audio** — WebAudio-generated river noise with slow swell, bird
  chirps and oar splashes. No external audio files. Toggle with the Sound button.
- ACES filmic tone mapping, soft shadows, sunset sky shader with sun disc,
  animated hooded boatman rowing, birds, distant sail boats, lantern glow.
- Performance: instancing everywhere, capped pixel ratio, and a
  High / Medium / Low quality toggle for modest PCs.

## 🛠 Tech

- [Three.js](https://threejs.org/) r160 via CDN import map
- Plain HTML/CSS/JavaScript — one `index.html`, no build tools
- Deployed as a static site

## 📄 License

Free to play and learn from. Credit appreciated — Kausar Mia.
