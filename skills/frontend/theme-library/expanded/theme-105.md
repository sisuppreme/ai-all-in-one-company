# 105. The Apothecary Scales — Expanded

## 1. Concept & world
A dispensing bench: brass balance scales, labelled drawers, a mortar, prescriptions folded into paper packets. Everything is weighed, measured, and written down in a fair hand. The page dispenses content in doses — precise amounts, clear labels, no more than prescribed. **One law:** the dose makes the design; every element states its measure. **Declared record:** the dispensary ledger (preparation, quantity, date); all amounts and stock states derive from it. Best for pharmacies, herbalists, tea and spice merchants, clinics, precision wellness. Not for entertainment or hype commerce — restraint is the brand. Health claims follow the ledger and local regulation; the theme never invents efficacy.

## 2. Palette
| Token | Hex | Role / ratio |
|---|---|---|
| `--label-cream` | `#F6F1E4` | Ground; 62% |
| `--bottle-green` | `#1F4A3A` | Primary, headings; 14% |
| `--brass-scale` | `#B08A3C` | Accents, rules; 6% |
| `--ink-brown` | `#33291D` | Body text (11.9:1) |
| `--seal-wax` | `#8E3B2F` | Warnings, seals; ≤3% |
| `--drawer` | `#E7DCC4` | Card surface; 15% |
Dark mode is the dispensary after hours: ground `#14231D`, cream text, brass unchanged. Wax-red is warning-only; green carries action.

## 3. Typography
Display: Cormorant Garamond 600 for preparation names — label Latin energy. Body: Source Sans 3, 16.5px/1.65. Measures: IBM Plex Mono 13.5px ("250 mg", "3× daily"). Scale 12/16/20/27/40/60. Drawer labels: 11px uppercase +0.2em centred in brass frames. Dosage always mono with unit; never bare numerals.

## 4. Layout language
Drawer-wall grid: sections framed as labelled drawers in a 12-column grid; content cards are paper packets with folded corners. A central bench column (max 720px) for reading; listings flank it as drawer banks. Whitespace is bench space — clear around each preparation. Rules are brass hairlines; corners square, never rounded-pill.

## 5. Full motion system
- **Balance reveals:** paired elements enter tilting ±1° and settle level, 750ms `cubic-bezier(.34,1.3,.64,1)` — the scales finding equilibrium; stagger 100ms.
- **Weighing scrub:** pinned 120vh; weights are added to one pan scrubbed by scroll until the beam levels and the headline is "dispensed".
- **Parallax:** drawer banks 0.95×, bench content 1.0×; hanging scale chains sway ≤0.4° ambient, 6s.
- **Counters:** preparations dispensed, years at the bench — count 1100ms mono from ledger.
- **Marquee:** drawer-label ticker of preparation names, 60s linear.
- **Micro-interactions:** buttons settle like a pan (translateY 2px, 180ms); hover raises a packet card 2px with brass edge; quantity steppers click in 1-unit detents.
- **Page transition:** packet fold — page folds along a diagonal crease 500ms.
- **Progress:** beam tilt indicator in header levels as reading completes.

## 6. Signature elements
### 6.1 The balance hero
SVG scales; left pan holds the headline's key figure, right pan its counterweight (e.g. "312 preparations / 41 years"). Scrub adds weights until level. Fallback: level beam, both figures shown. Merges: the claim and its evidence, weighed in public. Budget: SVG transforms, one rAF.
### 6.2 Drawer-bank listing
Products in labelled drawers; opening a drawer (click/hover intent) slides it out 24px revealing packets inside. Keyboard: drawers are buttons with aria-expanded. Mobile: drawers stack full-width, slide becomes expand. Reduced: instant open.
### 6.3 Packet cards
Folded-corner cards: name, measure, directions in plain words, ledger stock state ("12 packets"). Out of stock: wax seal "AWAITING DELIVERY" with date from ledger. Hover lift + brass edge.
### 6.4 Prescription form
Form as a prescription: ruled lines, "℞" mark, prescriber-style fields; validation notes in the margin like a dispenser's pencil. Submit folds the packet (crease animation 450ms) and seals with wax stamp. Errors plain: "We need the quantity in grams." Reduced: seal appears, no fold.
### 6.5 Measure visualiser
Interactive dose/quantity slider showing amount in a spoon/packet graphic with mono readout; keyboard-operable, values snap to ledger pack sizes. It computes price from ledger, re-adding exactly.
### 6.6 Label navigation
Nav as drawer labels in brass frames; active label's drawer sits proud. Mobile: labels become a ruled list.
### 6.7 Ledger footer
Footer as ledger closing: totals dispensed this year, opening hours as "bench hours", seal. Totals trace to ledger or are omitted.

## 7. Page application map
Home: balance hero, drawer banks, ledger counters. Listing: drawers by category. Detail: packet enlarged, directions, measure visualiser. About: the bench and its keepers. Order: prescription form. Advice: dosage tables as dispensing labels, with regulatory notes intact.

## 8. Worked example — hero
Cream ground, brass rule, label "DISPENSARY — EST. 1962". Headline balance-reveals: "Weighed. Labelled. / Nothing extra." The scales sit right: left pan "312 preparations", right pan weights added on scroll until level at 70% scrub; beam settles with a 1° oscillation, 600ms. Below, drawer banks slide open on entry. No-JS: level scales, drawers open, figures present.

## 9. Anti-slop
Spa-stone wellness clichés (cure: bench, ledger, measures). "Ancient secret remedy" copy (cure: directions and quantities). Gold-foil everything (cure: brass ≤6%, structural). Rounded pill buttons (cure: square packets, brass frames). Unlabelled claims (cure: ledger or silence).

## 10. Quality gate
- [ ] Every amount/stock traces to the dispensary ledger; totals re-add.
- [ ] Balance animations settle level; watchdog 950ms forces final state.
- [ ] Health copy reviewed against regulation; no invented efficacy.
- [ ] Reduced/no-JS: scales level, drawers open, form submittable.
- [ ] System cursor; sway ambient ≤0.4°, paused off-screen.

## 11. Components, voice, scroll map, budget, build order
Buttons: bottle-green, cream text, pan-settle press. Inputs: ruled prescription lines. Badges: wax-seal outline. Tables: ledger rows, mono measures. Voice: dispenser-plain — "Take with food. Twice daily. Finish the packet." Errors marginal-pencil helpful. Scroll map: balance hero → drawers → counters → bench story → prescription form → ledger footer. Budget: ≤400KB, SVG-first, sway first cut. Build order: ledger → packets/drawers → scales → form → static pass → gate. Breakpoints: ≥1200px drawer banks flank the bench column; 768–1199px banks move below the bench in two columns; <768px single column, drawers full width, balance hero stacks pans vertically with figures retained. Edge cases: a preparation with a long Latin name wraps inside its label frame at 20px minimum, never shrinking below legibility; quantities above ledger stock clamp with a pencil note stating the available amount, so the form can never promise what the shelf does not hold.
