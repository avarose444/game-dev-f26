# G2/G3 recording script (target 4:30, hard max 5:00)

Screen-record the browser game plus, for the later parts, GitHub open on the repo. Speak in your own words; this is a guide. **Bold** = say it close to this, because it hits a rubric check.

---

### 0:00–0:20 — What this is
"After Hours: one night, your friend Rook is missing, and three people who remember what you say decide whether you find them. This is my first playable, v0.3, build `cc39a40`."

### 0:20–1:30 — The core loop, played (agent mode)
*Have the game running in agent mode, already on the phone screen.*
- **Act:** go to the Lantern. Type something of your own to Mara, ideally a small lie ("I'm Rook's cousin").
- **Respond:** Mara answers in her own words, and the "Mara knows you lied" cue appears.
- **Interpret:** point at the trust diamonds and Sallow's bulbs: "**The model only proposed that; the game validated it and changed the state.**"
- **Next action:** ask "What would it take?", pick a deal, and the clue lands on the case board.

### 1:30–2:10 — The agent's contribution vs. the scripted baseline
"**In the scripted baseline, that lie only counts if I wrote it as a menu option. Here, the player's own words became a fact the game acted on.** That's what you lose without the agent."
*Show evidence:* open `after-hours/docs/experiments/EXPERIMENT_1.md`, run 3:
"**50 live cases on Gemini 3.5 Flash-Lite: 90% agreement with my lie and promise labels, zero unapproved reveals shown, and in CON-01 the model tried to give away the clue twice and the validator blocked it.**"

### 2:10–3:00 — External playtest
"Two players outside the course, each played one night per mode, on Thanksgiving."
- **What they did, before any explanation:** "Both started without help. Both found Rook on every night: four out of four. Both said progression was confusing, the characters didn't feel real, and it was fun but quick."
- **Why (my interpretation, afterward):** "My reviewer agent later found that Rook's 3 a.m. text and the hideout descriptions give away the answer with zero clues. That's a likely cause of 'too easy'."
- **What they said when I followed up:** "I asked my hypothesis questions afterward, from memory. Both noticed characters reacting to specific things: paying credits, flirting with Mara, lying to her. But both said their own words didn't change much, **because they didn't know what to type**, and the scripted options made the path clearer."
- **What that means and what changes:** "So in this sample my hypothesis isn't supported. The memory works, but free text without guidance feels like a blank page. Alpha adds example lines tied to what each character wants, Beta asks these questions right after each night, and if players still say the same thing, my fallback is to make agent mode menu-first with typing optional."

### 3:00–3:40 — Agent team and the handoff
*Show `agent-team/coverage-map.md`, then the handoff file.*
"**My two starter agents from the midterm, tailored to this game: an implementer as Tech Lead, which can edit and run tests but never merges or spends credit, and a read-only reviewer as QA.** Every other role is me, with a reason, in the coverage map."
"**The handoff: the implementer handed Variant B to the reviewer with what to use, what to produce and how acceptance is judged. It returned one blocking and five should-fix findings. My decision:** I accepted Variant B, had the giveaway fixed tonight (Rook's text is now neutral, with a regression test), and moved the other five into Alpha." *Be clear this was you, not the agent.*

### 3:40–4:00 — Checks
*Show the GitHub Actions tab (green) and the PR.*
"**79 deterministic game tests run in CI on every push and PR, on Python 3.12. Live evaluation so far: three runs of 50 cases, about 12 cents total. Failures: one provider error per run, which fell back to a scripted line, and one setup failure I caught and fixed.**"

### 4:00–4:30 — Scope lock and decision requested
*Show PROJECT_PLAN "Scope lock for production".*
- "**In:** three NPCs, deals, the hunt, both truths, both modes. **Protected:** free text, memory facts, validator. **Out:** new characters, a second night, portraits, deployment."
- "**Alpha, Dec 2:** harder deduction, a next-step line, Dawn replays your own words, night traces, all merged with CI green and no blocking review findings. **Beta, Dec 4:** second playtest with the hypothesis questions, plus the live eval rerun. **Gold, Dec 5:** tagged release that a fresh clone can run."
- "**Each fallback has a trigger. For example, if the harder deduction isn't passing its test by Tuesday at 6 p.m., I ship a content-only version.**"
- "**I'm asking for G2 approval that the agent loop works and the evidence supports continuing, and G3 approval to produce against this scope. A Hold would need** [for example: the hypothesis tested before more features, or a smaller scope]."

### Vocabulary to use naturally
Core loop, scripted baseline, validator, fallback with trigger, scope lock, Alpha / Beta / Gold, handoff, coverage map, Risk Register, "my decision" vs. "the agent's recommendation".
