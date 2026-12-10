# 102. The Locksmith's Wall — Expanded

## 1. Concept & world
A workshop wall of key blanks on numbered hooks, pin trays sorted by length, a bench vice, brass shavings in a tray. The page is that wall: everything hangs in its numbered place, and interaction feels like a key turning — resistance, then a clean click. **One law:** every action has a detent; nothing moves without a click point. **Declared record:** the hook register (hook number, blank type, count); all counts and availability derive from it. Best for security products, access control, vaults, identity tools, precision hardware. Not for playful consumer apps or anything promising frictionless magic — this world sells deliberate trust.

## 2. Palette
| Token | Hex | Role / ratio |
|---|---|---|
| `--pegboard` | `#23282D` | Ground; 58% |
| `--brass` | `#C49A3F` | Primary accent, key metal; 8% |
| `--steel` | `#9AA7B1` | Secondary text, rules; 14% |
| `--tag` | `#EDE6D6` | Paper tags, card surface; 16% |
| `--ink` | `#14181C` | Text on tag (13.1:1) |
| `--cut-red` | `#B3402E` | Locked/error states only; ≤2% |
Light mode is the day bench: pegboard becomes `#E8E4DA`, tags white, brass deepens to `#9A741F` for contrast. Brass on pegboard passes large-text only; body text is tag/steel.

## 3. Typography
Display: Archivo Expanded (or Archivo 700, +0.02em) — stamped, industrial. Body: Inter 16px/1.6. Data: JetBrains Mono 13px for hook numbers, codes, specs. Scale 12/16/20/26/38/56. Labels are tag-style: 11px mono uppercase +0.16em. Numbers always tabular; hook numbers zero-padded ("HOOK 047").

## 4. Layout language
Pegboard grid: visible dot matrix (8px dots, 48px pitch, steel at 12%) behind content; cards hang on it as paper tags with a punched hole and string. 12 columns aligned to the dot pitch. Sections are wall bays separated by vertical steel rails. Density is workshop-dense in listings, sparse in hero. Whitespace is empty hooks — deliberate, numbered, never accidental.

## 5. Full motion system
- **Key-turn reveals:** panels rotate −1.2°→0 with a detent overshoot, 520ms `cubic-bezier(.34,1.4,.64,1)`, staggered 70ms.
- **Pin-stack counters:** figures build as pin columns rising to height, 900ms, then the shear line flashes brass once.
- **Pinned scene:** a lock cylinder cross-section pins for 140vh; scroll drives pins to the shear line, then the plug rotates 25° and the section unlocks into content.
- **Parallax:** hook rows drift 0.9×/1.0×/1.1× by depth; shavings layer static.
- **Marquee:** blank-type codes ticker, 50s linear, mono.
- **Micro-interactions:** buttons depress 1px with a click shadow swap (120ms); toggles snap with detent overshoot; hover swings a tag 0.6° from its hole (transform-origin at hole).
- **Page transition:** plug rotation wipe — circular mask rotates open 500ms.
- **Progress:** hook numbers light brass along the left rail as sections pass.

## 6. Signature elements
### 6.1 The hook wall (listing)
Grid of tag cards, each with hole, string, hook number, blank silhouette (SVG), count from register. Filter by type: non-matching tags dim to 35% but stay hung (the wall never empties). Hover: swing 0.6°, shadow deepens. Reduced: no swing, dim still applies. Merges: the listing is inventory; counts are the register.
### 6.2 Cylinder cross-section (pinned explainer)
SVG pins, springs, plug. Scroll scrub raises pins; at shear line, plug rotates and headline reveals. Fallback: final unlocked state with all labels. Mobile: unpinned, three stacked frames. Budget: SVG transforms only, one rAF.
### 6.3 Pin-tray data table
Specs as sorted pin trays: rows grouped by length with tray lips. Sorting animates rows sliding like pins poured between trays (FLIP 400ms). Reduced: instant reorder. Screen readers get a real table; trays are presentation.
### 6.4 Tag navigation
Nav items are hanging tags; active tag hangs lower (translateY 6px) with brass string. Focus: tag outline brass 3px. Mobile: tags become a ruled list, numbers retained.
### 6.5 The cut-key form
Form fields are blank keys; as each field validates, teeth are "cut" into its key silhouette (SVG path steps). Submit turns the key 90° (400ms detent) and the form unlocks to confirmation. Errors: cut-red tooth + plain message. Reduced: teeth appear, no rotation. Merges: progress is literally the key being made.
### 6.6 Shavings footer
Footer tray collects brass shavings (≤60 static SVG flecks) whose count equals pages visited this session — a quiet tally, labelled. Reduced/no-JS: fixed 12 flecks. Never covers footer links.
### 6.7 Locked/unlocked states
Gated content shows a padlock tag: "HOOK 112 — ask at the counter." Unlocking animates shackle lift 300ms. Never fake-lock real content for theatre; the state reflects actual access.

## 7. Page application map
Home: cylinder pinned hero, hook-wall highlights, pin counters. Listing: full hook wall + filters. Detail: tag enlarged, spec pin-tray, compatible locks. About: the bench — timeline of the workshop. Pricing/checkout: cut-key form. Support: "lost key" flow as numbered hooks.

## 8. Worked example — hero
Pegboard ground, dot matrix faint. Mono label "EST. 1974 — KEYS CUT WHILE YOU WAIT". Headline detent-reveals: "Every lock / has a number." Right: cylinder cross-section; scrolling pins it, pins rise to shear line at 60% scrub, plug rotates, and the first hook-wall row swings gently into view beneath. Counter reads 1,248 blanks hung — the register total. No-JS: unlocked cylinder, full wall, same numbers.

## 9. Anti-slop
Padlock stock icons and blue "cyber" gradients (cure: brass, tags, the register). Matrix rain (cure: dot matrix, still). "Military-grade" copy with no spec (cure: hook numbers and pin lengths). Keys floating in 3D space (cure: keys hang on hooks or lie in trays). Red used decoratively (cure: red means locked/error only).

## 10. Quality gate
- [ ] All counts trace to the hook register; wall totals re-add.
- [ ] Every animation ends in a detent; watchdog 800ms forces final state.
- [ ] Brass never carries body text on pegboard.
- [ ] Reduced/no-JS: wall complete, cylinder unlocked, forms usable.
- [ ] System cursor; tag swing transform-only, origin at hole.

## 11. Components, voice, scroll map, budget, build order
Buttons: brass fill, ink text, click depression. Inputs: tag paper, mono. Badges: stamped outline. Modals: tag enlarged on a rail. Voice: counter-plain — "Bring the lock, not a photo of it." Errors: "That code isn't on the wall. Check the number stamped on the bow." Scroll map: cylinder → wall highlights → pin counters → bench story → cut-key form → shavings footer. Budget: ≤400KB, SVG-first, dot matrix via CSS gradient, parallax first cut. Build order: register data → wall → cylinder → forms → motion → static pass → gate.
