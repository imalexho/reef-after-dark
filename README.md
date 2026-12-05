# Reef After Dark

An interactive 3D tropical fish tank in a single HTML file. Sixty procedural sea
creatures swim through a caustic-lit reef tank you can keep in daylight or flip
to bioluminescent night mode. No images, models, fonts, or audio files — every
asset is generated in code at runtime (canvas textures, lathe/box/sphere
primitives, custom shaders).

## Run it

Open `FishTank.html` in Chrome or Safari — double-clicking the file works.
An internet connection is needed on first load to fetch Three.js r160 from
jsDelivr via an import map; everything else is inlined in the file.

## Controls

| Input | Action |
| --- | --- |
| Drag | Orbit the camera |
| Scroll | Zoom |
| Click | Select a fish or piece of decor |
| Delete / Backspace | Remove the selected creature or decor |
| F | Drop food flakes (edibility depends on time of day) |
| L | Toggle lights — 3-second day/night transition |

## What's inside

- **Creatures:** clownfish, chromis, blue/yellow tang, gramma, mandarin,
  parrotfish, seahorse, lionfish, moray, octopus, jellyfish, shrimp, hermit
  crabs, starfish — each with procedural bodies, undulation shaders, and
  species behavior (schools, patrols, chase branches for feeding).
- **Decor:** anemones, brain/branch coral, kelp, grass, rocks, sponges, a clam,
  a shipwreck, a cave, amphora, treasure chest, helmet shell.
- **Water & light:** displaced dune sand with procedural albedo/bump, animated
  caustics, god-ray shafts, light pools, UnrealBloom, and a full day/night lerp
  with a bioluminescent plankton shader at night.
- **Presentation:** room walls, cabinet stand, and a light hood with fixture
  spotlights so the tank sits in a space, not a void.

## Technical notes

- Three.js pinned to exactly **0.160.0** via jsDelivr import map; addons limited
  to OrbitControls, EffectComposer, RenderPass, UnrealBloomPass, OutputPass.
- Single self-contained file; pixel ratio capped at 2; `dt` clamped to 0.05 s;
  no vector allocations in the animation loop.
- All scene layout (decor placement, bubbles, settled flakes, creature
  floor-clamping) derives from the `floorY(x, z)` dune function, so substrate
  changes stay consistent everywhere.

## Repository notes

- The commit history was reconstructed from dated build snapshots taken during
  development; commit dates match the original snapshot timestamps. Intermediate
  one/two-line parameter variants from the tuning sessions were folded into the
  nearest milestone commit.
- `docs/` holds the two reference screenshots that drove the final fixes:
  - `reference-dune-sand.png` — the dune-like sand look to match.
  - `bug-fish-under-soil.png` — the reported bug where fish appeared to swim
    under the soil (root cause: the cabinet stand's top face sat inside the
    tank above the sand; fixed by moving the cabinet below the tank).