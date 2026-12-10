# 101. The 4 A.M. Bakery — Expanded

## 1. Concept & world
The hour before opening: flour on forearms, ovens ticking as they climb, trays proofing under cloth, the first loaf scored with a lame. The page is a bake sheet come alive — everything is timed, weighed, and warm. **One law:** nothing is shown before its proof; content rises into place, never pops. **Declared record:** today's bake sheet (items, quantities, oven times); every counter, total, and "sold out" state derives from it and re-adds exactly. Best for bakeries, cafés, food producers, subscription bread, slow-food brands. Not for fast food, tech dashboards, or anything needing cold precision — warmth is the argument.

## 2. Palette
| Token | Hex | Role / ratio |
|---|---|---|
| `--crust` | `#8A4B1F` | Primary action, headings accents; 12% |
| `--crumb` | `#F7ECD9` | Page ground; 62% |
| `--flour` | `#FFFDF7` | Card surface; 18% |
| `--oven-glow` | `#E8862E` | Live states, timers, focus ring; ≤5% |
| `--char` | `#2B1A10` | Body text (12.6:1 on crumb) |
| `--sage-cloth` | `#7D8C6F` | Secondary labels, proofing states; 3% |
Dark mode is "oven room at night": ground `#1E120B`, crumb text `#F3E3C8`, glow unchanged; never invert to grey. Glow on crumb is decoration only, never body text (contrast 2.9:1).

## 3. Typography
Display: Fraunces (soft serif, optical sizing, `SOFT 60`) — headlines feel hand-set. Body: Source Sans 3, 17px/1.65. Data (weights, times, prices): IBM Plex Mono 14px, tabular. Scale 13/17/21/28/40/64. Headlines tracking −0.01em, sentence case, never all-caps except 11px bake-sheet labels at +0.14em. Prices always mono with the unit ("£4.50 / 800g").

## 4. Layout language
12-column grid, 72px gutters desktop, content max 1240px. Sections alternate like trays on a rack: full-width sheet, then offset pair (7/5), then a ruled ledger strip. Whitespace is proofing cloth — generous, warm, never sterile: section padding 120px desktop, 64px mobile. Hairlines are scored cuts: 1px `--crust` at 35% with a 6px dash gap pattern. Density stays low; one hero item per viewport height.

## 5. Full motion system
- **Proof rise (scroll reveal):** cards rise 24px and scale 0.985→1 over 700ms `cubic-bezier(.22,1,.36,1)`, staggered 90ms; triggered at 20% visibility.
- **Oven-door hero:** pinned 120vh; door panel slides up scrubbed, glow intensifies, headline masked-line reveal behind it.
- **Parallax:** flour-dust layer (≤40 dots) drifts at 0.3× scroll; tray images 0.85×.
- **Counters:** loaves baked today count up 1200ms ease-out, mono digits, from bake-sheet record only.
- **Marquee:** today's bake list scrolls 40s linear, pauses on hover/focus.
- **Micro-interactions:** buttons press like dough — scale 0.97, 140ms, spring back 260ms overshoot 1.02. Hover on a loaf card warms its shadow to glow at 18% opacity.
- **Page transition:** cloth wipe — crumb panel sweeps 450ms, new page rises beneath.
- **Progress:** a scored line fills along the section edge as the reader descends.

## 6. Signature elements
### 6.1 The bake-sheet hero
Structure: ruled table rows (item, weight, out-of-oven time) beside the hero loaf image. Motion: rows stamp in sequentially 120ms apart as if pencilled; the current row glows. Merges: it *is* the menu and today's availability. Fallback/reduced: full table static, current row bold. Budget: CSS only, 0 JS beyond observer.
### 6.2 Proofing cards
Product cards start slightly deflated (scaleY .96, muted) and "proof" to full saturation on scroll entry, 800ms. Hover: gentle 2px lift, shadow warms. Touch: proof on entry only. Reduced: final state immediately. Merges: freshness state shown by the card itself; sold-out cards stay deflated with a "gone by 9:12" stamp from the record.
### 6.3 Oven timer dial
SVG dial whose needle sweeps to the next bake-out time from the record; ticks each minute. States: counting (glow), ready (needle rests, label "out now"). Reduced: static needle + text time. Budget: one interval, transform only.
### 6.4 The scoring line
Section dividers draw as a lame cut: SVG path stroke-dashoffset over 600ms on entry, slight wobble in the path. Reduced/no-JS: line fully drawn. It separates bake stages, so it carries structure, not decoration.
### 6.5 Flour-dust ambience
Canvas ≤40 particles, 2–4px, opacity ≤0.25, slow rise in hero only. Paused off-screen and on low-power; removed entirely <768px and under reduced motion. Never over text.
### 6.6 Order slip (form)
Checkout styled as a paper order slip: ruled inputs, mono quantities, total re-adds live from the bake sheet. Error voice: "That one's sold out — the next tray is out at 10:30." Focus ring glow 3px. Submit stamps "IN THE OVEN" rotated −4°, 300ms scale-in; reduced: stamp appears without motion.
### 6.7 Tray-rack listing
Listing grid rows separated by rack rails; filtering slides trays out/in 350ms FLIP. Empty state: "Empty tray — nothing baked under that name today." Mobile: single column, rails become top borders.

## 7. Page application map
Home: oven-door hero, bake sheet, proofing cards, timer. Listing: tray rack + filters. Detail: loaf portrait, crumb notes, weight/price mono table, next-bake timer. About: the 4 a.m. timeline (03:40 mix → 04:00 shape → 05:30 first tray) as pinned scrub. Checkout: order slip. Contact: opening hours as a door card.

## 8. Worked example — hero
Viewport opens on crumb ground, mono label "TUESDAY BAKE — FIRST TRAY 05:30". Headline masked-reveals line by line: "Bread worth / waking for." Right: bake-sheet rows stamp in; sourdough row glows with "out now". Scrolling pins the oven door open (scrub 120vh), glow rises, counter of 214 loaves (record total) counts up, then proofing cards rise into the next section. No-JS: identical content, door open, all rows visible.

## 9. Anti-slop
Stock wheat-field hero photos (cure: hands, trays, the actual bake sheet). Cursive "artisan" fonts (cure: Fraunces + mono data). Orange gradients everywhere (cure: glow ≤5%, earned by live states). Fake scarcity countdowns (cure: times come from the record or don't appear). Emoji croissants (cure: none, ever).

## 10. Quality gate
- [ ] Every number traces to the bake sheet; totals re-add.
- [ ] Glow used only for live/action states; contrast checked.
- [ ] Proof rises never leave a card deflated/invisible (watchdog 900ms forces final state).
- [ ] Reduced-motion and no-JS pages complete and warm, not grey.
- [ ] System cursor only; press/hover physics transform-only.

## 11. Components, voice, scroll map, budget, build order
Buttons: crust fill, crumb text, dough-press. Inputs: ruled underline, mono. Badges: pencil-stamp outline. Toasts: slip pinned top-right. Voice: plain, early-morning honest — "Out at 5:30. Gone when it's gone." Errors name the next tray, never blame. Scroll map: door → sheet → proofing cards → timer strip → story timeline → order slip → footer door-card. Budget: ≤450KB page, images ≤120KB each, one rAF loop, dust canvas first cut, then parallax. Build order: tokens/type → bake sheet → cards → timer → motion → reduced/no-JS pass → gate.
