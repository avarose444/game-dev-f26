# Handoff: Variant B, implementer → reviewer

**Date:** Nov 26 (change) / Nov 28 (review)
**From:** `after-hours-implementer` (Tech Lead) — `.claude/agents/after-hours-implementer.md`
**To:** `after-hours-reviewer` (QA) — `.claude/agents/after-hours-reviewer.md`
**Decision owner:** Ava (Creative Director)

## What to use
- Commit `cc39a40` ("Truth Variant B"), on top of `327e1a1`.
- `after-hours/docs/MYSTERY_BIBLE.md` Sections 8 and 8a (the variant as planned and as built).
- Plan task 14: *"Truth Variant B (different hideout and clue holders) for the second night of the two-mode playtest. Acceptance: both variants play through to every ending in tests."*

## What changed and why
- `content.TRUTHS["A" | "B"]`: per-night clue text, the hideout Rook is in, E5 footage, Sallow's route, finale text, and Rook's 3 a.m. phone text. `GameState.truth` picks one, and `Night(truth=...)` and `server --truth B` set it.
- `rules.reveal`, `agent.build_context` and `validator.check_line_matches_action` read *this night's* clues, so leak keywords match the clue that could actually leak.
- Deviation from the approved bible: clue holders weren't swapped and the villain wasn't renamed, because v0.3 deals depend on who holds what. This is logged in Section 8a as awaiting Ava's approval.

## The test that proves it
`tests/test_after_hours_night.py`: `EndingTestsVariantB` reruns every ending test on truth B (cold storage correct, lift wrong); `VariantTests` covers different clue text, identical hideout lists, B footage, B leak keywords in the validator, and an unknown truth rejected. 98 tests pass locally, and CI run 45890348695 is green.

## Boundary effects
The validator's leak check now depends on the night's truth. In Variant B, "bag of ice" is a leak for Mara; in A it isn't.

## What to produce
Findings in the reviewer's format (`[blocking | should fix | note] file:line: …`), or "No findings".

## How acceptance is judged
- No blocking findings on the knowledge boundary or on game-owned state.
- Each variant's clues support exactly one hideout.
- Ava accepts or rejects the change and the Section 8a deviation (below).

---

## Reviewer findings
Run Nov 28 with the `after-hours-reviewer` configuration (read-only: file reading, search, `git show`/`git diff`). Verbatim:

```
[blocking] after_hours/static/index.html:590-591 (with content.py:389 and :302): Rook's 3 a.m. text is delivered to every player at 3 a.m. regardless of clues. In B, "so cold in here. cant feel my fingers" uniquely matches cold_storage's always-visible "about" ("Cold, quiet"), so it gives away the answer on its own. Variant A has the same leak: "pitch black... no power" matches lift's "No power, no cameras". A player with zero clues can pick the right hideout in either variant.
[should fix] content.py:379-386: Sallow's always-visible hunt track points at the answer in B ("night market", then "behind the clinic stalls", then "the cold-storage door"); A's track does the same for the lift.
[should fix] content.py:124: Jun's only commitment is to meet at "kessler_lift" at 3 a.m., in both variants: in B a misleading meeting place, in A an NPC who doesn't know where Rook is offering the right one.
[should fix] tests/test_after_hours_night.py:284-290: the validator test calls check_line_matches_action directly; nothing tests that agent.take_turn passes this night's clues, or build_context's shared clue on truth B.
[should fix] validator.py:79/92: `clues or CLUES` silently defaults to Variant A's keywords; today no B path does this, but it's a trap.
[should fix] content.py:346-364: B leak keywords have gaps ("on ice", "cold", "freezing") and false positives for a bartender ("the ice", "some ice"); "cold storage" is only in Nico's list.
[note] EndingTestsVariantB checks only "lift" as the wrong hideout; B-specific Sallow text is never asserted.
[note] night.py:510-511: the snapshot exposes "truth" and "rook_text" from midnight (visible in /api responses).
[note] index.html:518: the finale always uses the "lift" soundscape.
[note] rules.py:11-12: clue_for maps NPC to clue from Variant A; it would break silently if holders were swapped.
[note] MYSTERY_BIBLE 8a leaves out B's Sallow route and finale text, and the "wrong" texts differ; the deviation isn't labelled [RECOMMENDATION].
[note] GDD open question 7 still listed as open.
```
(Lightly shortened for line length. The full report, with file lists, is in the session record.)

**Link to the playtest:** the blocking finding is a likely cause of Playtest 1 finding P4, "the clues only led to one place" (4/4 nights found Rook). Players may not have needed the clues at all, because Rook's text and the hideout descriptions point to the answer. That's a *cause I'm proposing*, not something the playtest observed.

## Ava's decision
_(to fill in: accept / reject each finding)_

**Implementer's recommendation [RECOMMENDATION]:**
- Accept Variant B as built.
- Fix the blocking finding as a bug fix inside the feature freeze: make Rook's 3 a.m. text the same and neutral in both variants, and make the hideout descriptions say nothing Rook's text or Sallow's track can match.
- Move the should-fix findings (Sallow's route, Jun's meeting place, keyword gaps, tests) into Alpha task A-1 (harder deduction).
- Leave the notes for G4.
