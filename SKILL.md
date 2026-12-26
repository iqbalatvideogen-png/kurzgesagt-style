---
name: kurzgesagt-style
description: "Produces flat vector science explainers in a Kurzgesagt-style look: saturated palettes, soft long gradients, rim highlights, simple cute original characters and dramatic jumps between cosmic and microscopic scales. Covers palette and shape language, character design, scale-jump camera moves, shot recipes, sound, dual 16:9/9:16 layout and a runnable Canvas2D scene template. Use when the user says \"Kurzgesagt-style\", \"like Kurzgesagt\", \"In a Nutshell style\", \"flat vector science video\", \"cute science animation\", \"zoom from the universe to an atom\", \"space and biology explainer with little creatures\" or wants an optimistic, colourful science essay for YouTube or Shorts."
---

# Kurzgesagt-Style Flat Science

Make colourful, optimistic science explainers in a flat vector look: bold shapes on deep gradient skies, rim-lit planets and cells, and small original creatures that let the viewer feel scale. The skill turns an approved script into a style bible, shot list and Canvas2D scenes that render deterministically in 16:9 and 9:16.

## When to use

- Big-picture science: space, biology, physics, deep time, the human body, climate, "what if" essays.
- Topics that benefit from scale jumps (galaxy to planet to cell to molecule) and from a friendly character standing in for the viewer.
- Channels that want a warm, hopeful tone with dense but clean visuals.

## When not to use

- Rigorous maths derivations: use `3blue1brown-style`.
- Photoreal or cinematic space: use `astrum-space-cinematic-style`.
- Anatomical accuracy for medical education: use `medical-3d-animation-style`.
- Machines and how-it-works hardware: use `branch-education-cutaway-style`.
- Paper-textured storybook look: use `ted-ed-paper-cutout-style`. Journalistic print look: `vox-style`.

## Inputs

Read `brief.md`, `script/script.md`, `voice/words.json` and `storyboard/shots.json` if they exist. If missing, ask once, in one message:

1. Topic and the single question the video answers.
2. Target length and aspects (16:9, 9:16 or both).
3. Mascot: none, reuse an existing one (path to its sheet) or design a new one.
4. Variation (see `## Variations`) or "default".
5. Any brand colours that must appear.

## Workflow

1. **Concept scan (10 min).** List every scale the script touches (e.g. galaxy, planet, city, person, cell, protein). Mark the 2–4 scale jumps that carry the story. Write them in `story/outline.md` under `## Scale ladder`. **Gate:** user approves the scale ladder and the one "wow" jump.
2. **Style frame.** Pick the variation and fill `templates/style-bible.md` into `scenes/style-bible.md`: 8–10 hex colours with roles, mascot sheet, type, line rules. Render one still per aspect from `templates/scene.html` adapted to the topic. **Gate:** user approves palette and mascot from the stills.
3. **Representative sample (10–20 s).** Build one sequence that contains a scale jump, a character beat and one label. Render with `deterministic-canvas-engine/scripts/render_scene.py` at 16:9 and 9:16. Put files in `review/samples/`. **Gate:** user approves motion, pacing and sound feel. Record in `brief.md` under `## Decisions`.
4. **Shot list.** Convert each script beat `[Bxx]` into shots in `storyboard/shots.json` using the recipes in `references/shot-recipes.md`. Average shot 3–5 s; never hold a static frame longer than 6 s without secondary motion.
5. **First full scene.** Build the opening 30–60 s (hook plus first scale jump). **Gate:** user approves before the remaining scenes are built.
6. **Full production.** Build the remaining scenes, one HTML file per sequence in `scenes/`. Export `events` for `sound-design-mix`. Run the quality checklist. Hand off to `video-assembly-render`.

## Style bible

### Palette (default "Deep-Space Candy")

| Role | Hex | Use |
| --- | --- | --- |
| Sky deep | `#0B1033` | Top/corner of space gradients |
| Sky mid | `#1E1F6B` | Main body of space gradient |
| Sky warm | `#47216F` | Bottom/far corner, keeps space from feeling cold |
| Hero warm | `#FF7A59` → `#FFC46B` | Planets, suns, hero objects (lit side) |
| Shadow tint | `#5B1F63` | Shadow side of warm objects; never pure black |
| Accent gold | `#FFD86B` | Rings, highlights, key word in a title |
| Accent pink | `#FF5DA2` | Nebula glow, danger, energy |
| Life teal | `#2EC4B6` / `#7AF0E0` | Mascot, cells, living things |
| Membrane mint | `#9FF5D5` | Outlines of cells, outer rims |
| Highlight cream | `#FFF1C9` | Rim highlights, stars |

Rules:
- Each frame uses one dominant hue family plus one complementary accent. Warm hero on cool ground, or cool hero on warm ground.
- Shadows are a darker, more saturated version of the hue, shifted 20–40° toward violet. Never grey, never black.
- Saturation 60–90 %. Value contrast between subject and ground at least 35 % (check in greyscale).
- Backgrounds are long linear or radial gradients spanning the whole frame, plus 1–2 huge soft radial glows at 10–20 % opacity.

### Shape language

- Build everything from circles, rounded rectangles and smooth Bézier blobs. Corner radius at least 12 % of the object's short side.
- No outlines on most shapes. Separate forms with value, not lines. Where an outline is needed (cells, membranes) make it a thick light rim (4–6 % of radius), not a dark stroke.
- Lighting is flat-with-a-trick: base fill, one offset "lit" shape (circle shifted 15 % toward the key light), and one thin rim arc (cream, 60–85 % opacity) spanning 90° on the key side. Optional cool bounce rim on the far side at 40 %.
- Long shadows: offset a copy of the silhouette 8–12 % down-right at 25 % opacity in the background's darkest tone.
- Detail density: 3 levels. Hero object has internal detail (bands, organelles). Mid objects have one detail. Background objects are flat silhouettes.

### Characters (original only)

- Design your own mascot. Never copy any channel's bird, dog or other character. The template's "Mote" (round teal probe-creature with an antenna bulb) is an example of an original design.
- Proportions: body is one simple shape; eyes are 18–22 % of body width, white ovals with dark pupils and one catch-light; tiny mouth; stub limbs as round-capped strokes.
- Acting: blink every 3–5 s (0.12 s closed), idle bob 8–12 px at 0.3 Hz, a 0.6 s anticipation before any big gesture, a back-out spring on entrances (overshoot about 10 %).
- Groups of characters (cells, people, robots) vary only in hue and accessory, never in construction.

### Type

- Bold geometric sans (Inter, Montserrat, Nunito, or system fallback) at 800 weight for titles, 600–700 for labels.
- Titles: 84–110 px in 16:9, 90–120 px in 9:16. Labels 40–48 px. One headline per scene, max 6 words.
- White text with a soft offset drop (3–4 px, 35 % navy), no outlines, no boxes. Key word in accent gold.
- Labels attach to objects with a 4 px white leader and an 8 px dot on the object.

### Camera and scale jumps

- Default motion: a slow push-in of 3–5 % per shot, eased in-out. Secondary motion everywhere (stars twinkling, particles drifting, characters bobbing).
- **Exponential zoom** for scale jumps: scale = exp(ln(Z) · e(u)) where Z is the total zoom (20–100×) and e is an ease-in-out. Linear zoom looks like it stalls at the end. Duration 2.5–4 s. Centre the target first (ease-out translation over the first 40 %), then let the scale run; the reverse, `exp(−ln(Z)·e(u))`, is the pull-out to a crowd (recipe 12).
- **Portal wipe**: as the zoom ends, a circle grows from the zoom point and contains the next scale, already moving. Circle radius eased over 1.2–1.8 s, a 10 px membrane-coloured rim fading out.
- Parallax: 3 depth layers moving at 0.2×, 0.5× and 1× of camera travel.
- Never cut hard between scales. Use zoom, portal or match-shape (a round planet becomes a round cell).

### Timing

- Hook frame in the first 2 s must already contain motion and the hero object.
- Shot length 3–5 s; scale jumps 3–4 s; label holds at least 1.5 s after fully drawn.
- Entrance easing: back-out spring 0.5–0.8 s; exits: ease-in 0.4 s. Text fades 0.5 s.
- Stagger groups of objects by 0.06–0.1 s each.

### Sound

- Bed: warm synth pads with slow chord changes, 70–95 BPM, ducked −9 dB under narration.
- Spot: soft pops on entrances, glassy chirps for the mascot, long airy whooshes on zooms (start 0.2 s before the move), bubble or membrane sounds on portals, gentle ticks on labels.
- Template events (`window.__scene.events`) list these cues for `sound-design-mix`.

### Dual aspect

- 16:9: subject at the right third, title and mascot on the left third.
- 9:16: stack vertically: title in the top 20 %, hero in the middle 50 %, caption and mascot in the lower band above y 1700.
- Re-compose; never crop the 16:9 frame. The template's `L` object shows one layout per aspect.

## Variations

1. **Deep-Space Candy** (default): navy-violet skies, coral and gold heroes, teal life.
2. **Bio-Lagoon**: teal and petrol grounds `#0A2F3A`→`#16707A`, mint rims `#9FF5D5`, pink and orange organelles `#FF7AA8` `#FFB347`. For cells, microbes, the body.
3. **Sunrise Earth**: peach-to-sky gradients `#FFB38A`→`#7FD1FF`, leaf greens `#3DBE7A`, warm clay `#D9774B`. For climate, ecology, history of life.
4. **Night Lab**: near-black indigo `#0E0B24`, electric cyan `#38E1FF`, magenta `#ED278F`, lemon `#F8FD55`. For physics, energy, technology risks.
5. **Pastel Primer**: low-contrast pastels `#FDE2E4` `#CDEAC0` `#C6DEF1` with ink `#2B2D42`. For kids' channels and calm Shorts.

## Demo

`examples/demo/` holds a finished 41.5 s silent film with burned-in captions: **you are mostly red blood cells**. A flat person crumbles into seeded dots and sorts into two piles (5 in 6 are red blood cells), an exponential zoom and portal wipe drop into a vessel (one disc, about 8 µm, no nucleus), a second portal goes inside the cell (hemoglobin takes up to four oxygen; an exponential pull-out reveals about 270 million per cell), a 120-day ribbon shows the cell wear out, a whip pan finds the bone marrow making about 2 million a second, and a portal opens on the person at sunrise. It shows the palette shifting per act (Deep-Space Candy, a warm vessel, Bio-Lagoon-like interior, Sunrise Earth), the original mascot reacting, and one main phrase per beat. Files: `demo.html`, `cc.srt`, `demo.json`, `demo-16x9.mp4`, `preview.gif`, `poster.jpg`.

Rebuild: `python3 tools/make_demo.py kurzgesagt-style --workers 2` from the library root. Thousands of moving particles with grain encode large (13 MB at the tool's CRF 23), so the shipped MP4 was re-encoded at CRF 28 (`ffmpeg -i demo-16x9.mp4 -c:v libx264 -preset slow -crf 28 -c:a copy out.mp4`) to keep the demo folder under 12 MB.

## Quality checklist

- [ ] Every frame passes the greyscale test: subject readable without colour.
- [ ] No pure black (`#000000`) and no grey shadows anywhere.
- [ ] Mascot and characters are original; compare against the reference channel and confirm no resemblance in silhouette.
- [ ] Each scale jump uses exponential zoom or a portal; no hard cut between scales.
- [ ] One headline per scene, at most 6 words; all text inside safe areas (16:9 x 96–1824, y 72–988; 9:16 x 72–1008, y 140–1700).
- [ ] Labels hold at least 1.5 s after fully drawn and match the narration word timing within 0.3 s.
- [ ] Illustrative exaggerations (sizes, colours of cells, distances) are labelled "not to scale" where a viewer could be misled.
- [ ] Every claim on screen is in `research/ledger.md` with status verified.
- [ ] Renders deterministically: same frame at the same t on two runs. No `Math.random()`.
- [ ] Both aspects rendered and viewed at 3+ timestamps.

## Common mistakes

- Flat colours with no rim light: looks like clip art. Always add the lit-shape offset and the rim arc.
- Black outlines on every shape. Use value separation instead.
- Linear zooms that crawl and then stop. Use exponential easing.
- Mascot doing nothing. Give it a reaction in every scene it appears in.
- Too many words on screen. The narration carries the explanation; text names things.
- Copying a known character or the reference channel's bird. Design your own.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Frame looks muddy | Reduce to 2 hue families; raise subject value contrast; remove mid-grey shadows. |
| Gradients band on export | Add 1–2 % seeded noise overlay or render at 10-bit; export with `-tune animation` and CRF 16. |
| Zoom feels jerky at the end | Total zoom too large for the duration; cap at 100× per 3 s or chain two zooms with a portal. |
| Text unreadable on busy background | Move text to the empty gradient area or add a soft dark radial pool behind it (20 % navy on calm frames, up to 85 % of the darkest tone over crowds and streams), never a box. Route particle streams around the headline zone. |
| 9:16 frame feels empty | Scale hero to 60–70 % of width and stack secondary elements vertically. |
| Mascot reads as "creepy" | Enlarge eyes, round the body, lower the pupils slightly, add the catch-light. |

## Works with

- Receives from: `video-explainer`, `story-architecture`, `retention-scriptwriting`, `storyboard-shot-planning`, `character-design-consistency` (mascot sheet).
- Uses: `deterministic-canvas-engine` (render), `camera-direction-cinematics` (move grammar).
- Hands off to: `sound-design-mix` (events), `video-assembly-render`, `video-quality-review`.
- Alternatives: `astrum-space-cinematic-style`, `medical-3d-animation-style`, `ted-ed-paper-cutout-style`, `scale-comparison-3d-style`.

References: `references/shot-recipes.md` (12 shot recipes with timing, plus rules for text over busy frames), `templates/style-bible.md` (fill-in), `templates/scene.html` (runnable sample), `examples/black-holes-request.md` (worked plan).
