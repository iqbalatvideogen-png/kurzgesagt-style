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

## Scale-jump grammar
- Keep one visual anchor across a jump: a colour, a round silhouette, or the mascot.
- After the jump, name the new scale in a label within 1 s ("A single cell").
- Do not chain more than 3 jumps without returning to a familiar scale.
