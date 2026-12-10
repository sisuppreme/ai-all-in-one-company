# 106. The Tailor's Chalk Line — Expanded

## 1. Concept & world
A cutting table: brown paper patterns pinned to cloth, tailor's chalk lines, shears resting open, a tape measure over the shoulder. The page is cut to measure — every section is a pattern piece, labelled with grain line and notches, assembled in order. **One law:** measure twice; nothing is cut that wasn't marked. **Declared record:** the measurement book (client, measurements, fittings); every figure and date derives from it. Best for bespoke tailoring, fashion ateliers, made-to-measure, craft menswear/womenswear. Not for fast fashion or discount retail — slowness and fit are the argument.

## 2. Palette
| Token | Hex | Role / ratio |
|---|---|---|
| `--pattern-paper` | `#EFE6D4` | Ground; 58% |
| `--cloth-navy` | `#22304A` | Primary, headings; 16% |
| `--chalk` | `#FFFFFF` | Chalk lines on cloth panels; 8% |
| `--thread-red` | `#A63A32` | Basting thread, markers; ≤4% |
| `--pencil-grey` | `#5A5348` | Body text (7.4:1 on paper) |
| `--brass-pin` | `#B08A3C` | Pins, small accents; ≤3% |
Dark mode is the cloth itself: ground navy `#1A2438`, chalk text, pattern-paper cards. Chalk on navy passes body contrast; thread-red is marker-only.

## 3. Typography
Display: Playfair Display (fashion serif) for garment names. Body: Inter 16px/1.65. Measurements: IBM Plex Mono 13.5px, always with unit and fraction style ("38½ in"). Scale 12/16/20/28/42/64. Pattern labels: 11px uppercase +0.18em with piece number ("PIECE 3 — FRONT"). Italic for fitter's notes.

## 4. Layout language
Pattern-piece layout: sections are irregular-edged panels (clip-path with notches) laid on the paper ground, grain-line arrows indicating reading direction. 12-column grid beneath; pieces span 5–8 columns, offset like a lay plan. Whitespace is offcut paper — shaped, deliberate. Seams between sections are dashed basting lines in thread-red at 40%.

## 5. Full motion system
- **Chalk-draw reveals:** headlines are outlined by a chalk stroke (SVG dash) then fill, 800ms; body copy fades up 16px, 500ms, stagger 70ms.
- **Cutting scrub:** pinned 130vh; shears travel a chalk line scrubbed by scroll, the pattern piece separates and the section opens.
- **Parallax:** pattern pieces 0.96×/1.0×; tape-measure strip 0.9×.
- **Counters:** garments cut, fittings held — mono count 1000ms from measurement book.
- **Marquee:** cloth names ticker ("Worsted · Flannel · Hopsack"), 50s linear.
- **Micro-interactions:** buttons pin down (scale .98, pin dot appears, 150ms); hover lifts a pattern piece corner 4px; links underline as basting stitches drawing in.
- **Page transition:** pattern flip — page turns like paper on the table, 550ms.
- **Progress:** tape measure unrolls along the top, centimetres marking progress.

## 6. Signature elements
### 6.1 Pattern-piece sections
Clip-path panels with notches, grain arrow, piece label. Motion: chalk outline draws on entry, then content. Fallback: plain rectangle panel, label retained. Merges: each section literally is a piece of the garment the page describes. Budget: CSS clip-path + one SVG stroke.
### 6.2 Cutting-table hero
Cloth panel (navy) with chalk headline outline drawing in; shears SVG rests at line start, travels on scroll scrub. Reduced: headline filled, shears parked. Mobile: unpinned, chalk draw only.
### 6.3 Measurement form
Form as measurement book page: fields with mono units, fraction picker, posture notes. Validation in fitter's pencil: "Chest reads small against shoulder — re-measure?" Submit pins the page (pin dots at corners). Reduced: pins static.
### 6.4 Fitting timeline
Three fittings as basted stages: basted (dashed), forward (half-solid), finished (solid seam) — progress shown by seam style, with dates from the book. It is the order status, not decoration.
### 6.5 Cloth swatch listing
Garments/cloths as pinned swatches with pattern labels; filter by weight slides swatches along the table (FLIP 400ms). Hover: corner lift + thread-red basting outline. Empty: bare table, "No cloth at that weight — try 280g."
### 6.6 Tape-measure progress
Top tape unrolls with scroll, cm marks and a brass end tab. Reduced: static tape at full length. Hidden <768px except tab.
### 6.7 Chalk navigation
Nav items chalk-underlined on cloth strip; active item's line is solid, others dashed. Focus: chalk outline 2px dashed offset.

## 7. Page application map
Home: cutting-table hero, pattern pieces, cloth swatches. Listing: swatch table + weight filters. Detail: garment as assembled pieces, measurement table. About: the cutting room, master tailor's book. Booking/order: measurement form + fitting timeline. Care guide: pressing instructions as pattern notes.

## 8. Worked example — hero
Pattern-paper ground. Navy cloth panel right two-thirds. Chalk outline draws "Cut for one person." over 800ms, fills chalk-white; mono label "PIECE 1 — FRONT". Shears travel the chalk line as the reader scrolls the pinned scene; the front piece separates 24px, revealing the first fitting date from the book beneath. Counter: 1,940 garments cut. No-JS: filled headline, piece separated, dates shown.

## 9. Anti-slop
Runway glamour stock (cure: table, chalk, book). Gold script logos (cure: Playfair + mono measures). "Luxury redefined" copy (cure: weights, fittings, dates). Scissors emoji/icon fonts (cure: one drawn shears SVG, used once). Fake "only 2 slots" (cure: fitting book or silence).

## 10. Quality gate
- [ ] Every measurement/date traces to the measurement book.
- [ ] Chalk draws watchdogged 1000ms; text never left as outline only.
- [ ] Clip-path panels keep text inside safe area at all breakpoints.
- [ ] Reduced/no-JS: pieces assembled, headline filled, form usable.
- [ ] System cursor; corner lifts transform-only.

## 11. Components, voice, scroll map, budget, build order
Buttons: navy fill, paper text, pin press. Inputs: book-ruled, mono units. Badges: pattern-label tags. Modals: pattern piece enlarged on paper. Voice: cutter-plain — "Stand how you stand. We'll cut for that." Errors as re-measure requests. Scroll map: cutting hero → pieces → swatches → fitting timeline → measurement form → footer label. Budget: ≤450KB, cloth texture ≤80KB, parallax first cut. Build order: book data → pieces → hero cut → swatches → form → static pass → gate. Breakpoints: ≥1200px pattern pieces offset across the lay plan; 768–1199px pieces span wider with reduced offset; <768px pieces become full-width panels, clip-path notches simplified to a single notch, tape progress reduced to its brass tab. Edge cases: measurements entered in centimetres convert and display both units in mono, fractions preserved; a garment with no fitting slots left shows the next season's book opening date from the record instead of a dead-end message.
