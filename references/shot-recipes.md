# Shot recipes: flat vector science

Each recipe gives duration, layers, camera, motion and sound. Times are seconds. Combine 2–3 recipes per narration beat.

## 1. Cosmic establishing (4–6 s)
- Layers: gradient sky, 150–250 seeded stars (twinkle sin(t·0.6–2.4 + phase)), 1–2 radial glows, hero planet with rings, a small moon.
- Camera: push-in 1.00 → 1.04, ease-in-out.
- Motion: planet bands drift 15–20 px/s, moon orbit 0.5 rad/s.
- Sound: pad swell at 0.0, soft sparkle at the first title.

## 2. Mascot entrance (1.5 s)
- Character slides in from off-frame with a back-out spring (0.8–1.2 s), settles, blinks once at +0.4 s.
- Anticipation: squash body to 92 % height for 0.15 s before moving.
- Sound: chirp on arrival.

## 3. Exponential zoom (3–4 s)
- scale(u) = exp(ln(Z) · ease(u)); Z 20–100. Translate toward the zoom target with ease-out so the target is centred before the scale accelerates.
- Fade out foreground characters in the first 30 % of the move.
- Sound: long whoosh starting 0.2 s early, low swell under it.

## 4. Portal wipe (1.2–1.8 s)
- A circle grows from the zoom target; inside it the next scale is already animating at 25 % → 100 % of its size.
- Rim: 10 px membrane colour, opacity 0.6 → 0.
- Sound: bubble or "membrane" pop at the start.

## 5. Cross-section reveal (3 s)
- Hero object splits along a curved line; halves slide apart 15 % of their size with ease-out; interior layers stagger in (0.08 s each).
- Label each layer with a leader, one at a time, 0.5 s apart.

## 6. Swarm / crowd (4 s)
- 40–200 identical simple agents (cells, people, robots), seeded positions, varied hue only.
- Motion: flow field sin/cos of position and t; one agent highlighted in the accent colour.
- Use the highlighted agent as the next shot's subject.

## 7. Size comparison line-up (4–5 s)
- Objects on a common baseline, sorted small to large, camera trucking right at constant speed.
- A thin cream scale bar under each with the size label. Mark "not to scale" if exaggerated.

## 8. Timeline ribbon (5 s)
- Horizontal ribbon in 16:9, vertical in 9:16. Era blocks in palette colours, camera travels along it.
- Event icons pop with back-out springs on the narration word.

## 9. Danger moment (2–3 s)
- Shift palette toward pink/red for 1–2 s: overlay `#FF5DA2` at 15 %, shake camera 4–6 px at 12 Hz for 0.4 s.
- Mascot reacts (eyes widen to 130 %).

## 10. Hopeful ending (5–6 s)
- Pull back from the subject to the widest scale used in the video; warm the gradient 10 %; mascot looks up; hold 2 s.
- Sound: chord resolves; no new information on screen.

## 11. Crumble and sort (hook, 5–8 s)
- A familiar silhouette (a person, a city, a tree) is drawn solid for 1 s, then crossfades into 1,000–2,000 seeded dots sampled inside it (`ctx.isPointInPath(path2d, x, y)` on a jittered grid at setup, never per frame).
- Each dot gets its category up front with an exact ratio (e.g. `j % 6 !== 0` after a seeded shuffle gives exactly 5 in 6). The silhouette stays recognisable while the colours reveal the mix.
- Sort: every dot flies on a quadratic Bézier to its bucket, staggered by a seeded 0–0.9 s delay, ease-in-out over 1.6 s. Pack buckets with a sunflower spiral: `a = k·2.39996, d = √k·spacing`, so pile area is honest to the count.
- The number lands on the punch word as a back-out pop (0.5 s), then hold ≥ 1.5 s. Sound: crumble pop, whoosh on the sort, thud on the number.

## 12. Exponential pull-out to a crowd (3 s)
- The reverse of recipe 3: `z = exp(−ln(Z)·ease(u))` around the hero; the hero is one cell of a lattice that fills in as `z` drops.
- Level of detail: below ~12 px radius draw each copy as one or two flat circles; cull copies outside the view. 5,000–9,000 simple circles per frame is fine in Canvas2D.
- End on the container (the cell membrane, the planet limb) so the viewer sees what all the copies add up to, then put the big number on it.

## Text over busy frames
- Put a soft dark radial pool (60–85 % of the darkest palette tone, radius 1.2–1.5× the text width) behind the phrase instead of a box, or delay the number until the busy motion has settled.
- Particles, cell streams and flow fields must route around the headline zone; plan the zone first, then the motion paths.
- When labels are drawn inside a camera transform, register their readcheck boxes through `ctx.getTransform()` (the template's `label()` does this).

## Scale-jump grammar
- Keep one visual anchor across a jump: a colour, a round silhouette, or the mascot.
- After the jump, name the new scale in a label within 1 s ("A single cell").
- Do not chain more than 3 jumps without returning to a familiar scale.
