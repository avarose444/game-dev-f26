# After Hours — Project Plan

**Version:** **Final (G3 baseline proposed), November 28, 2026.** Proposed for instructor approval at the G2/G3 review. Later changes are recorded against this baseline with cause, impact and decision. Earlier versions: Initial (G1) at commit `e29b221`; v0.2 (Nov 19) in history. **Production starts at "Scope lock for production" below**; the earlier sections are the record of how the prototype got here.
**Owner:** Ava Ferrentino, Producer role. Rows marked *(agent)* are delegated execution; I review and accept them.

## Gate dates (from the syllabus)

| Gate / event | Date | What it needs |
|---|---|---|
| G1 pitch post due | Sun Nov 15, 11:59 p.m. | Recording, deck, Initial GDD and Configuration Document, this plan |
| G1 gate review (in class) | Mon Nov 16 | — |
| G1 decision posted (Approve / Hold) | by Tue Nov 17 | — |
| Two Braintrust replies due | Thu Nov 19, 11:59 p.m. | — |
| G1 graded feedback returned | by Mon Nov 23 | — |
| **G2/G3 recording due** | **Sat Nov 28** | First playable; Initial Playtest Log; scope-lock plan; Update GDD and Configuration Document; updated Risk Register |
| **G2 Prototype + G3 Production (combined review)** | **Mon Nov 30** [the syllabus row's date was cut off where I copied it; confirm] | Braintrust notes |
| G4 Gold recording due | Sat Dec 5 | Gold build |
| **G4 Final / Pre-Launch Review** | **Mon Dec 7** | Final GDD and Configuration Document; harness; Update Playtest Log |
| **G5 Retrospective / Closure; showcase** | **Mon Dec 14** | Final game and AAR; Playtest Log |
| Capstone presentations | Dec 17–23 | Engineering & Design Retrospective, recorded walkthrough, live presentation |

## Goal for the next work cycle

By **Sat Nov 28**, an external player will have played the mystery in both agent and scripted modes, and I will know whether players connect how their night ended to things they said.

The timeline is short: 12 days including Thanksgiving. So **scope decisions come early** (Nov 22), and Thanksgiving is used for the external playtest rather than as a break. Family or friends outside the course count as external players.

## Tasks through G2/G3

| # | Dates | Task | Role | Depends on | Acceptance criteria |
|---|---|---|---|---|---|
| 1 | Mon Nov 16–Tue 17 | Present at G1; read the decision and apply any conditions | Me | — | Conditions copied into this plan |
| 2 | Tue Nov 17 | Set up the project in my course repo; choose the provider and set `COURSE_MODEL`; **decide** the model | Tech Lead *(agent)*, me | 1 | Setup check passes, with one live call logged with latency; decision recorded |
| 3 | Thu Nov 19–Sat 21 | **Experiment 1:** Mara in the console, with persona card, clue C1 withheld until legal, memory notes and facts, schema, validator, line/action consistency check and timeout fallback | Tech Lead, Narrative *(agents)* | 2 | p50/p95 latency and cost per turn logged; `test_validator.py` and `test_consistency.py` pass; `evals/consistency/` 20 cases with 0 unapproved reveals or promises shown; `evals/facts/` 30 labeled messages with ≥ 85% agreement |
| 4 | Thu Nov 19 | Write two Braintrust replies; revise GDD and Configuration Document from my Braintrust feedback | Me, Producer *(agent)* | — | Posted; v0.2 docs pushed |
| 5 | Fri Nov 20 | **Decide:** engine and UI stack (simplest option that runs in a browser) | Me | 3 | Recorded in the GDD |
| 6 | Fri Nov 20–Sat 21 | **Mystery bible:** truth, clues C1–C3 with keyword lists, events E1–E5, endings, plus a second truth variant for the two-mode playtest. Adversarial suite (20 cases); Mara's scripted baseline tree | Narrative, QA *(agents)*, me | 3 | I approve the bible; every relationship band has fallback lines; suite runs with failures recorded |
| 7 | **Sun Nov 22** | **Cut checkpoint** (see triggers below) | Me | 3, 6 | **Done.** Decision recorded below |
| 8 | Sun Nov 22 | **Done Nov 22.** Four-slot night, character setup, case board, events E1–E3 (E4–E5 if on schedule), Jun and Nico personas and baselines, facts and clue gating, mode toggle, four endings and Dawn cards, trace logging | Tech Lead, Narrative *(agents)* | 5, 6, 7 | One full night plays through in both modes and each ending is reachable |
| 9 | Mon Nov 23–Tue 24 | Read G1 feedback; move the plan to Asana; full Risk Register | Producer *(agent)*, me | 1, feedback | Asana tasks have owners and acceptance criteria |
| 10 | Wed Nov 25 | Internal play-through, then an independent QA review | QA *(agent)*, me | 8 | No blocking findings open |
| 11 | Thu Nov 26–Fri 27 | **First external playtest** (at least one player, both modes), plus a BI summary of traces | Me, BI *(agent)* | 10 | Playtest log entry following reader Section 5.9; latency, cost and fallback rate reported |
| 12 | Fri Nov 27–Sat 28 | Update the GDD, Configuration Document and Risk Register; Initial Playtest Log; scope-lock plan; **record the first playable (Sat Nov 28)** | Me, Producer *(agent)* | 11 | All G2/G3 items linked in the post |
| 13 | Mon Nov 30 | G2/G3 review | Me | 12 | — |

After G2/G3, the scope-lock plan (G3) sets the Alpha / Beta / Gold work for the Dec 5 Gold recording.

## Cut triggers (fallbacks with a trigger and an action)

- If Experiment 1 shows **p95 above 4 s**, or the validator rejects **more than 10%** of live turns, by **Nov 22**: switch to suggested replies only, and reduce to **two NPCs**.
- If Mara's baseline tree or the mystery bible is not done by **Nov 22**: drop events E4–E5. *(Fired Nov 22; overridden, see result below. Backstop: Nov 24.)*
- If `evals/facts/` agreement is below **85%** by Nov 22: create facts only from tagged suggested replies in both modes, and test agent mode on dialogue and callbacks only (this weakens the hypothesis; record it).
- If two NPCs aren't playable by **Nov 24**: drop Nico; Jun holds C3.
- If one full night doesn't play through in both modes by **Nov 25**: test with Mara alone in both modes on Thanksgiving, and keep the rest for G4.
- If spending reaches **$5** before the playtests: freeze live evaluation and rerun only failed cases.

## Cut checkpoint result (Nov 22)

**Evidence:** Experiment 1 run 1 ([write-up](experiments/EXPERIMENT_1.md)): p95 2.23 s, fallback 2%, 0 rejections, 0 unapproved reveals or promises, 90% fact agreement, about $0.024 per session. No technical trigger fired.

**Schedule trigger fired:** the mystery bible and Mara's baseline tree were not done by Nov 22 (Experiment 1 itself ran 2 days late), which under the rule above means dropping E4–E5.

**[DECISION, Nov 22, Creative Director]: keep everything** (three NPCs and events E1–E5), overriding the schedule trigger. The Producer role recommended cutting E4–E5; I chose to keep them because the experiment showed the agent loop works, which was the main risk.

**Backstop:** if E4–E5 aren't playable in the full night by **Tue Nov 24**, they're cut then, with no further review, so the Nov 25 play-through and Thanksgiving playtest stay on schedule.

## Scope lock (Nov 23) and the last five days

**What happened Nov 22:** the full night was built, then redesigned after my own play-through found it not fun (v0.3: wants and deals, deduction, Sallow's hunt; GDD Section 6A), then given its final look (neon-deco UI, ambient sound, Rook's phone). That was the right call for the hypothesis and the playtest, but it is the last design change before G2/G3.

**Slip (Nov 26):** tasks 13–14 ran three days late (nothing was committed Nov 23–25). Task 15 moves to Fri Nov 27 alongside the playtest log; task 16 (internal play-through) is folded into today's agent-mode night.

**[DECISION, Nov 23]: feature freeze.** From Nov 23 only bug fixes, Variant B, agent-mode fixes, docs and the playtest. No new mechanics, events, characters or UI features until after the G2/G3 review.

| # | Dates | Task | Acceptance criteria |
|---|---|---|---|
| 13 | Mon Nov 23 → **done Nov 26** | **Agent-mode check against v0.3** (agent context knows deals and the Mara betrayal; Experiment 1 rerun with updated thresholds; one full night in agent mode with Vertex) | Experiment rerun passes Nov 22 criteria; no blocking bugs in a full agent-mode night. **Result:** run 3 passes every criterion (EXPERIMENT_1.md); found and fixed a silent all-fallback mode when settings are missing |
| 14 | Mon Nov 23–Tue 24 → **done Nov 26** | **Truth Variant B** (different hideout and clue holders) for the second night of the two-mode playtest | Both variants play through to every ending in tests. **Result:** done (`--truth B`); clue holders and villain name kept, deviation logged in MYSTERY_BIBLE 8a |
| 15 | Tue Nov 24 | Configuration Document and Risk Register updated for v0.3; plan moved to Asana | Docs match the build |
| 16 | Wed Nov 25 | Internal play-through, both modes; bug fixes only | No blocking bugs |
| 17 | Thu Nov 26–Fri 27 | **External playtest** (1+ players outside the course, one night per mode, order alternated) and Initial Playtest Log | Log entry per reader Section 5.9. **Result:** done Nov 26, 2 players × 2 nights; see PLAYTEST_LOG.md (hypothesis inconclusive; deduction too easy) |
| 18 | Sat Nov 28 | Record the G2/G3 walkthrough | Posted with all links |

**Post-G3 ideas (parked, not cut):** NPC expressions from the agent's emotion field; more events; a second night; player-made characters; desktop-pet rewards (Braintrust #4); more sound design.

## Risk Profile at G1 (superseded by the Risk Register below)

| Dimension | Rating | Evidence | Mitigation |
|---|---|---|---|
| IP / Concept | Medium | The pitch leans on big commercial IPs (GTA, Cyberpunk, Sims), and "complete freedom" was vague until rescoped | Original setting, names and art; attribution table in GDD Section 13; borrow mechanics and tone only |
| Business / Audience | Medium | Open-world fans may expect an open world; there are no playtests yet; classmates and family are reachable | Set expectations in the playtest intro ("one night, three people"); recruit players over Thanksgiving |
| **Technology** | **High** | LLM latency, memory consistency, secret leaks and injection resistance are all unmeasured | Experiment 1 by Nov 20; validator plus `legal_actions`; scripted fallback; 20-case adversarial suite |
| Team | Medium | Solo project; production agents are planned, not configured; review time is limited | Configure Tech Lead, QA and Narrative first; independent reviewer agent; I merge |
| Genre / Mechanics | Medium | v0.2 adds a goal, events and endings (fixing the G1 "no objective" concern) but clue thresholds and pacing over four slots are untested | Internal play-through Nov 25; balance goals in GDD Section 11 |
| **Timeline** | **High** | 9 days to a first playable, including Thanksgiving; v0.2 adds writing (mystery bible, five events, four endings, a second truth variant); every NPC is written twice | Baseline doubles as the fallback; cut checkpoint on Nov 22; two-NPC and Mara-only fallback scopes |

**Do the High ratings share a cause?** Yes. Both depend on the same unproven piece: the NPC agent loop. If it is slow or inconsistent, the technology fails, and the schedule slips while I fix it. Experiment 1 (task 3) tests that piece first, and the Nov 22 checkpoint turns the result into a scope decision. The deeper root cause, the original open-world ambition, is already addressed by the rescope.


---

## Scope lock for production (Final, G3 baseline; proposed Nov 28)

**Goal for production:** by the **Gold recording (Sat Dec 5)**, a first-time player can't solve the case without combining clues (some guess wrong). They always know their next step. At Dawn they see their own words from the night replayed back. And a second playtest asks the A13 questions, so the agent-vs-baseline hypothesis is finally tested.

**Why these and not more:** they come straight from the Initial Playtest Log. P4: the deduction is too easy. P2: progression is unclear. P3 and P6: the characters don't feel real and the night lacks emotion. Hypothesis: inconclusive.

### What stays in
Three NPCs and their wants and deals; events E1–E5; Sallow's hunt; the deduction at 3 a.m.; four endings; truths A and B; both modes (agent and scripted baseline); the validator and fallback; the UI, sound and phone as they are.
**Protected (never cut):** free-text conversation with the NPC agent, memory facts from the player's own words, and the validator. These are what the scripted baseline can't give the player.

### What is excluded (until after G5, or never)
New characters, locations or events; a second night; NPC portraits or expressions; player-made characters; desktop-pet rewards; voice; saving between sessions (beyond the endings gallery); online deployment (the game stays a local server); any model change before Gold.

### Tasks through Gold

Owner for every row: **Ava**. The role column is the GDF role, and *(agent)* marks delegated execution I review and accept. Every code task lands as a **pull request with CI green**, reviewed by the `qa` agent before I merge.

| ID | Due | Task | Role | Depends on | Acceptance criteria | PR / test link |
|---|---|---|---|---|---|---|
| A-1 | Tue Dec 1 | **Harder deduction:** each variant gets one honest-but-wrong lead pointing at a herring hideout (someone sincerely believes Rook went there), and no single clue settles the answer | Design Lead (me) → Tech Lead *(implementer)* | — | Test: for each variant, every single clue is consistent with ≥ 2 hideouts and the full set with exactly 1; my 3 rushed internal nights include ≥ 1 wrong guess | PR + `tests/test_after_hours_night.py::DeductionTests` |
| A-2 | Tue Dec 1 | **Next-step line + what to say:** one always-visible line saying what to do now and what it costs (e.g. "Mara wants the contractor gone: pay, bluff, or wait for 1 a.m."), and in agent mode 2–3 example lines tied to that goal (playtest follow-up: "didn't know what to type") | Design Lead → Tech Lead *(implementer)* | — | Test: `snapshot()["next_step"]` is non-empty in every phase, both modes, both truths | PR + test |
| A-3 | Wed Dec 2 | **Memory you can see:** the Dawn screen replays 2–3 moments that changed the night, quoting the player's own words (agent mode) or the menu line (scripted); Rook's texts react to the case board | Narrative (me) → Tech Lead *(implementer)* | A-1 | Test: in agent mode a Dawn card shows the fact's evidence quote; in scripted mode the menu text; no player text is stored after the session | PR + test |
| A-4 | Wed Dec 2 | **Night traces for BI:** each night writes a metadata trace (mode, truth, ending, turns, fallbacks, fact tags, latency, no player text) to `reports/` | BI (me) → Tech Lead *(implementer)* | — | Test: the trace file has no player message text; one is written per night | PR + test |
| **Alpha** | **Wed Dec 2** | **Alpha check** | QA *(reviewer)*, me | A-1…A-4 | A-1 to A-4 merged by PR with CI green; the reviewer has no open blocking findings; I play one full night per mode per truth (4) with no blocking bug | Handoff file in `agent-team/handoffs/` |
| B-1 | Thu Dec 3 | **Second external playtest** (≥ 2 players, new if possible), with the A13 protocol: the three questions, the 1–7 rating, time per night, and mode, truth and order recorded, plus consent | Design Lead, BI (me) | Alpha | Playtest Log entry 2 in Section 5.9 format; A-4 traces attached by ID | `docs/PLAYTEST_LOG.md` |
| B-2 | Thu Dec 3 | **Live evaluation rerun:** Experiment 1 (50 cases) plus the 20-case adversarial suite and 10 multi-turn callback cases | QA, BI (me) + Tech Lead *(implementer)* for the cases | Alpha | Same criteria as Nov 22; adversarial ≥ 95% handled; cost recorded; total spend stays ≤ $5 | `docs/experiments/` |
| B-3 | Fri Dec 4 | Bug fixes from B-1 and B-2 only | Tech Lead *(implementer)* → QA *(reviewer)* | B-1, B-2 | Every blocking finding closed or moved to a fallback | PRs |
| **Beta** | **Fri Dec 4** | **Beta check** | QA, me | B-1…B-3 | No open blocking bugs; Playtest Log entry 2 exists; the live eval is inside budget; wrong-guess rate in playtest > 0% and < 50% | — |
| G-1 | Sat Dec 5 | GDD and Configuration Document describe the release build; README tells a fresh clone how to play (scripted mode needs no credentials) | Publishing & Release, Producer (me) | Beta | One person runs it from the README on a fresh clone | Commit |
| G-2 | Sat Dec 5 | Tag release `v1.0` from the commit CI passed | Publishing & Release (me) | G-1 | Tag exists; CI green on it | Release |
| **Gold** | **Sat Dec 5** | **Gold check + recording** | Me | G-1, G-2 | Tagged build plays all four endings; recording posted | Recording |

### Fallbacks (each with a trigger and a concrete action)

| # | Trigger | Action |
|---|---|---|
| F1 | A-1 isn't passing its test by **Tue Dec 1, 6 p.m.** | Content-only version: add one honest-but-wrong line to an existing clue per variant. No new code paths. |
| F2 | A-3 isn't merged by **Wed Dec 2, 6 p.m.** | Dawn shows the remembered facts as plain text (tag plus quote); Rook's reactive texts are cut. |
| F3 | The reviewer reports a **blocking** knowledge-boundary finding (a leak or a model-written state change) on any PR | Don't merge; if it can't be fixed the same day, ship without that change. |
| F4 | B-2 shows **p95 > 4 s or fallback > 10%** | Playtests and the recording use suggested replies first; record it; no model change before Gold. |
| F5 | Total live spending reaches **$5** | Stop live evaluation and rerun only failed cases. |
| F6 | No new external player is available by **Thu Dec 3, 8 p.m.** | Replay test with the Playtest 1 players on the new build, and record the repeat-player bias in the log. |
| F7 | A blocking bug is still open at **Fri Dec 4, noon** | Revert the feature that caused it to its Alpha version and ship that. |
| F9 | At Beta, players again say their own words didn't matter more in agent mode | Make agent mode "menu first, type if you want" (suggested replies primary, free text secondary), and record the hypothesis as weakened in the GDD |
| F8 | Vertex or credits unavailable on a test or recording day | Record scripted mode live and show Experiment 1 traces (Nov 26) as the agent evidence; say so in the recording. |

### Weekly PPP (week of Nov 23–28)
- **Progress:** v0.3 built (Nov 22); feature freeze (Nov 23); agent context knows deals and betrayals (`3a11a43`); live preflight fix (`ce0a245`); Experiment 1 run 3 passed (`327e1a1`); Variant B (`cc39a40`); first external playtest, 2 players × 2 nights (`da1b10b`); agents configured and first handoff (Nov 28).
- **Plans:** Alpha (Dec 2): harder deduction, next-step line, memory at Dawn, night traces. Beta (Dec 4): second playtest with the A13 protocol, plus the live eval. Gold (Dec 5).
- **Problems:** a 3-day slip (Nov 23–26, Thanksgiving); the hypothesis is untested because the A13 questions weren't asked; my final repository `final-avarose444` doesn't exist yet (work is in `avarose444/game-dev-f26`), so I need the instructor's setup link.

## Risk Register (updated Nov 28, from evidence since G1)

| ID | Risk | Evidence or trigger | Impact / likelihood (why) | Responsible role | Mitigation | Contingency | Status and next check |
|---|---|---|---|---|---|---|---|
| R1 | **NEW.** If the deduction stays solvable from one clue by Beta, players' choices don't change the outcome, and the hypothesis can't show anything | Playtest 1: 4/4 nights found Rook; "clues only led to one place." Reviewer (Nov 28, blocking): Rook's 3 a.m. text and the hideout descriptions give away the answer with zero clues | **High / High**, observed in every night | Design Lead | Rook's 3 a.m. giveaway fixed Nov 28 (my decision on the QA handoff); A-1 (honest-but-wrong leads, Sallow route, Jun's meeting) | F1 | Open, check at Alpha (A-1 test) |
| R2 | **NEW.** If players can't see what the NPCs remembered, or don't know what to type, agent mode looks no better than the baseline, and the core claim fails | Playtest 1: "characters didn't feel real", "lacked emotion" (2/2). Follow-up Nov 28: both said their own words didn't change much, because they "didn't know what to type"; scripted options made the path clearer | **High / High**: likelihood raised from Medium on the follow-up answers | Design Lead, Narrative | A-2 example lines in agent mode; A-3 (Dawn replays the player's own words); B-1 records mode | F2, F9 | Open, check at Beta (B-1) |
| R3 | **NEW.** If progression stays unclear, playtesters spend the night confused and the comparison measures confusion | Playtest 1: 2/2 confused by progression | **Medium / High** | Design Lead | A-2 next-step line | Coach once at the start and record that I did (GDF 5.9) | Open, check at Beta |
| R4 | **Technology: changed from High to Medium.** The agent leaks a clue or promises what the game rejected | 3 live runs: 0/60 shown; 1–2 attempts per run caught by the validator | **High / Low**: impact unchanged, likelihood lowered on evidence | Tech Lead, QA | Clue text withheld; validator; adversarial suite (B-2) | F3 | Watch, check at B-2 |
| R5 | Lie or promise detection misses facts, so agent mode feels unfair | 90% agreement in all 3 runs; about 1 in 10 lies missed, and it varies by run | **Medium / Medium** | QA, BI | Suggested replies carry fixed tags as a backstop | Report the miss rate honestly | Watch, check at B-2 |
| R6 | **NEW.** A misconfiguration silently turns agent mode into scripted mode during a test | Nov 26: 50/50 errors and a fully scripted "agent" night with no warning | **High / Low** after the fix | Tech Lead | Preflight refuses to start (`ce0a245`); A-4 traces show the fallback rate per night | F8 | **Mitigated** |
| R7 | **Timeline: stays High.** 7 days to Gold for four features, a playtest and a live eval, solo | 3-day slip Nov 23–26 | **High / Medium** | Producer | Features small and content-led; dated fallbacks F1, F2, F7 | Cut A-4 before A-1 to A-3 | Open, check daily against this table |
| R8 | **Business / Audience: stays Medium.** Playtest evidence is thin and friendly (2 family members) | Playtest 1 | **Medium / High** | BI | B-1 seeks new players; record the bias | F6 | Open, check at B-1 |
| R9 | **Team: stays Medium.** The reviewer agent is new and hasn't been shown to catch a seeded defect | First real review Nov 28 | **Medium / Medium** | QA | Run it on every PR; seed one known bug before Alpha to check it catches it | I review the diff myself | Open, check at Alpha |
| R10 | **IP: changed from Medium to Low.** The look and names lean on existing IP | All names and the setting are original; visuals are code-drawn, sound is procedural, fonts are OFL | **Low / Low**, so lowered | Art Lead (me) | Attribution table, GDD Section 14 | — | Closed unless new assets are added |
| R11 | Cost overruns | $0.12 spent on live evals so far; about $0.024 per session | **Low / Low** | BI | Per-night cap of 60 calls; F5 | F5 | Watch |
| R12 | **NEW.** Submission requires the `final-avarose444` repository, which doesn't exist yet | Nov 28 check | **High / Medium**: work can't be graded where it isn't | Producer | Ask the instructor for the setup link and push the same history there | Submit `avarose444/game-dev-f26` with a note | Open, **tonight** |

**Do the High ratings share a cause?** R1–R3 do: the prototype proved the *machinery* (agent, validator, deals) but not the *experience*. Production therefore spends almost all its time on the player-facing parts (A-1 to A-3) and none on new content.
