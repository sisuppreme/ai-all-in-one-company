# 107. The Chess Café Scoresheet — Expanded

## 1. Concept & world
A café where every table has a board, a clock, and a paper scoresheet filling with notation. The page is a game in progress: content arrives move by move, each section a numbered move with its reply. **One law:** every claim is a move — numbered, notated, answerable. **Declared record:** the scoresheet (moves, times, result); every number, clock, and outcome derives from it. Best for strategy products, coaching, analysis tools, intellectual communities, cafés with a thinking crowd. Not for impulse commerce — this world rewards sitting down.

## 2. Palette
| Token | Hex | Role / ratio |
|---|---|---|
| `--board-light` | `#EDE0C8` | Ground squares / page; 55% |
| `--board-dark` | `#8A6844` | Dark squares, frames; 14% |
| `--ink-black` | `#1C1A17` | Pieces/text (13.8:1 on light) |
| `--clock-red` | `#B3402E` | Flag-fall, urgency; ≤3% |
| `--felt-green` | `#33513F` | Primary action, table felt; 10% |
| `--paper` | `#FAF6EC` | Scoresheet cards; 18% |
Dark mode is evening play: ground `#211C16`, board colours deepen, paper cards stay cream. Red means time trouble only.

## 3. Typography
Display: Libre Caslon Text for headlines — café-menu serif. Body: Source Sans 3, 16.5px/1.65. Notation: IBM Plex Mono 14px ("14. Nf3!?"), clocks tabular. Scale 12/16/20/27/40/58. Move numbers always mono with full stop. Evaluations shown as "+0.8" mono, never as vague bars alone.

## 4. Layout language
Board-and-scoresheet layout: left two-thirds is the board field (subtle 8×8 grid at 6% contrast), right third is the scoresheet column where navigation and annotations live. Sections are move pairs: claim (White) left, reply (Black) offset right. Whitespace is the empty squares — structured, countable. Density rises toward the endgame (conversion sections denser, clocks visible).

## 5. Full motion system
- **Move reveals:** elements slide from their "from-square" to place along straight/diagonal paths, 550ms `cubic-bezier(.22,1,.36,1)`, stagger 90ms; a faint trail line fades behind.
- **Game scrub:** pinned 150vh; scroll plays the scoresheet's key sequence on a board diagram, notation highlighting move by move, clock counting.
- **Parallax:** board grid 0.95×, pieces 1.0×, scoresheet column 1.02×.
- **Counters:** games played, average rating — mono count 1000ms from scoresheet records.
- **Marquee:** opening names ticker ("Sicilian · Caro-Kann · London"), 55s linear.
- **Micro-interactions:** buttons press like a clock plunger (translateY 3px, shadow collapse, 120ms, the other side rises); hover lifts a piece card 3px with shadow as if picked up.
- **Page transition:** clock press — page swaps with plunger dip 400ms.
- **Progress:** move counter in scoresheet column advances with scroll ("Move 23 of 41").

## 6. Signature elements
### 6.1 Scoresheet navigation
Right-column scoresheet lists sections as moves ("1. Opening — hero", "2. Middlegame — features"); current move highlighted, completed moves ticked. Mobile: scoresheet becomes top strip with move counter. Merges: navigation is the game's record.
### 6.2 Board-diagram hero
SVG board with the position from the scoresheet at the critical move; pieces are labelled glyphs with coordinates. Scrub plays the sequence. Fallback: final position, notation listed. Budget: SVG transforms only.
### 6.3 Clock pair
Two-faced clock showing time used/remaining for a real deadline or event from the record; flag rises in last 5 minutes. Never fake urgency: no record, no clock. Reduced: static faces with digital readout.
### 6.4 Move-pair sections
Claim/reply layout with notation labels; annotations in italic ("!? — interesting, risky"). Counters and evaluations inline mono. It structures argument as dialogue.
### 6.5 Analysis board (interactive)
Small board where visitors try the key move; legal moves only, evaluation updates from precomputed lines in the record. Keyboard: coordinate input ("Nf3"). Reduced motion: pieces jump, no slide. No engine claims beyond stored lines.
### 6.6 Result form
Signup/booking as result slip: name, rating (optional), time control choice; submit stamps "1–0" or "½–½" per outcome type with plunger press. Errors in arbiter voice: "Illegal move — that email is missing its @."
### 6.7 Café footer
Footer as scoresheet bottom: result, signatures line, next club night from record. No invented fixtures.

## 7. Page application map
Home: board hero, move-pair sections, clock. Listing: openings/games as scoresheet rows. Detail: full game scrub + analysis board. About: the café, its regulars, house rules. Booking: result form. Lessons: annotated move pairs with evaluations.

## 8. Worked example — hero
Board-light ground, faint grid. Mono label "ROUND 4 — BOARD 1". Headline move-reveals diagonally: "Sit down. / The clock is running." Right: scoresheet column lists the page's moves; board diagram shows move 23 position, scrub plays 23…27 with notation highlighting and clock falling to 0:41. Counter: 312 games this season. No-JS: final position, full scoresheet, same numbers.

## 9. Anti-slop
Giant 3D chess pieces on marble (cure: diagram, notation, paper). "Checkmate your competition" copy (cure: moves and evaluations). Gold crowns (cure: felt, wood, ink). Fake countdown clocks (cure: record-backed clock or none). Piece glyphs as bullet decoration (cure: glyphs only on boards).

## 10. Quality gate
- [ ] Every move/time/result traces to the scoresheet.
- [ ] Move reveals watchdogged 800ms; nothing left mid-slide.
- [ ] Analysis board only offers stored legal lines; keyboard path works.
- [ ] Reduced/no-JS: final position, complete scoresheet, form usable.
- [ ] System cursor; clock press transform-only.

## 11. Components, voice, scroll map, budget, build order
Buttons: felt-green, paper text, plunger press. Inputs: scoresheet-ruled, mono notation. Badges: result stamps. Tables: crosstable rows, mono. Voice: arbiter-plain — "Touch-move. Choose well." Errors name the illegal move kindly. Scroll map: board hero → move pairs → analysis → clock strip → result form → scoresheet footer. Budget: ≤420KB, SVG board ≤50KB, parallax first cut. Build order: scoresheet data → board → scoresheet nav → analysis → form → static pass → gate. Breakpoints: ≥1200px board field plus scoresheet column; 768–1199px scoresheet narrows and annotations move below move pairs; <768px single column, scoresheet becomes a top strip with move counter, analysis board scales to viewport width with coordinate labels retained. Edge cases: an unfinished game shows "adjourned" with the sealed-move note rather than a fabricated result; notation longer than the column wraps by move pair, never splitting a move from its reply.
 Draws are recorded as draws, plainly and without apology.
