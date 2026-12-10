# 103. The Seed Library Drawer — Expanded

## 1. Concept & world
A card-catalogue drawer of seed packets: variety name, Latin binomial, sowing depth, germination days, a donor's pencil note. The page is that drawer, pulled open. Growth is promised, not shown — the drama is potential, labelled carefully. **One law:** every claim carries its sowing data; nothing blooms without days, depth, and spacing. **Declared record:** the packet register (variety, quantity, germination rate, year); all counts and rates derive from it. Best for seed libraries, community gardens, heritage varieties, slow retail, archives of living things. Not for instant-delivery commerce or lush tropical branding — this is temperate, patient, paper.

## 2. Palette
| Token | Hex | Role / ratio |
|---|---|---|
| `--packet` | `#F4EFE3` | Ground; 60% |
| `--drawer-oak` | `#6E4F30` | Frames, headings; 12% |
| `--germ-green` | `#4C7A3F` | Primary action, sprout states; 8% |
| `--pencil` | `#4A4238` | Body text (9.8:1 on packet) |
| `--stamp-red` | `#A63D2A` | Due-back / low-stock stamps; ≤3% |
| `--twine` | `#C9B48A` | Rules, dividers; 10% |
Dark mode is the drawer at dusk: ground `#241C14`, packet cards `#322619`, green lifts to `#7FB069`. Stamp-red never carries body text.

## 3. Typography
Display: Newsreader (editorial serif) for variety names — they deserve book type. Body: Source Sans 3, 16.5px/1.65. Data: IBM Plex Mono 13px for depths, days, quantities. Latin names always italic Newsreader. Scale 12/16/20/27/38/58. Packet labels: 11px mono uppercase +0.15em. Germination shown as "7–14 days", never a bare number.

## 4. Layout language
Drawer grid: packets in strict rows with brass label-holder frames on section headers. 12 columns, packet cards span 3 (desktop), 6 (tablet), 12 (mobile). Sections are drawers: header rail, then packets, then a twine rule. Whitespace is the gap between packets — even, measurable, 24px rhythm. Long text sits in a single 68ch column like a donor's letter tucked in the drawer.

## 5. Full motion system
- **Drawer pull (section reveal):** sections slide up 32px with a slight overshoot settle, 650ms `cubic-bezier(.22,1,.36,1)`, as if the drawer is drawn out; stagger 80ms per packet.
- **Germination scrub:** pinned 130vh; a seed cross-section splits, root descends, shoot rises scrubbed to scroll, day counter ticks 0→14 from register data.
- **Parallax:** packet rows at 0.95×/1.0×; twine rules static.
- **Counters:** varieties held, seeds lent this season — count 1100ms, mono.
- **Marquee:** "Sow in March · Sow in April" seasonal ticker, 45s linear.
- **Micro-interactions:** packet hover lifts 3px and tilts −0.5° like being thumbed; borrow button stamps. Focus ring germ-green 3px offset.
- **Page transition:** drawer swap — current drawer slides down 400ms, next rises.
- **Progress:** a root line grows down the left margin as the reader descends.

## 6. Signature elements
### 6.1 Packet cards
Card = packet: variety, Latin, depth/days/spacing mono row, quantity from register, donor note in pencil italic. Low stock (<10) gets stamp-red "LOW — 6 left". Hover thumb-lift as above. Reduced: static, stamp retained. Merges: the card is the inventory record itself.
### 6.2 Germination pinned scene
SVG seed, root, shoot; scrub timeline with day labels. Fallback: day-14 frame, all labels visible. Mobile: unpinned 3-frame stack. Budget: SVG path transforms, one rAF, no canvas.
### 6.3 Label-holder navigation
Nav in brass label holders; active holder's card sits proud (translateY −4px). Mobile: holders stack as ruled list. Focus visible on the holder frame.
### 6.4 Borrow slip (form)
Checkout/borrow form as a library slip: ruled lines, due-back date computed and stamped. Errors in pencil voice: "We need a name for the slip." Submit stamps "LENT — return seed in autumn" 300ms; reduced: stamp static.
### 6.5 Sowing calendar strip
12-month strip; each variety's sow window highlighted green, harvest in twine. Scrolling the listing highlights the current month column. It is data, not decoration: windows come from the register.
### 6.6 Root progress line
Left-margin SVG root grows with scroll progress, branching at section boundaries. Reduced: full root drawn faintly. Never overlaps text (margin only, hidden <900px).
### 6.7 Empty drawer state
Filtered-to-nothing shows an empty drawer with one packet lying flat: "Nothing under that name. Try the Latin, or browse March sowings." with a reset action.

## 7. Page application map
Home: drawer-pull hero, germination scene, featured packets. Listing: packet grid + sowing calendar filters. Detail: packet enlarged, donor letters, germination record by year. About: the drawer's history, donor wall. Borrow/checkout: library slip. Guide: sowing depth diagrams as packet backs.

## 8. Worked example — hero
Packet ground, oak header rail with brass holder reading "DRAWER 4 — LEGUMES". Headline masked-reveals: "Borrow a season. / Return the seed." Beneath, three packets stagger up; the middle one carries a donor note: "Grew taller than the fence — A." Counter: 312 varieties, 4,806 packets lent (register totals). Scroll pins germination; by day 14 the shoot breaks the soil line and the listing drawer pulls open below. No-JS: final frames, full grid, same totals.

## 9. Anti-slop
Lush stock gardens and dew-drop macros (cure: packets, pencil, data). "Grow your dreams" copy (cure: depths and days). Leaf-shaped buttons (cure: rectangular packets, brass holders). Green gradients (cure: one germ-green, earned). Fake germination percentages (cure: register or silence).

## 10. Quality gate
- [ ] Every quantity/rate traces to the packet register.
- [ ] Drawer reveals watchdogged at 900ms; no packet left hidden.
- [ ] Latin names italic; sowing data on every variety claim.
- [ ] Reduced/no-JS: drawer open, germination at day 14, slip usable.
- [ ] System cursor; hover tilt transform-only.

## 11. Components, voice, scroll map, budget, build order
Buttons: germ-green fill, packet text. Inputs: ruled slip lines. Badges: rubber-stamp outline, rotated −3°. Tables: register rows, mono data. Voice: donor-plain — "Sow shallow. They sulk if buried." Errors helpful, never scolding. Scroll map: drawer hero → germination → packets → calendar → donor letters → borrow slip → footer drawer label. Budget: ≤380KB, SVG-first, parallax first cut, root line second. Build order: register → packets → calendar → germination → slip → static pass → gate. Breakpoints: ≥1200px four packets per row with calendar strip full width; 768–1199px two per row, calendar scrolls horizontally with month labels pinned; <768px single packet column, germination becomes three stacked frames, root line hidden. Edge cases: a variety with zero stock stays listed with a stamp-red "NONE LEFT — donor wanted" note rather than vanishing, because the drawer records absence honestly; very long donor notes truncate at three lines with an expand control, never pushing packet data off the card.
