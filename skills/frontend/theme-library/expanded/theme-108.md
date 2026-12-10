# 108. The Glassblower's Gather — Expanded

## 1. Concept & world
A hot shop: furnace roar, a gather of molten glass on the blowpipe turning slowly, glory hole glowing, finished pieces cooling in the annealer. The page is worked hot — forms are fluid, then set. **One law:** everything is shaped while warm and must cool slowly; no element snaps cold. **Declared record:** the annealer log (piece, colour batch, cooling schedule); every count and availability derives from it. Best for glass studios, lighting, premium drinkware, craft manufacturing. Not for cold tech or discount goods — heat, risk, and patience are the story.

## 2. Palette
| Token | Hex | Role / ratio |
|---|---|---|
| `--hot-shop` | `#17130F` | Ground; 54% |
| `--gather-orange` | `#F07818` | Molten accent, live states; ≤7% |
| `--anneal-amber` | `#C98A2D` | Secondary accent; 6% |
| `--cool-glass` | `#DCE8E4` | Text on dark, finished glass; 20% |
| `--batch-sand` | `#A99B83` | Secondary text; 10% |
| `--cobalt` | `#2B4C9B` | One colour-batch accent; ≤3% |
Light mode is the cold shop morning: ground `#F2EEE6`, ink `#241C12`, orange deepens to `#C25E0E` for text contrast. Orange on dark is display-only; body text is cool-glass.

## 3. Typography
Display: Fraunces with high optical size, slight wonk — hand-worked serif. Body: Inter 16.5px/1.65. Data: IBM Plex Mono 13px for temperatures and batch codes ("1,120°C", "BATCH C-14"). Scale 12/16/20/28/42/64. Labels: 11px mono uppercase +0.16em. Temperatures always with unit and comma separators.

## 4. Layout language
Bench layout: content arranged along the gaffer's bench rails — two horizontal rails guide sections, pieces rest between them. Hero is the furnace mouth: a large radial field, content at its edge, never centred in the glow. Cards are annealer shelves: horizontal bands with piece silhouettes. Whitespace is dark shop air — deep, warm-black, never grey.

## 5. Full motion system
- **Gather reveals:** elements emerge from a bright core: scale 0.96→1, brightness 1.6→1, 800ms `cubic-bezier(.22,1,.36,1)`, stagger 90ms — cooling into legibility.
- **Blowing scrub:** pinned 140vh; a gather blob (SVG morph) inflates into the hero vessel silhouette scrubbed by scroll, colour cooling orange→amber→clear.
- **Parallax:** furnace glow 0.85×, bench rails 1.0×, shelf pieces 1.05×.
- **Counters:** pieces annealed, furnace hours — mono count 1100ms from log.
- **Marquee:** colour-batch ticker, 50s linear.
- **Micro-interactions:** buttons glow-warm on hover (shadow orange 25%, 200ms); hover on a piece card lights it from within (radial gradient opacity); press settles 2px like a tool tap.
- **Page transition:** glory-hole pass — page brightens through orange 450ms, next cools in.
- **Progress:** temperature readout in header cools from 1,120°C toward 40°C as reading completes (labelled as progress, not data).

## 6. Signature elements
### 6.1 Furnace-mouth hero
Radial glow field with vessel silhouette; scrub inflates the gather as in §5. Fallback: finished vessel, cooled colours, headline present. Mobile: unpinned, gather pre-inflated. Budget: SVG morph + gradients, no canvas, glow via CSS.
### 6.2 Annealer shelf listing
Products on shelf bands with cooling state from log: "cooling — ready Thursday", "annealed", "sold". Filtering by colour batch re-lights shelves. Hover inner-light as above. Reduced: static shelves, states labelled.
### 6.3 Batch colour system
Each colour batch is a named swatch with code and melt date; pieces link to their batch. Colour is data: swatches show real batch hue, never gradient decoration.
### 6.4 Temperature strip
Section divider showing process temperature at that stage (gather 1,120°C → anneal 510°C → cold 40°C), cooling as the reader descends the page. It teaches the process while marking progress.
### 6.5 Commission form
Form as commission slip: dimensions mono, colour batch picker (swatches), quantity; submit "enters the annealer" — slip glows then cools, confirmation gives ready date from log schedule. Errors: "That height won't fit the annealer — max 60 cm."
### 6.6 Bench-rail navigation
Nav along a rail line; active item rests on the rail with a tool mark. Mobile: rail becomes top bar. Focus ring amber 3px.
### 6.7 Cold-shop footer
Footer in cooled colours: annealer log totals, studio hours, batch archive link. No glow in footer — work is done.

## 7. Page application map
Home: furnace hero, shelves, temperature strip. Listing: annealer shelves + batch filters. Detail: piece portrait, batch record, dimensions. About: the hot shop team, furnace schedule. Commission: slip form. Process page: temperature strip expanded into stages.

## 8. Worked example — hero
Hot-shop black. Mono label "FURNACE No. 2 — 1,120°C". Headline gather-reveals, cooling from bright: "Shaped while / it still glows." Right: gather blob inflates on scroll into a vase silhouette, colour cooling to clear; caption from log: "Piece 214 — batch C-14, annealed Tuesday." Counter: 214 pieces this firing. No-JS: finished vase, cooled palette, same caption.

## 9. Anti-slop
Neon glassmorphism panels (cure: real heat, dark air, one glow). Stock flames (cure: radial furnace field, drawn silhouettes). "Molten luxury" copy (cure: temperatures, batches, dates). Orange everywhere (cure: ≤7%, earned by heat). Fake scarcity (cure: annealer log states).

## 10. Quality gate
- [ ] Every count/state traces to the annealer log.
- [ ] Gather reveals watchdogged 1000ms; text ends at full contrast.
- [ ] Glow never behind body text; contrast checked at final state.
- [ ] Reduced/no-JS: cooled vessel, shelves complete, form usable.
- [ ] System cursor; morph transform/opacity only, one rAF.

## 11. Components, voice, scroll map, budget, build order
Buttons: amber fill, dark text, warm hover. Inputs: slip-ruled, mono dimensions. Badges: batch tags. Modals: piece on shelf enlarged. Voice: gaffer-plain — "It'll be ready when it's cold. Thursday." Errors give the annealer's limits. Scroll map: furnace hero → shelves → temperature stages → team → commission slip → cold footer. Budget: ≤480KB, imagery ≤140KB each, parallax first cut, morph second. Build order: log data → shelves → hero morph → form → static pass → gate. Breakpoints: ≥1200px furnace hero with content at the glow's edge; 768–1199px glow field shrinks and shelves go two per band; <768px hero unpinned with pre-inflated vessel, shelf bands single column, temperature strip vertical. Edge cases: a piece still cooling cannot be added to a commission order — its shelf card offers a ready-date notification instead; colour batches with a single remaining piece state that count plainly from the log, without countdown theatre.
