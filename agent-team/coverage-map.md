# After Hours — Role coverage map

Updated Nov 28 (G2/G3). One line per GDF development role. An agent counts only with an executable configuration and evidence of use. I (Ava) keep every Owner role and the Executive Producer and Creative Director decisions.

| Role | Covered by | Evidence |
|---|---|---|
| **Producer** | I do this myself. Claude Code drafts plan and risk text from my notes; I accept or change it. No separate Producer agent yet (no repeated friction to justify one; see "Gaps"). | `after-hours/docs/PROJECT_PLAN.md`, Risk Register |
| **Design Lead** | I do this myself (loop, deals, deduction, endings; every [DECISION] in the GDD is mine). | GDD Sections 1, 6A, 17 |
| **Tech Lead** | **`after-hours-implementer`** (`.claude/agents/after-hours-implementer.md`), tailored from my midterm implementation agent. | Commits `ce0a245` (missing-settings preflight), `cc39a40` (Variant B), 98 deterministic tests |
| **Art Lead** | I do this myself: I set the direction (Lynch / Mulholland Drive, then Chateau Marmont neon-deco), and the implementer builds it in CSS/SVG. No asset pipeline is needed, because every visual is code (no image files). | `after_hours/static/index.html`, commits `eab8b04`, `9426b14` |
| **Narrative** | I do this myself: I approved the Mystery Bible and own the truth variants. The implementer drafts text and I approve it (Bible Sections 0, 8a). | `after-hours/docs/MYSTERY_BIBLE.md` |
| **Audio** | I do this myself (direction). The implementer builds it in Web Audio. A dedicated agent isn't needed: the sound is six procedural layers with no assets, so there's nothing to license. | `after_hours/static/sound.js`, commit `3718a11` |
| **QA** | **`after-hours-reviewer`** (`.claude/agents/after-hours-reviewer.md`), read-only, tailored from my midterm rules-reviewer. Plus CI deterministic checks on every push and PR. | `agent-team/handoffs/2026-11-28-variant-b-implementer-to-reviewer.md`; CI `.github/workflows/setup-check.yml` |
| **Business Intelligence (BI)** | I do this myself, with `after_hours/experiment.py` producing the measures (latency, fallback, leaks, fact agreement, cost). No separate agent, because one script and one 2-player playtest don't yet need an analyst. | `after-hours/docs/experiments/EXPERIMENT_1.md`, `PLAYTEST_LOG.md` |
| **Publishing and Release** | I do this myself: the README play instructions and a local server (`127.0.0.1`). A release agent isn't needed before Beta; packaging is planned for Gold (task G-3). | `after-hours/README.md` |

**In-game agent (not a production agent):** the NPC dialogue agent (Mara, Jun, Nico), specified in Configuration Document Part A.

## Gaps and planned changes
- **Implementer gap (Nov 26):** it built agent mode so that missing provider settings silently fell back to scripted lines on every turn. Tests passed, and the first Nov 26 experiment returned 50/50 errors (`reports/experiment1-20261126-150638.json`). **Change:** a preflight that refuses to start (`ce0a245`), plus a new boundary in its config: "never silently substitute a fixture for a live run."
- **Plan follow-through gap (Nov 23 → 26):** Variant B was promised for Nov 23 and wasn't started until Nov 26 (Project Plan "Slip"). If this happens a second time (dated), I'll add a **Producer** agent with an origin note linking the two dates.
- **Playtest protocol gap (Nov 26):** the A13 questions weren't asked. If BI evidence is thin again at the G4 playtest, I'll add a BI agent configured to run the protocol checklist and summarise traces.
