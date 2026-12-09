# The 12 principles of animation, mapped to Studio Joe surfaces

**External, taste not proof.** Ingested 2026-11-19 from openly readable web sources (3-agent run, manifest
`.claude/ingest-manifest-2026-11-19.md`). Nothing here was proven in a shipped Studio Joe project.

**Provenance warning.** The run was prompted by a Reddit post, "12 Principles of Animation by Lachina"
(r/learnanimation). Reddit was blocked, so **that piece was never read** and nothing below reflects it. This file is the
principles as other open sources describe them, crossed against the existing corpus.

**What this file is for.** A shared vocabulary and a routing layer. It does NOT introduce new house values for easing,
duration, springs, or stagger: those are already canonized elsewhere and are linked, not restated. Where an external
source gives a number that differs from ours, it is recorded in §4 as a divergence and not adopted.

## Sources read

| Key | Source | Fetch | Used for |
|---|---|---|---|
| W | https://en.wikipedia.org/wiki/Twelve_basic_principles_of_animation | OK | Definitions, caveats, history (Thomas & Johnston 1981; Lasseter 1987 for 3D) |
| G | https://www.gamedeveloper.com/game-platforms/12-principles-for-game-animation | OK | Game adaptation of all 12; which ones fight gameplay. Credits its principles graphic to "Lachina Creative: Lachina.com" (the only Lachina fact read) |
| C | https://blog.cg-wire.com/12-principles-animation/ | OK | Plain-language definitions; "overlap, don't apply rigidly" |
| A | https://uiux-atlas.pages.dev/lessons/motion/the-12-principles-of-animation-adapted-to-ui | OK | The only source with UI numbers and reduced-motion guidance. One practitioner lesson on an unvetted site: treat every A value as a single-source claim |
| M | https://marvelapp.com/blog/disneys-motion-principles-in-designing-interface-animations/ | OK | Nine principles mapped to UI. The Dribbble republish (dribbble.com/stories/2020/07/27/disney-principles-of-animation-ui-interactions) read as the same text: one voice, not two |
| S | https://www.smashingmagazine.com/2012/10/motion-and-animation-a-new-mobile-ux-design-material | OK | Mobile mapping of all 12; restraint warnings. 2012, examples dated |
| V | https://valhead.com/?p=2940 | OK | Which principles transfer to web; easing as the carrier |
| U | https://uxcel.com/blog/12-principles-of-animation-a-guide-to-motion-design-133 | OK | NOT Disney's 12 (it is the "UX in Motion" set). Vocabulary only, §6 |
| Ad | https://www.adobe.com/creativecloud/animation/discover/principles-of-animation.html | PARTIAL (added 2026-12-08) | Character-animation primer, no byline or date. Principles 1–11 and the start of 12 read as page text; the end of Appeal and the FAQs came back as a fetch summary only. §7 |
| — | sites.google.com/view/intro-to-2d-animation (course notes) | OK | Tracks W closely; not counted as independent |
| — | Corpus crosswalk: this skill's `references/*.md`, `SKILL.md`, root `references/*.md` | local | §2, §3 "house link" column, §5. Some files were read by section + keyword grep only (see UNVERIFIED) |
| — | 2 UI articles (Medium/elpassion 403, mintlify 410), 5 university PDFs (login wall / 404), The Illusion of Life itself | FAILED / not read | Nothing |

All web pages were read through a fetch tool that returns a model-summarized rendering, not raw HTML.

## Distilled patterns

### 1. Gotchas first

| Gotcha | Evidence |
|---|---|
| The 12 come from hand-drawn character animation. W, G, C do not rank them. Adobe soft-ranks two (squash & stretch "arguably the most fundamental", appeal "one of the most important") with no argument given: one marketing primer's opinion, not a priority order. | W, G, C, Ad |
| They overlap and are not a checklist to max out. cg-wire says outright not to follow them rigidly. | C |
| UI motion is judged on purpose and utility, not storytelling. Sources disagree on which principles survive the move to UI (§3, rows 3, 11, 12). | V, S, A, M |
| Four principles fight interactivity: anticipation, squash & stretch, exaggeration, and follow-through on attacks. Wind-up before a player action is input lag. | G |
| The same four are the ones this corpus already restricts on UI chrome (no `scale(0)`, no `ease-in`, no bounce, respond on touch-down). The principle never overrides those rules; see §5. | `emil-kowalski-index.md` R0 + rows 3, 5 |
| "Slow in and slow out" in UI almost always means slow-OUT only. A slow start on a response to input reads as lag. | `emil-design-eng-principles.md` §B |
| Easing and timing are already the most heavily specified thing in this skill. Do not take a duration from this file. | §3 rows 6, 9 |

### 2. Which principles apply where (apply R0 first)

`emil-kowalski-index.md` ruling R0 splits surfaces into **UI chrome** (touched many times a day; Emil's rules) and
**expressive surfaces** (decks, hero/ambient, celebrations, game juice, wellness; house conventions). The 12 principles
are an expressive-surface toolkit. On chrome they survive only in reduced form.

| Principle | UI chrome | Expressive surfaces (decks, celebration, juice, wellness) | Player-controlled game actor |
|---|---|---|---|
| 1 Squash & stretch | Press scale only | Yes | A few frames; must not disagree with collision (G) |
| 2 Anticipation | Hints only (hover, peek); never delays a response | Yes | Overlap it with the action; free on enemies/NPCs (G) |
| 3 Staging | Yes, as cast roles | Yes | Silhouette from the real camera (G) |
| 4 Straight-ahead / pose-to-pose | Interruptible transitions and springs | Authored timelines, or simulation | Workflow choice, no gameplay cost (G) |
| 5 Follow-through / overlap | Stagger within budget; overshoot only after a momentum gesture | Yes | Trim frames that block the next input (G) |
| 6 Slow in / slow out | Slow-out; ease-in-out for on-screen moves | Yes | Yes |
| 7 Arcs | Rare; straight `translate` is the default | Yes | Yes, few downsides (G) |
| 8 Secondary action | Remove on frequent actions | Yes, never upstaging the lead | Idle fidgets (G) |
| 9 Timing | Under the chrome duration budget | House deck/native tokens | Playback speed is tunable in-engine (G) |
| 10 Exaggeration | Errors, confirmations, destructive actions only (A, M) | Yes, inside the photosensitivity caps | Must leave collision and control intact (G) |
| 11 Solid drawing | As directional consistency (A) | Consistent depth and light | Avoid mirrored "twin" poses (W, G) |
| 12 Appeal | Cohesion of motion personality | Yes | Shape, palette, expression (G) |

If an action happens 100+ times a day or is keyboard-initiated, the frequency gate says it does not animate at all, so
none of the 12 apply (`emil-design-eng-principles.md` §A).

### 3. The twelve

"House link" is where this skill already has real, used values. Go there for numbers.

| # | Principle | What it is / what it buys | UI translation (external) | Misuse | House link |
|---|---|---|---|---|---|
| 1 | Squash & stretch | Shape change that signals weight and material; volume stays constant (W, G). Bouncing ball. | Pressed button compresses (M); material feel, rigid vs soft (S) | Extreme = comical (W); animating width/height instead of `transform` (A) | Press scale + never-`scale(0)`: `emil-design-eng-principles.md` §F. Popover/tooltip/modal start scales: `emil-web-motion-recipes.md` §5. Juice pops: `motion-game-ux.md` §7. **Gap:** no house value for non-uniform (volume-preserving) squash |
| 2 | Anticipation | A preparatory move before the main action; directs the eye (W, C) | Hover state says "clickable"; carousel peeks the next item (M); peek hints a gesture (S) | A wind-up that delays the response to input (G, and our touch-down rule) | Respond on touch-down: `emil-native-mobile-motion.md` N1. Never `ease-in`: `emil-design-eng-principles.md` §B. Hold-to-confirm: `emil-design-eng-principles.md` §G. Idle invite: `emil-web-motion-recipes.md` §13. **Gap:** no wind-up values for decks/celebrations |
| 3 | Staging | Present one idea clearly; remove detail that dilutes focus (W) | Move the primary element first, supporters after (A); stage the one important control apart (M) | Everything moving at once with independent easing (A) | Cast roles Lead / Support / Decoration / Static, "two leads = hierarchy problem": `emil-web-motion-recipes.md` §7. Per-slide choreography: `studio-design-system.md` §7 + root `slide-animations.md`. HUD hierarchy: `motion-game-ux.md` §5 |
| 4 | Straight-ahead vs pose-to-pose | Two workflows: frame by frame (fluid, spontaneous) or key poses then in-betweens (control, clarity) (W, G, C) | Product UI is pose-to-pose (transitions/keyframes); direct manipulation needs springs (A) | A CSS transition interrupted mid-flight snaps (A) | Arbiter mapping: **pose-to-pose = authored GSAP timelines** (decks); **straight-ahead = simulation / springs / physics** (particles, viz, drag). Interruptibility: `emil-design-eng-principles.md` §E. Fixed-timestep sim + `dt` clamp: `viz-motion-craft.md` §4. Euler arcs: root `emoji-visualizations.md` (fireworks) |
| 5 | Follow-through & overlapping action | Loose parts keep moving after the body stops; parts move at different rates (W). "Moving hold": a still thing keeps subtle motion so it is not dead (W) | Modal overshoots then settles; cards and text move at different rates (M) | Long tails that block input (G); bounce on chrome | Stagger budget: `emil-web-motion-recipes.md` §7, §12. Springs: `emil-design-eng-principles.md` §D, `emil-native-mobile-motion.md` N2, `apple-native-design.md` §P7. Pointer inertia lerp: root `image-fx.md`. Idle breathing: `viz-motion-craft.md` §2 |
| 6 | Slow in & slow out | More frames near the extremes, fewer in the middle; motion accelerates and decelerates (W, C) | Easing instead of abrupt motion (M); easing alone can carry most of the principles (V) | Everything `linear` or default `ease` (A) | **Fully covered, link only.** `emil-design-eng-principles.md` §B; house `EASE_OUT` / `EASE_SOFT` / `EASE_SPRING` in `studio-design-system.md` §7; wellness easing `viz-motion-craft.md` §7 |
| 7 | Arcs | Organic movement follows curves; mechanical movement goes straight (W) | Diagonal travel looks more natural on a curve (M); straight = mechanical, which may be the intent (S) | Leaving the arc mid-move looks erratic (W) | Only the fireworks parabola: root `emoji-visualizations.md`. **Gap:** nothing on UI arcs, shared-element travel, or curved camera moves |
| 8 | Secondary action | Supporting actions that enrich the main one (W) | Particles reinforcing a button action (M) | Pulling attention from the main action: if it competes, cut it (W, C, S) | Decoration role = fade or nothing; sync to the causal moment: `emil-web-motion-recipes.md` §7. Removal gate: `emil-motion-review-audit.md` §3. Ambient layers: `studio-design-system.md` §6. Haptic on the causal frame: `emil-native-mobile-motion.md` N8 |
| 9 | Timing | Frame count sets speed; speed sets weight, mood, personality. Light reacts fast, heavy slow (W, C) | Duration is timing's CSS form (V) | Long transitions make users wait; very fast ones are missed (M) | **Fully covered, link only.** `emil-design-eng-principles.md` §A, §C; deck `DUR` in `studio-design-system.md` §7; native durations `apple-native-design.md` §P7; breathing `viz-motion-craft.md` §7. **Gap:** timing-as-weight (heavier = slower) is stated nowhere in house terms |
| 10 | Exaggeration | Push motion past reality so it reads; use restraint and balance (W) | Amplify the important interaction only (M); balance across simultaneous elements (S) | Applying it to routine interactions (M); overload (W) | Bounce range: `emil-design-eng-principles.md` §D. `back.out(1.5)` pops: `studio-design-system.md` §7. Juice: `motion-game-ux.md` §7. Brightness is capped: `viz-motion-craft.md` §2. Frequency gate's "rare = delight" tier is the dial: `emil-design-eng-principles.md` §A |
| 11 | Solid drawing | Forms have volume and weight from any angle; avoid mirrored "twin" poses (W, G) | Remapped to a consistent directional grammar: right panels from the right, sheets from the bottom (A). Others call it mostly irrelevant to UI (V, S) | Direction varying per designer (A) | Enter and exit along the same path: `emil-native-mobile-motion.md` N5; material weight = hierarchy: N9. Glass/depth: `studio-design-system.md` §3. Fake-3D parallax: root `image-fx.md`. **Gap:** no rule on consistent light direction or mixing flat with 3D |
| 12 | Appeal | Charisma: the viewer finds it interesting. Not the same as cute; hard-to-read poses lack it (W, C) | Test: remove all animation; if the UI still works, motion is enhancing, not enabling (A) | — | Cohesion standard, "one bouncy component in a crisp app = cohesion finding": `emil-motion-review-audit.md` §10–11. Motion matches component personality: `emil-design-eng-principles.md` §C |

**Source disagreements (recorded, not normalized)**

| Topic | Positions |
|---|---|
| Staging in UI | V: mostly irrelevant to web. M, A: applies as attention direction and primary-first sequencing. Our cast-roles rule sides with M/A. |
| Solid drawing, appeal in UI | S: character-focused, less relevant. V: appeal transfers well. A: remaps both. |
| Exaggeration limits | W: restraint and balance. C: no warning against excess; too much realism removes the fun. |
| Anticipation | W, C: add it. G: on a controllable actor it is input lag. Scope difference: ask who controls the actor. |
| Ranking the 12 | Ad: squash & stretch most fundamental, appeal among the most important. W, G, C: no ranking. For UI the house order is set by §5, not by any source. |

### 4. External UI numbers vs house canon (not adopted)

Every value in the left column is from A unless marked, i.e. one unvetted practitioner page. They are here so a reviewer
recognizes them when they turn up in someone's work, and knows which house rule governs.

| External claim | House position | Arbiter ruling |
|---|---|---|
| Press `scale(0.96)`, spring back with slight overshoot past 1.0 | Press 0.95–0.98 at 160ms ease-out; no bounce on chrome unless released from a drag (`emil-design-eng-principles.md` §F, register row 3) | Scale agrees. Overshoot on a plain press: not on chrome (R0). |
| Bottom sheet dips 4px for 80ms before sliding up; list item compresses before delete | Respond on touch-down; no `ease-in` | Expressive surfaces only. On chrome it is an 80ms delay to a response. |
| `ease-out` entering, **`ease-in` exiting**, `ease-in-out` for on-screen moves | Never `ease-in` on UI; exits are ease-out and faster than enters (`emil-design-eng-principles.md` §B–C) | **Real divergence.** Emil governs chrome (R0); keep ours. Not yet a row in the divergence register. |
| Tooltips/chips 100–150ms; dropdowns/popovers 150–250ms; page/modal 250–400ms; over 400ms usually too slow | Duration table in `emil-design-eng-principles.md` §C; UI under 300ms | Broadly compatible on small elements; ours governs. |
| "Most UI animation 200–600ms, hover ~300ms, elaborate ~500ms" (M) | Same table | Conflicts with both A and ours on chrome. Reads like marketing/deck pacing; R0 puts it on expressive surfaces. |
| Stagger supporters 40–80ms after the primary; list stagger 30–60ms; 200ms+ feels slow | 30–80ms, never uniform, ~300ms total, first ~6 items (`emil-web-motion-recipes.md` §7) | Compatible; ours is stricter. |
| At most two visual regions moving at once | One Lead per group; one entrance per container | Compatible framing. Ours is the rule. |
| Secondary starts once the primary is ≥60% done (e.g. checkmark on a 200ms delay) | Accent lands in the last ~20% of the timeline (`emil-web-motion-recipes.md` §7) | Different numbers, same idea. Ours governs. |
| Error shake: 3 oscillations of 6px over 300ms; reserve for errors, confirmations, destructive actions | No house shake value for UI | New, unverified. A reasonable starting point to tune, not a token. |
| Shared-element travel on `cubic-bezier(0.2, 0, 0, 1)` | House `EASE_OUT`; primary ease-out curve is an OPEN row (register row 1) | Not adopted. |
| Reduced motion: "reduce, not remove": swap movement for opacity fades, keep state feedback; durations to ~0 via a token | Static final state / `animation: none` | **Register row 7 is OPEN (human call).** A is a second external voice on Emil's side. Until Joey rules, house artifacts keep the static default. |
| WCAG 2.2.2: decorative looping motion must be pausable, stoppable or hideable | Attract/ambient loops allowed on expressive surfaces (register row 9) | Check a pause path exists on any loop that runs over 5 seconds beside content. A cites WCAG; the WCAG text itself was not read here. |

### 5. Rules that outrank any principle

When "the principle says add it" meets one of these, the rule wins. In order:

| Rank | Rule | Where |
|---|---|---|
| 1 | Photosensitivity: beat flashes ≤ 4 Hz, clamped gain, switcher interval floor | `viz-motion-craft.md` §2 + its reviewer checklist |
| 2 | Reduced motion honored on every ambient/decorative animation (stance OPEN, default static) | `motion-game-ux.md` §9, `emil-kowalski-index.md` row 7 |
| 3 | Frequency gate: 100+/day or keyboard-initiated = no animation | `emil-design-eng-principles.md` §A |
| 4 | R0: Emil governs chrome, house governs expressive surfaces | `emil-kowalski-index.md` |
| 5 | Interruptibility: transitions/springs, not keyframes, on anything user-triggerable | `emil-design-eng-principles.md` §E |
| 6 | Compositor-only properties; no `transition: all` | `emil-motion-review-audit.md` §6 |
| 7 | Verify in real Chrome with screenshot proof | `review-verification-playbook.md` |

### 6. Game adaptation (from G only) and borrowed vocabulary

| Situation | Rule |
|---|---|
| Player action feels laggy | Overlap anticipation with the action (the character leaves the ground on the squash frame); trim follow-through frames. G's own demo cut 3 frames off an attack's tail. |
| Enemy attack unreadable or unfair | Keep the wind-up on enemies: it telegraphs intent. Wind-up length is a risk/reward design lever. |
| Squash disagrees with collision | Heavy deformation for a few frames only; give collision to selected body parts. |
| Pose doesn't read | Black-silhouette check from the in-game camera angle, not the authoring view. |
| Very few frames available | Use slow-out to make a short attack feel quick; smear frames stand in for in-betweens. |
| Effects, hair, cloth, hit reactions | Straight-ahead. Keys, breakdowns, in-betweens for the rest. |
| Timing feels wrong | Change playback speed in-engine before redrawing. |

G gives frame counts only. No hit-stop, screen-shake or coyote-time numbers were read anywhere in this run; for juice
values use `motion-game-ux.md` §7, which comes from shipped games.

UI-native terms worth borrowing when writing a motion brief (from U, definitions only, no numbers): **offset/delay**
(button arrives last so it is noticed last), **transformation** (submit button becomes progress bar, then checkmark),
**value change** (number counts up), **overlay** (swipe reveals actions), **cloning** (FAB expands into options),
**obscuration** (blur behind a dialog), **parallax**. The existing motion vocabulary is `emil-design-eng-principles.md` §M.

### 7. Adobe primer delta (added 2026-12-08)

Adobe's page is a character-animation primer. It restates the 12 and agrees with W on every definition. It has **no
durations, no frame counts, no easing curves, and no UI guidance**: its whole claim on UI is one line, that the
principles apply "from films to web design" (Ad). Do not cite it for a number. What it adds beyond §3:

| # | Addition (all Ad, single source) | Use here |
|---|---|---|
| 1 | Volume rule stated as a constraint: stretch a ball vertically and its width must contract. The distortion should read as an outside force acting on the object. | Same rule as §3 row 1. The "outside force" test is a useful review question for squash on a deck/celebration object: what pushed it? The house gap (no non-uniform squash value) stays open. |
| 3 | Staging framed as directing: camera placement, lighting, framing, composition, clutter removed so attention lands on what matters. Called "sometimes underestimated". | Composition-side wording for the cast-roles rule (`emil-web-motion-recipes.md` §7) and per-slide choreography. |
| 4 | When to pick which: pose-to-pose for emotional or dramatic beats where composition matters; straight-ahead for fluid action, at the cost of drifting proportions. Disney mixed both. | Supports the §3 row 4 mapping (authored timelines for composed beats, simulation for fluid action). Still an Arbiter synthesis, not Adobe's claim. |
| 5 | Follow-through: parts keep moving after the stop, then pull back toward the centre of mass. | Describes overshoot-then-settle in physical terms; values stay with the spring references in §3 row 5. |
| 7 | Fast arcs blur; done on purpose it is a "smear". Credited to Chuck Jones, first used in a 1942 Warner Bros short to save time, still used in The Simpsons. | History for the smear note in §6. Fast-arc blur is also the failure mode: too fast and the shape is unreadable. |
| 10 | Exaggeration should stay true to reality but push "just beyond" it. Example: the jaw-drop. | Same restraint position as W. |
| 12 | Appeal has "no real formula". Shape language: round, childlike faces read as cute; strong, angular, symmetrical features read as heroic. Example: Bruno in Encanto, staged as a threat first, then made sympathetic. | The only source here with shape-language guidance. Relevant to emoji/character picks and mascots, not to UI chrome. |

## Reviewer checklist candidates

Principle checks, each tied to the house rule that bounds it. Run §5 first; a failure there ends the discussion.

- [ ] Each animated element is on a named surface tier (chrome / expressive / player actor), and the principles used match its §2 column.
- [ ] No anticipation delays a response to input: feedback starts on touch-down, and nothing user-triggered uses `ease-in`.
- [ ] Squash on chrome is press scale only (0.95–0.98); nothing enters from `scale(0)`.
- [ ] Deformation uses `transform`, never width/height.
- [ ] One Lead per group; primary moves first; supporters stagger inside the 30–80ms / ~300ms budget and non-uniformly.
- [ ] Overshoot appears only after a momentum gesture or on an expressive surface.
- [ ] Secondary action lands at the causal moment, supports the lead, and is absent on frequent actions. If it competes, it is cut.
- [ ] Exaggeration (shake, takeover, pop) is reserved for errors, confirmations, destructive or headline moments.
- [ ] Any exaggerated brightness or flash passes the photosensitivity check.
- [ ] Panels and sheets enter and exit from one consistent direction per type.
- [ ] Authored (pose-to-pose) timelines are not used on anything a gesture can interrupt.
- [ ] A "still" expressive element has a moving hold or deliberate stillness, and that idle motion has a reduced-motion state.
- [ ] Appeal/cohesion: no single bouncy component inside a crisp surface.
- [ ] Remove-all-animation test: the UI still works without it.
- [ ] Game: wind-up on player actions overlaps the action; enemy attacks are telegraphed; attack tails do not block the next input; silhouette reads from the game camera.
- [ ] No duration, curve or spring value in the work is justified by "the 12 principles" alone; each traces to a house token or a recorded exception.

## Suggested decision-tree rows

Wired into `SKILL.md` on 2026-11-19:

| Question | Go to |
|---|---|
| Which of the 12 animation principles apply to this surface? | `animation-12-principles.md` §2 + `emil-kowalski-index.md` R0 |
| Add character to a deck / hero / celebration (anticipation, squash, overlap, exaggeration) | `animation-12-principles.md` §3 + `studio-design-system.md` §7 |
| Review motion against the 12 principles | `animation-12-principles.md` checklist + §5 |
| Someone quotes a UI duration/easing "from the 12 principles" | `animation-12-principles.md` §4 |
| Player action feels laggy / enemy attack unreadable (animation side) | `animation-12-principles.md` §6 + `motion-game-ux.md` §7 |

## UNVERIFIED

- **The Lachina "12 Principles of Animation" piece and the Reddit thread were never read.** If its visuals or the
  comments carried something specific, it is not here. Re-ingest from a saved copy to close this.
- **The Illusion of Life** (Thomas & Johnston) and Lasseter's 1987 paper were not read. All definitions are second-hand.
- Every UI number in §4 marked A comes from one practitioner page on an unvetted site; M's range comes from one blog.
  None was tested in a Studio Joe project. Material, Carbon and Lightning motion specs were pointed to by M but not fetched.
- The WCAG success criteria in §4 are as cited by A, not read from W3C. The "over 5 seconds" threshold in that row is
  from memory of WCAG 2.2.2, not from a page fetched in this run.
- The §3 row 4 mapping (pose-to-pose = authored timelines, straight-ahead = simulation) is an Arbiter synthesis from A
  plus the corpus, not a claim any single source makes in those words.
- The analogy "game input lag from anticipation applies to taps" is inference. No UI source states it; our touch-down
  rule reaches the same place independently.
- Game-feel numbers (hit-stop, shake amplitude, coyote time) and reduced-motion guidance for games: not in any source read.
- Crosswalk depth: `motion-game-ux.md`, `studio-design-system.md`, `apple-native-design.md` and `generation-playbook.md`
  were read by motion sections plus keyword grep; `review-verification-playbook.md`, `emil-break-ui-prototype.md` and root
  `webgpu-viz-patterns.md` by grep only. A "Gap" in §3 means nothing surfaced, not a proof of absence. Section pointers
  were spot-checked by the Arbiter for the Emil files, the divergence register and `studio-design-system.md` §7 only.
- **Adobe (Ad), added 2026-12-08:** the fetch returned page text only up to the middle of the Appeal section. The rest
  of the Bruno/Encanto example, the three FAQs (why the 12 matter, who invented them, types of animation) and the
  related-links block came back as a model summary and are not used beyond the Bruno sentence in §7. The Chuck Jones
  1942 smear claim is Adobe's alone and was not checked against another source. The page has no author or date.
- Whether the Marvel and Dribbble pages are the same text was judged from fetch summaries, not a diff.
