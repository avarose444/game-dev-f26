# After Hours

Ava Ferrentino's final project. A one-night noir mystery in a neon city district: find your missing friend Rook before dawn, with help from three residents who remember what you say and do.

**Current version:** v0.3 build `cc39a40`, config `v0.3-nov28` (G2/G3 Update, November 28, 2026). The G1 pitch documents are at commit `e29b221`. The full G2/G3 index is in the [root README](../README.md).

- [GDD](docs/GDD.md), including the feedback log (Section 17)
- [Configuration Document](docs/CONFIGURATION.md)
- [NPC agent manifest](../agent-config.json)
- [Playtest Log](docs/PLAYTEST_LOG.md)
- [Project Plan](docs/PROJECT_PLAN.md), with the scope lock through Gold, fallbacks, PPP and the Risk Register
- [G1 speaker script](pitch/speaker-script.md) (as presented; describes the G1 version)

## Play it

From the repository root (`uv sync` once first):

```bash
uv run python -m after_hours.server                                   # scripted mode (the baseline), no model, no cost
uv run python -m after_hours.server --mode agent --provider vertex    # agent mode (needs the Vertex settings below)
uv run python -m after_hours.server --truth B                         # add --truth B for the second playtest night (different answer)
```

Then open <http://127.0.0.1:8000>. Agent mode needs `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION=global` and `COURSE_MODEL=gemini-3.5-flash-lite` set in the same terminal. A session is capped at 60 live calls; after that NPCs use scripted lines.

Other entry points: `python -m after_hours` (Experiment 1 console with Mara), `python -m after_hours.experiment --provider vertex` (live evaluation).

- [Mystery bible](docs/MYSTERY_BIBLE.md) (approved Nov 22)
- [Experiment 1 results](docs/experiments/EXPERIMENT_1.md)

Open questions are marked **[OPEN]** in each document.
