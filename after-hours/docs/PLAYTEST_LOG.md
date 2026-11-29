# After Hours — Playtest Log

Owner: Ava Ferrentino (Executive Producer, Creative Director). Players are anonymous; no names or personal data are kept here.

---

## Playtest 1 — Initial external playtest (Thu Nov 26, 2026)

### Setup

| | |
|---|---|
| **Build / configuration** | v0.3, commit `cc39a40`, config `v0.3-nov28` (agent-config.json); agent model `gemini-3.5-flash-lite`, Vertex AI, `global` (wants and deals, deduction at 3 a.m., Sallow's hunt, neon-deco UI, sound, Rook's phone) |
| **Players** | 2, outside the course (Player 1, Player 2) |
| **Consent** | Both players agreed verbally to play and to have their feedback recorded anonymously (confirmed Nov 28). No names, recordings or typed text were kept. |
| **Test question** | Configuration Document A13: *when a remembered moment changes what an NPC will do, do players connect the outcome to what they said, and change their approach?* |
| **Format** | Each player played two nights: one in **agent mode** (Vertex AI, `gemini-3.5-flash-lite`) and one in the **scripted baseline**. Night 1 used Truth A and night 2 used Truth B (`--truth B`), so the second night wasn't spoiled. |
| **Facilitation** | Players started the game themselves. I observed and took notes, then asked open questions afterward. |
| **Hypothesis under test** | Configuration Document A13: an NPC agent that remembers what the player said and turns it into validated facts makes players feel *their own words* decided the outcome, more than the authored baseline does. |

### What I observed

| # | Finding | Who | Evidence | Severity |
|---|---|---|---|---|
| P1 | **Starting was clear.** Both players understood how to begin a night (phone, then "Go find Rook," then pick a place). | 2 / 2 | Observed; neither needed help to start | Positive |
| P2 | **Progression was confusing.** Players didn't understand how the night moves forward: what earns a clue, what the hours do, what to do next. The how-to-play card and the leads panel didn't solve it. | 2 / 2 | My notes from both players' feedback | **High** |
| P3 | **The characters didn't feel real.** | 2 / 2 | Both players' feedback. **I didn't record which mode they meant.** Follow-up (Nov 28): both said they didn't know what to type in free text | **High** (core pillar) |
| P4 | **Too easy: the clues lead to only one place.** Every player found Rook on every night (4 / 4 nights, both truths). The deduction isn't a real decision, because the red-herring hideouts have no evidence pointing to them. | 2 / 2 | 4 / 4 correct hideouts; players' feedback | **High** |
| P5 | **Fun, but quick.** A night felt short. | 2 / 2 | Players' feedback. I didn't time the nights. | Medium |
| P6 | **Lacks emotion.** Players thought the game was good overall but didn't feel much for Rook or the people they met. | 2 / 2 | Players' feedback | **High** (core pillar) |
| P7 | **Overall: "good."** Both players liked it and enjoyed playing it. | 2 / 2 | Players' feedback | Positive |

### Follow-up: the A13 questions, asked afterward (Nov 28)

I hadn't asked the A13 questions on the night, so I sent them to both players by message on Nov 28, two days later. Their answers are from memory and were relayed to me in summary, so treat them as weaker evidence than answers given right after playing. No number was given for the 1–7 rating.

| A13 question | What both players said |
|---|---|
| "Why did your night end the way it did?" | They got to the end because **the scripted options made it easier to know how to get there.** |
| "Did anyone react to something specific you did?" | **Yes:** when they **used credits** (paying for a deal), when they **flirted with Mara**, and when they **lied to Mara**. |
| "My own words changed what happened" (1–7) | **Not much.** No number given. Their reason: **they didn't know what to type.** |

### Hypothesis result: **not supported in this sample; challenged on one specific point**

A13 says the hypothesis is challenged if "players can't connect outcomes to what they said any better in agent mode." That's what both players reported, and they gave a reason: **the free-text box didn't tell them what was worth saying, while the scripted options showed them the way.**

What this does and doesn't show:
- **Memory consequences *were* noticed.** Both players named specific moments where a character reacted to them (credits, flirting, lying). The fact system reaches players, but I can't tell from their answers whether they noticed it more in agent mode. Lies and flirts exist as menu options in scripted mode too.
- **Free text felt like a burden, not freedom.** "Didn't know what to type" points to an affordance problem: the agent can respond to anything, but the player isn't shown what matters. This is a design finding, not proof that memory doesn't matter.
- **Limits:** two friendly players, answers two days later from memory and relayed in summary, no rating numbers, and mode order not recorded.

**Interpretation (mine, not observed):** the gap isn't the model; it's *guidance*. In agent mode, the player needs the same "here's what you could do" signal the menu gives, while still being free to say anything. That links P2 (confused by progression) and this answer: both are about not knowing the next move.

**What this changes:**
- **A-2 (next-step line)** now also covers agent mode: show what the character wants and two or three example lines ("ask what she saw", "offer to pay", "lie about who you are"), so free text starts from a known goal. The rotating suggestions exist already but weren't enough.
- **A-3 (memory you can see)** stays: players noticed reactions, so make them visible at the moment they happen and again at Dawn.
- **B-1 (second playtest)** asks the A13 questions **right after each night**, records the 1–7 number, and records which mode came first.
- **Open question for Beta:** with guidance in both modes, do players say their own words mattered more in agent mode? If not by Beta, the fallback is to make agent mode "menu first, type if you want" (suggested replies primary, free text secondary), and to record that the hypothesis was weakened.

### Technical results (from Experiment 1 run 3, same build, Nov 26)

Latency p50 1.59 s and p95 1.84 s; fallback rate 4%; 0 / 20 unapproved reveals or promises shown; fact agreement 90%; $0.04 per 50 turns. No crashes or blocking bugs were reported during the playtest. The server doesn't save per-night traces, so turn-level data from the playtest itself wasn't captured.

### Limits of this evidence

- Two players, one session, an informal setting (Thanksgiving). They were family, so they may have been kind.
- No timings, ratings, mode-specific comments or traces were recorded.
- Mode order isn't recorded, so order effects can't be checked.

### A likely cause found after the playtest (Nov 28)

The independent reviewer agent found that **Rook's 3 a.m. phone text and the always-visible hideout descriptions give away the answer with zero clues**, in both variants ("pitch black, no power" matches the lift's "No power"; "so cold" matches cold storage's "Cold, quiet"). Sallow's hunt track also names places on the way to the answer. This is a *proposed* cause of P4, not something I observed in the session: I didn't note whether players read the text before choosing. Evidence: `agent-team/handoffs/2026-11-28-tech-to-qa.md`.

### What I'll change (recommendations; I decide as Creative Director)

**The feature freeze holds for today's G2/G3 recording.** These go into the plan for G4 (Mon Dec 7), in priority order:

1. **Make the deduction a real choice (P4).** First remove the giveaways the reviewer found. **Done Nov 28:** Rook's 3 a.m. text is now neutral and identical in both truths, with a regression test (`test_rooks_3am_text_gives_nothing_away`). **Still to do in A-1:** Sallow's route and Jun's meeting place. Give each red herring its own supporting evidence. For example, one person honestly believes Rook went to the docks, or a clue can be read two ways. Finding Rook should need two clues that agree, and a player who rushes should be able to guess wrong. Target for the next playtest: **some** wrong guesses, not 0%.
2. **Make progression visible (P2).** Show a single "next step" line at all times (for example "Mara wants the contractor gone. Pay, bluff, or wait for 1 a.m.") and spell out the cost of an hour as it passes. Test it: a player should be able to explain how to get a clue after one visit.
3. **Emotion through Rook (P6).** Bring Rook in earlier: texts across the night that react to what you've learned, and a Dawn scene that recalls specific things you said and did. That's also where the memory hypothesis becomes visible to the player.
4. **Characters that feel real (P3).** NPCs should bring up what other NPCs did, react to the hour and to Sallow closing in, and recall earlier visits by name. Check whether the agent's callbacks show up in play, from traces.
5. **Length (P5).** Revisit once 1 and 2 are in: a harder deduction and real choices may fix "quick" on their own, without adding content.
6. **Fix the playtest protocol before the next run.** Ask the A13 questions and the rating after every night. Write down mode, truth, order, time per night and ending. Save a trace of each night (metadata only, no player names) so mode comparisons have data.

### Status
- [x] Initial playtest run (2 players, 4 nights)
- [ ] Recommendations 1–6 approved by me and added to the plan for G4
