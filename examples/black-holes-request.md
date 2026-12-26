# Worked example: "Make me a Kurzgesagt-style video about how big a black hole can get"

## User request

> Make a 6-minute Kurzgesagt-style explainer on how big black holes can get. 16:9 for YouTube plus a 50-second Short. Cute but not childish.

## Questions asked (one message)

1. Mascot: new or existing? → New.
2. Variation? → Deep-Space Candy with Night Lab for the danger beats.
3. Brand colours? → None.

## Scale ladder (gate 1)

| Scale | Object | Anchor | Transition |
| --- | --- | --- | --- |
| Human | Mascot holding a marble | Round silhouette | match-shape marble → Earth |
| Planet | Earth-like world (stylised, not a map) | Blue disc | exponential zoom out 40× |
| Star | Sun-like star | Warm disc | portal |
| Stellar black hole | Dark disc with orange accretion ring | Ring | zoom out 100×, then second zoom |
| Galaxy core | Supermassive black hole with galaxy around | Ring echoes | hold |

The "wow" jump: Sun-like star shrinking beside the largest black hole. Sizes are compared only with values verified in `research/ledger.md`; the on-screen ratio is labelled "not to scale" if compressed.

## Style frame (gate 2)

- Mascot: "Pip", a lemon-yellow capsule-shaped probe with one round window as a face and two stubby fins. Original; silhouette checked against the reference channel.
- Palette: default table plus accretion orange `#FF8A3D` and event-horizon violet-black `#140A2E` (never pure black).

## Representative sample (gate 3), 16 s

| t (s) | Shot | Camera | Text | SFX |
| --- | --- | --- | --- | --- |
| 0.0–4.0 | Pip floats beside a marble | push-in 1.00→1.04 | "How big can it get?" | pad swell, chirp |
| 4.0–7.5 | Marble becomes a planet (match-shape) | zoom out 40× exp | — | long whoosh |
| 7.5–9.0 | Portal to a star field | portal wipe | — | bubble open |
| 9.0–14.0 | Star beside a black hole disc | truck right | "Stellar black hole" | low hum, tick |
| 14.0–16.0 | Pip's eyes widen; camera pulls back | pull 1.0→0.8 | — | sting |

## Shot list excerpt (storyboard/shots.json)

```json
[
  {"id":"S01","beat":"B01","start":0.0,"end":4.0,"visual":"Pip beside marble, starfield","camera":"push 1.00-1.04 easeInOut","text_on_screen":"How big can it get?","sfx":["pad_swell@0.0","chirp@1.2"],"style_skill":"kurzgesagt-style"},
  {"id":"S02","beat":"B01","start":4.0,"end":7.5,"visual":"marble->planet match-shape, zoom out","camera":"exp zoom Z=40","text_on_screen":"","sfx":["whoosh_long@3.8"],"style_skill":"kurzgesagt-style"}
]
```

## Short (9:16) adaptation

Same sample re-composed: title top band, hero centred at 65 % width, Pip lower-left above the caption band. The Short ends on the galaxy-core hold with a question card.
