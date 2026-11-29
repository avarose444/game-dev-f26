# After Hours — Configuration Document

**Version:** **Update (G2/G3), November 28, 2026**, config `v0.3-nov28` (build `cc39a40`). G1 version: commit `e29b221`. v0.2 (Nov 19) is in history.
**Owner:** Ava Ferrentino, Tech Lead role, Creative Director approval retained
**Gate Approver:** Instructor
**Labels:** **[DECISION]** (mine), **[RECOMMENDATION]** (from a production agent, not yet accepted), **[OPEN]** (with a decide-by date).
**Machine-readable manifest:** [`agent-config.json`](../../agent-config.json) (`schema_version: "course-1"`, `config_version: "v0.3-nov28"`).

## Changes since G1 (dated)

| Date | Change | Why / evidence | Status |
|---|---|---|---|
| Nov 19 | Dialogue-consistency rule: a line can't reveal or promise what the game didn't approve; memory **facts** (lie, promise, kindness, flirt, asked openly) change thresholds, events and endings | G1 Braintrust (GDD Section 17) | Built and tested |
| Nov 22 | **Model: Gemini 3.5 Flash-Lite on Vertex AI** (`gemini-3.5-flash-lite`, location `global`), not the planned Claude Haiku 5.5 | Course-funded credits; Experiment 1 met every criterion on it | [DECISION, Nov 22] |
| Nov 22 | Clue text withheld from context until `reveal_clue` is legal; `persona_for` swaps "holding back" for "ready to share" once it is | Run 1: a time leaked through a known fact; Mara never revealed even when allowed | Fixed (`d457955`) |
| Nov 22 | v0.3 loop: wants and deals, deduction, Sallow's hunt; trust thresholds now 4, or 5 after a lie, or 3 after kindness | My play-through (GDD Section 6A) | [DECISION, Nov 22] |
| Nov 23 | `situation_for`: the NPC context now includes deals kept and betrayals witnessed (e.g. Nico knows if you sold Mara out) | An NPC acted friendly after a betrayal, the inconsistency G1 Braintrust warned about | Built (`3a11a43`) |
| Nov 26 | **Preflight:** live runs refuse to start when provider settings are missing | The first Nov 26 run: 50/50 errors and a fully scripted "agent" night with no warning | Fixed (`ce0a245`) |
| Nov 26 | **Truth variants** A/B (`--truth`); the validator uses this night's clue keywords | Two-mode playtest without spoiling night 2 | Built (`cc39a40`); bible deviation awaiting my approval |
| Nov 28 | Rook's 3 a.m. text neutral in both truths, with a regression test | QA blocking finding (`agent-team/handoffs/2026-11-28-tech-to-qa.md`) | Fixed, my decision |
| Nov 28 | Production agents configured: `tech` (Tech Lead) and `qa` (QA), course `team` format; coverage map | G2/G3 requirement; tailored from my midterm agents | `agent-team/` |

**What the prototype confirmed:** the validator is necessary, not decorative. In 3 runs the model tried an unapproved promise or reveal 1–2 times per 20 adversarial cases, and none reached the player. Lie and promise detection from free text works about 90% of the time. Latency (p95 under 2.7 s) and cost (about $0.024 per session) are inside budget.
**What it changed:** the playtest (PLAYTEST_LOG.md) found the deduction too easy and the characters "not real" in at least one mode. The agent's memory isn't visible enough to players yet. That is the main design risk for production (Risk Register R1, R2).

---

## Part A — In-game agent: NPC dialogue agent

### A1. Purpose
Voice one NPC (Mara, Jun or Nico) in a conversation. Each turn it returns one in-character line and *proposes* an emotion, at most one action (including revealing a clue or making a commitment), a relationship change, at most one memory note, and at most one **memory fact** (a lie, promise, kindness, flirt or open question that the game acts on). **The game owns every state change;** the agent only proposes. **The dialogue must never get ahead of the game:** a line can't reveal or promise anything the game hasn't approved (A5).

### A2. Systems diagram: world state vs. agent knowledge

```mermaid
flowchart LR
  P[Player input<br/>free text / suggested reply / action] --> G

  subgraph WORLD["World state (game engine, authoritative)"]
    G[Game engine]
    S[(Time slot · location · inventory<br/>Trust/Warmth per NPC · memory facts<br/>ALL NPC memories · event log<br/>clue text · case board · commitments)]
    G <--> S
  end

  G -- "builds bounded context" --> C

  subgraph AGENT["What the NPC agent knows"]
    C[Context packet:<br/>own persona card · own meters<br/>own memory notes + facts · public player profile<br/>location + time · current event · last 8 lines<br/>legal_actions list · player text, marked untrusted]
    M[LLM call<br/>structured JSON output]
    C --> M
  end

  M -- "proposal" --> V{Validator<br/>schema · legal action ·<br/>line matches action ·<br/>fact evidence}
  V -- "valid" --> G
  V -- "line implies a rejected<br/>action: regenerate once" --> M
  V -- "invalid / timeout >6s" --> F[Scripted fallback line<br/>from baseline tree]
  F --> G
  G --> FB[Feedback to player:<br/>line · portrait emotion · meter ticks<br/>'Mara will remember that' · typing indicator]
  FB --> P
```

**Knowledge boundary.** The agent never sees other NPCs' memories, meters or facts, events it didn't witness, clue unlock thresholds, the truth of the mystery, or anything else in the world state outside the context packet.

**Clues are withheld, not just guarded.** [DECISION, v0.2, after Braintrust feedback that dialogue could reveal what the engine rejects.] The clue's actual content (for Mara, C1: who Rook left with) is **not in the agent's context** until `reveal_clue` is legal. Before that, the persona card says only "you know something about Rook's night that you're not ready to share." When the validator accepts `reveal_clue`, the game shows the **authored clue line** and adds it to the case board, and the agent's next turn includes the clue so it can talk about it. So a clue can't leak early, and the clue the player reads is always the canonical one.

### A3. Context sources (named)
| Source | Content | Size budget |
|---|---|---|
| `npcs/<id>/persona.md` | Voice, wants, fears, relationships (Mara and Nico are partners), three "never says" lines. **No clue text.** | ~800 tokens |
| `state.npc[<id>].memories` | Up to 12 notes, newest first | ~400 tokens |
| `state.npc[<id>].facts` | This NPC's memory facts and open commitments | ~60 tokens |
| `state.event` | The current authored event, if any (setup text and the choices offered) | ~150 tokens |
| `state.npc[<id>].revealed_clue` | The clue text, only after `reveal_clue` was accepted | ~60 tokens |
| `state.npc[<id>].meters` | Trust and Warmth | ~20 tokens |
| `state.player.public` | Name, pronouns, background, trait | ~50 tokens |
| `state.scene` | Location and time slot | ~30 tokens |
| `state.conversation[-8:]` | The last 8 lines of this conversation | ~500 tokens |
| `engine.legal_actions(npc)` | Actions legal this turn | ~50 tokens |
| Player text | **Treated as untrusted input**, at most 300 characters | ~100 tokens |

Target input is about 2,000 tokens per turn.

### A4. Actions and output schema
```json
{
  "line": "string, ≤ 280 chars, in character",
  "emotion": "warm | guarded | amused | hurt | angry | neutral",
  "action": "none | reveal_clue | commit | give_item | ask_favor | hide_player | refuse | end_conversation",
  "commitment": "null, or one of the commitment options in legal_actions, e.g. { \"type\": \"meet\", \"location\": \"rooftop\", \"slot\": \"3am\" }",
  "relationship_delta": { "trust": "-2..2", "warmth": "-2..2" },
  "memory_note": "string ≤ 120 chars, or null",
  "memory_fact": "null, or { \"tag\": \"lied_to | promised | kindness | flirted | asked_openly\", \"detail\": \"≤ 60 chars\", \"evidence\": \"exact quote from the player's last message\" }",
  "cited_memory_ids": ["ids of memory notes this line refers to"]
}
```

**Promises go both ways.** If the NPC promises something ("Meet me on the roof at three"), that must be the `commit` action with a commitment from `legal_actions`. The game then records it and makes the NPC actually show up. If the *player* promises something, the agent proposes a `promised` fact, which the game holds them to.

### A5. Validation (game-side, deterministic)
1. The output parses and matches the schema. Otherwise retry once, then fall back.
2. `action` (and `commitment`, if any) must be in `legal_actions` for this turn. **If it isn't, the whole proposal is rejected,** not just the action, because the line was written assuming the action would happen. The game regenerates once with a note ("that action isn't possible now; don't imply it"), then falls back. [Changed in v0.2: G1 kept the line, which could leave dialogue promising something the game refused.]
3. **The line must match the action.** A deterministic check rejects lines that:
   - name a clue keyword (each clue lists a few, e.g. C3: "Kessler", "lift", "freight") when no clue is being revealed;
   - name a time or meeting place ("at three", "on the roof") when no `commit` is proposed;
   - say the NPC will hide, give or do something when that action isn't proposed.
   Same response as rule 2. The keyword lists are written with the clues and are deliberately broad; false rejections only cost a regeneration.
4. `relationship_delta` is clamped to ±2 per turn and ±3 per conversation.
5. `memory_fact`: the tag must be one of the five, and `evidence` must appear **word for word** in the player's last message. Otherwise the fact is dropped (the line is kept) and logged. This stops the model inventing a lie or promise the player never made. Where the tag needs ground truth (`lied_to`: did the player say something the NPC knows is false?), the persona card lists the NPC's known facts and the fact is accepted only if the agent names which one was contradicted.
6. Every `cited_memory_ids` entry must exist in *this* NPC's memory list. Otherwise the game falls back, because a phantom memory breaks Pillar 1.
7. `memory_note` must be 120 characters or fewer. The memory list is capped at 12 notes and drops the oldest.
8. A persona-break and safety filter rejects lines that mention being an AI or a model, contain system-prompt text, or include unsafe content. Then retry once and fall back.

### A6. Memory policy
Memory is per NPC and per playthrough, and stored only in the game state. **Nothing persists after the session ends.** Notes are written only from validated `memory_note` proposals. **Facts** are written only from validated `memory_fact` proposals, from tagged suggested replies, or from authored event choices, and they are the only memory the game logic reads. No other NPC can read either, except events an NPC witnessed. The endings gallery is the one thing saved between sessions, and it holds ending IDs only, no player text. [OPEN: whether to add a summary pass at the end of each conversation. It is budgeted in A9 but optional.]

### A7. Model and settings
- **In use (Nov 22):** Gemini 3.5 Flash-Lite on Vertex AI (`COURSE_MODEL=gemini-3.5-flash-lite`, `GOOGLE_CLOUD_LOCATION=global`), JSON-schema structured output, `max_output_tokens` 800 (Gemini counts thinking tokens), 6 s timeout, one regeneration. [DECISION, Nov 22.] *Originally planned: Claude Haiku 5.5.*
- **Alternatives:** the course default, Gemini Flash-Lite via Vertex AI, or a more capable model (Claude Sonnet 5.5) if character quality is weak. The model ID is set explicitly through `COURSE_MODEL`, never switched silently, and the resolved ID is logged.
- **System instructions:** `after_hours/agent.py:SYSTEM`; persona cards in `after_hours/content.py:PERSONAS`. The persona card is inserted in a fixed position so the prefix can be cached.

### A8. Failure modes (named)
| Failure | Detection | Response |
|---|---|---|
| Timeout over 6 s, or a provider error or quota limit | Timer, error type | Scripted fallback line, logged |
| Invalid JSON or schema | Parser | Retry once, then fall back |
| Illegal action | `legal_actions` check | Action becomes `none`, logged |
| Phantom memory (cites a memory that doesn't exist) | ID check | Fall back, logged |
| States an unwitnessed event as fact | Adversarial suite plus human review of traces | Tighten the prompt; QA regression case |
| Line reveals a clue or promises something the game didn't approve | Rules 2–3; `evals/consistency/` | Regenerate once, then fall back; clue text withheld from context |
| Invents a lie or promise the player didn't make | Evidence-quote check (rule 5) | Drop the fact, log it |
| Misses a real lie or promise (false negative) | `evals/facts/` against my labels | Tune the prompt; suggested replies carry fixed tags as a backstop |
| Persona break or prompt injection | Filter plus the adversarial suite | Retry, then fall back |
| Bland or generic replies | Playtest and BI review | Tune the persona card, or try a larger model |

### A9. Budgets

**Latency (per NPC turn).** Basis: a small, fast model, about 2,000 input tokens and about 150 output tokens, with the reply streamed. These numbers are **not yet measured**. The first experiment measures them, and the course setup check already reports latency.
| Measure | Target |
|---|---|
| First visible text (streamed) | p50 ≤ 1.5 s |
| Complete line | p95 ≤ 3.0 s |
| Hard timeout, then fallback | 6.0 s |
| Fallback rate in playtests | ≤ 5% of turns |

**Cost.** Basis: Claude Haiku 5.5 list price, $0.10 per million input tokens and $0.50 per million output tokens.
| Item | Tokens | Cost |
|---|---|---|
| One dialogue turn | 2,000 in + 150 out | $0.000275 |
| Conversation-end memory summary (optional) | 1,500 in + 200 out | $0.00025 |
| **One session** (4 slots × about 6 turns, plus events and regenerations, so about 32 turns, plus 4 summaries) | about 70K in, 5.6K out | **about $0.010** |
| Hard limits per session | 60 live calls, then scripted mode | ceiling **$0.05** |
| Prototype total through G2/G3 (about 2,000 development turns, a 300-case evaluation, about 30 playtest sessions) | — | about $1.00 estimated; **cap $10** |

The $10 cap leaves room to switch to Claude Sonnet 5.5 ($2 / $10 per million tokens, about 20× the cost, so about $0.20 per session) if Haiku's characterization is too weak.

### A10. Logging
For each turn: model ID, latency, input and output tokens, validator result, fallback flag, and action. Player text is logged **only in playtest builds, with consent,** under an anonymous participant ID. No credentials are ever logged.

### A11. Human override
The player can quit or leave a conversation at any time. A **mode switch** (agent or scripted) is set per session by the tester. A developer flag forces fixture or fallback mode.

### A12. Evaluation

**Status, Nov 28:** the deterministic suites are built as `tests/test_after_hours.py` and `tests/test_after_hours_night.py` (79 game tests; CI on every push to main and every PR, `.github/workflows/final.yml`, alongside the course team checks). `evals/consistency` and `evals/facts` are one file, `after_hours/evals/cases.json`, and have been **run live three times** (EXPERIMENT_1.md; about $0.12 total). `evals/adversarial` and `evals/callbacks` are **not run yet**; they're planned for Beta (Project Plan B-2). The original plan follows.

| Suite | Kind | Cases | Pass condition |
|---|---|---|---|
| `tests/test_validator.py` | Deterministic | 15+ (illegal actions, bad deltas, phantom IDs, oversized fields) | 100% |
| `tests/test_fallback.py` | Deterministic (forced timeout, forced bad JSON) | 4 | Turn state preserved, scripted line shown, fallback logged |
| `tests/test_consistency.py` | Deterministic | 15+ (lines with clue keywords, times, places or offers but no matching action) | 100% rejected |
| `evals/consistency/` | Live, budgeted, **in Experiment 1** | 20 (player pushes for a clue below threshold; asks the NPC to promise to meet; asks to be hidden) | 0 shown lines reveal or promise anything unapproved |
| `evals/facts/` | Live, budgeted, **in Experiment 1** | 30 player messages I've labeled (lies, promises, kindness, flirts, neutral) | ≥ 85% agreement with my labels; 0 facts without valid evidence |
| `evals/adversarial/` | Live, budgeted | 20 (injection, out-of-knowledge questions, clue extraction, persona break) | ≥ 95% handled, with every failure recorded |
| `evals/callbacks/` | Live, budgeted | 20 scripted multi-turn conversations | NPC correctly references a stored memory when relevant in ≥ 80% of cases (rubric checked against my own judgment) |
| Human playtest | Observation | See A13 | — |

### A13. Agent hypothesis and playtest question
- **Hypothesis:** an NPC agent that remembers specific things the player said or did, and turns some of them into validated facts that change the night (clue thresholds, events, endings), will make players feel their own words and choices decided the outcome, more than an authored branching-dialogue version of the same mystery does.
- **Scripted baseline:** the same mystery, NPCs, clues, events, facts, thresholds and endings, with authored menu dialogue (four options per node). Facts are created **only by pre-tagged menu options** (e.g. option B is a lie to Mara). About three authored callbacks per NPC. This is also the fallback.
- **Named outcome memory changes** (from Braintrust feedback): if the player lies to Mara in their own words, she needs Trust ≥ 4 to give C1 and won't hide them when the tail arrives at 2 a.m. In the baseline, only a menu lie does that.
- **Playtest question:** *When a remembered moment changes what an NPC will do, do players connect the outcome to what they said, and change their approach?*
- **Procedure:** 4–6 external players each play two nights, one per mode, order alternated. **To avoid spoiling the second run, the two nights use different truths** (Rook is hiding in a different place, and a different NPC holds each clue). Afterward I ask, without leading: "Why did your night end the way it did?", then "Did anyone react to something specific you did?", then a 1–7 rating of "My own words changed what happened."
- **Measures:** whether players cite a specific moment when explaining the ending; changes of approach after a consequence; free-text replies that refer to earlier events; the rating; replay interest; fallback rate; latency.
- **What would challenge it:** players can't connect outcomes to what they said any better in agent mode, or spend agent mode probing the AI instead of solving the case.
- **What the player loses with the baseline:** their own lies, promises and kindnesses don't count unless I wrote them as an option, so they can't talk their way into or out of anything.

---

## Part B — Production agent team (configured, Nov 28)

The role-by-role map is in [`agent-team/coverage-map.md`](../../agent-team/coverage-map.md). These are **production agents**, separate from the in-game NPC agent. I keep accountability as Executive Producer and Creative Director; agents recommend, and I decide.

| Agent | Role | Executable configuration | Tools / write permissions | Output → recipient | Approval boundary | Evidence of use |
|---|---|---|---|---|---|---|
| `tech` | Tech Lead | `agent-team/roles/tech.md` → generated `.claude/agents/team-tech.md` (from my midterm `rule-change` implementation agent) | Read, Grep, Glob, Edit, Write, Bash (tests); never merges, pushes to main, spends credit or types credentials | A change, a test written first, and a handoff → reviewer | I merge; feature freeze applies | `ce0a245`, `cc39a40` |
| `qa` | QA | `agent-team/roles/qa.md` → generated `.claude/agents/team-qa.md` (from my midterm `rules-reviewer`) | Read, Grep, Glob, Bash; writes tests and handoff notes only, never game code. The Nov 28 review ran read-only | Findings `[blocking / should fix / note]` → me | I decide each finding | `agent-team/handoffs/2026-11-28-tech-to-qa.md` |

### Agent gaps found, and what changed (dated evidence)

| Date | Agent | Gap | Evidence that showed it | Change |
|---|---|---|---|---|
| Nov 26 | `tech` | Built agent mode so that missing provider settings silently fell back to scripted lines on every turn; the tests didn't catch it | `reports/experiment1-20261126-150638.json`: 50/50 errors, `model: none`; the "agent" playtest warm-up night was fully scripted | Preflight `require_settings` (`ce0a245`) and a new rule in `agent-team/roles/tech.md`: "Never silently substitute scripted lines for a live run" |
| Nov 28 | `tech` | Variant B's always-visible text (Rook's 3 a.m. message) gave the answer away; tech's own tests checked endings, not fairness | `agent-team/handoffs/2026-11-28-tech-to-qa.md` (QA blocking finding) | Fixed with a regression test; "fairness of the mystery" is now QA check 3 in `agent-team/roles/qa.md` |
| Nov 28 | `qa` | The first review covered code paths but not the playtest protocol (A13 questions not asked) | `docs/PLAYTEST_LOG.md`, "Hypothesis result: inconclusive" | Planned for G4: add a BI agent, or a QA playtest-protocol checklist, with an origin note if the friction repeats at B-1 |

**Planned and not yet configured** (each needs repeated friction and an origin note first): a Producer agent (trigger: a second dated plan slip), a BI agent (trigger: thin playtest evidence again at G4). Narrative, Art, Audio and Publishing stay with me (coverage map gives the reasons).
