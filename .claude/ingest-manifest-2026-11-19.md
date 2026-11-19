# Ingest manifest — 2026-11-19 — 12 Principles of Animation (open sources)

Requested source: https://www.reddit.com/r/learnanimation/comments/1ta66rn/12_principles_of_animation_by_lachina/
Status of requested source: **INPUT_INVALID** — reddit.com blocked for fetch tool and built-in browser; never read.
Joey's ruling (2026-11-19): "Use open sources" — ingest the principles from openly readable sources instead.
The Lachina piece itself is NOT a source for this run and must be listed under UNVERIFIED.

Dispatched: 2026-11-19 [Mac]. Fan-out 3 (cap 5). Agents: general-purpose / sonnet, read-only except the one owned file.

| Task | Slice | Sources | Owned output | Status |
|---|---|---|---|---|
| T1 | Canon: the 12 principles as defined (Thomas & Johnston), definitions, classic examples, common misreadings | Wikipedia "Twelve basic principles of animation"; gamedeveloper.com/game-platforms/12-principles-for-game-animation; blog.cg-wire.com/12-principles-animation; others the agent verifies by fetch | `skills/sj-design-expert/references/draft-anim12-canon.md` | returned, schema OK (5/5 sections), fresh |
| T2 | Application: the principles applied to UI / product / web motion and to game feel | Openly fetchable articles the agent finds and verifies (UI-motion treatments of the 12 principles; the Game Developer article's game-specific extensions) | `skills/sj-design-expert/references/draft-anim12-ui-application.md` | returned, schema OK (5/5 sections), fresh |
| T3 | Crosswalk: where each principle is already covered (or contradicted) in the existing sj-design corpus | Local only: `skills/sj-design-expert/references/*.md`, `skills/sj-design-expert/SKILL.md`, root `references/*.md` | `skills/sj-design-expert/references/draft-anim12-crosswalk.md` | returned, schema OK (5/5 sections), fresh |

Required report sections: Sources read · Distilled patterns · Reviewer checklist candidates · Suggested decision-tree rows · UNVERIFIED.
Final target: `skills/sj-design-expert/references/animation-12-principles.md` (Arbiter synthesis).

## Fan-in (2026-11-19 [Mac])
- 3/3 returned; each draft had the five required sections; mtimes after dispatch. No HUNG, no PRECONDITION_FAILED.
- T1 236 lines (5 URLs OK, 5 failed), T2 166 lines (7 OK, 2 failed), T3 153 lines (local).
- Arbiter spot-checked T3 cites against emil-kowalski-index (R0, rows 1/3/5/7), emil-design-eng-principles, emil-web-motion-recipes §7, studio-design-system §7.
- Rulings: external UI numbers recorded, not adopted; `ease-in` on exits (uiux-atlas) is a new divergence, Emil governs chrome; reduced-motion stance stays OPEN (register row 7).
- Promoted to `skills/sj-design-expert/references/animation-12-principles.md`; drafts deleted; SKILL.md wired (References + Deciding + Reviewing).
