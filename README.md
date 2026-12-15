# Neon City 🌃

**A rainy cyberpunk city that runs in your browser — built live by Claude (AI) in one hour.**

### ▶ [Fly through it](https://onlyblack2002.github.io/neon-city/)

![Hologram tower](media/preview_holo.jpg)
![Street level](media/preview_street.jpg)
![Aerial](media/preview_aerial.jpg)

## What's inside
- ~2,000 procedural skyscrapers, every window lit by a single shader (no textures), anti-aliased in the distance
- Rain, lightning with thunder, wet streets with **real mirror reflections** and puddles
- 1,400 street cars, 120 flying cars with light trails, an elevated monorail with a lit train
- Neon blade signs (English + Japanese), giant animated LED screens, sweeping searchlights, a rooftop hologram, glowing spires
- A river with mirror water and lit bridges, pedestrians with neon umbrellas, visible lightning bolts
- ~6,000 street lamps, rooftop AC units / water tanks / helipads, manhole steam, drones
- Cinematic multi-shot drone flight + free-fly mode, touch controls on phones
- **Sound is synthesised live** with WebAudio: rain, city hum, a slow synth score, thunder — no audio files
- Bloom, chromatic aberration, vignette and film grain
- One `index.html`, Three.js from a CDN, no build step

## Controls
| Key | Action |
|---|---|
| `C` / double-tap | cinematic ↔ free fly |
| `WASD` + mouse | fly (`Shift` boost, `Space`/`Ctrl` up/down) |
| `M` | sound on/off |
| `R` | rain on/off |
| `H` | hide UI |
| `P` | save a screenshot |

## The hour, commit by commit
The task was simply: *"build a 3D city in the browser, you have one hour"* — and to keep improving it for the whole hour.

| Time | What was added |
|---|---|
| 18:35 | Task given, timer starts |
| 18:41 | First playable city: buildings, lit windows, roads, traffic, drones, bloom, cinematic + free fly |
| 18:46 | Rain, lightning, wet streets, window anti-aliasing |
| 18:47 | Flying cars with light trails, neon signs, rooftop hologram |
| 18:50 | Real mirror reflections, cinematic colour grade, readable blade signs |
| 18:51 | Rooftop details, 6k street lamps, manhole steam |
| 18:52 | Live-synthesised sound, toggles, touch controls, FPS meter |
| 18:55 | Monorail + train, searchlights, giant LED screens, NaN-safe bloom |
| 18:55 | Multi-shot cinematic: street run → hologram orbit → skyline |
| 18:57 | Fixed "barcode" windows (float precision), README + screenshots |
| 18:58 | Storm clouds lit by the city, airliner, auto quality |
| 18:59 | 3 facade styles, traffic lights at 484 intersections, screenshot key |
| 18:59 | Headlight pools on wet asphalt, rain ripples in puddles |
| 19:00 | A river with mirror water, neon embankments and bridges |
| 19:00–19:15 | ⏸ session crashed — paused, time added back |
| 19:18 | Pedestrians with glowing umbrellas, TV flicker in windows |
| 19:19 | Visible lightning bolts, low mist, lighter mobile mode, link previews |
| 19:20 | Spires, signs across downtown, handheld drone shake |
| 19:21 | Free-fly collides with buildings |
| 19:24 | Final 45 s vertical flight recorded |

(See the git history for every step.)

## Run locally
```
python -m http.server
```
then open `http://localhost:8000`.

---
Made for **AI Tested** — an experiment in letting AI build things for $0.
