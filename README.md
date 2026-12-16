# Kurzgesagt-Style Flat Science

> Flat vector science worlds: bold palettes, soft gradients, simple characters, cosmic and microscopic scales.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Explainer animation styles). Version 1.2.0.

Produces flat vector science explainers in a Kurzgesagt-style look: saturated palettes, soft long gradients, rim highlights, simple cute original characters and dramatic jumps between cosmic and microscopic scales. Covers palette and shape language, character design, scale-jump camera moves, shot recipes, sound, dual 16:9/9:16 layout and a runnable Canvas2D scene template. Use when the user says "Kurzgesagt-style", "like Kurzgesagt", "In a Nutshell style", "flat vector science video", "cute science animation", "zoom from the universe to an atom", "space and biology explainer with little creatures" or wants an optimistic, colourful science essay for YouTube or Shorts.

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/kurzgesagt-style.git ~/.claude/skills/kurzgesagt-style
```

Project-only install: clone into `<your-project>/.claude/skills/kurzgesagt-style` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `kurzgesagt-style` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the kurzgesagt-style skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  black-holes-request.md
references/
  shot-recipes.md
templates/
  scene.html
  style-bible.md
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Inspired by the publicly visible techniques of Kurzgesagt. This is an independent, original skill: it is not affiliated with or endorsed by them, and it contains none of their assets. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
