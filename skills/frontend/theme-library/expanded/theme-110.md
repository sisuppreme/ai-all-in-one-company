# 110. The Mountain Refuge Hut Book — Expanded

## 1. Concept & world
A high mountain refuge: stone walls, a wood stove, bunks, and the hut book by the door where every party signs in — names, route, weather, soup rating. The page is that book, kept honestly at altitude. **One law:** sign in truthfully; every entry states route, party, and conditions. **Declared record:** the hut book (date, party size, route, beds taken); every availability figure and total derives from it. Best for mountain huts, lodges, trail associations, expedition logistics, rural stays. Not for urban hotels or luxury resorts — earned rest is the luxury here.

## 2. Palette
| Token | Hex | Role / ratio |
|---|---|---|
| `--stone` | `#4A4640` | Frames, headings; 14% |
| `--hut-book` | `#F3ECDC` | Page ground; 58% |
| `--stove-orange` | `#D96C27` | Warmth, primary action; ≤6% |
| `--alpine-blue` | `#33566E` | Routes, links; 10% |
| `--pencil` | `#3B362E` | Body text (10.6:1) |
| `--weather-red` | `#A63D2A` | Storm warnings only; ≤2% |
Dark mode is the hut at night by stove light: ground `#221D16`, book-cream text, orange unchanged. Weather-red never decorates; it warns.

## 3. Typography
Display: Newsreader 600 — book serif for hut and route names. Body: Source Sans 3, 16.5px/1.65. Data: IBM Plex Mono 13.5px for altitudes, distances, bed counts ("2,412 m", "6 beds"). Scale 12/16/20/27/40/60. Book entries: italic for party notes. Altitudes always with unit and comma; grades stated ("T3") with plain-language gloss.

## 4. Layout language
Hut-book layout: ruled entry rows as the base grid; sections are book spreads with a centre spine rule on desktop. Route content follows an ascent profile: sections climb (increasing left offset) toward the summit section, then descend to booking. Whitespace is blank book lines — ruled, expectant. Density: sparse hero (the view), dense book tables.

## 5. Full motion system
- **Entry reveals:** rows write in left-to-right (clip reveal) 600ms, stagger 70ms, like a hand filling the book; headings fade up 14px.
- **Ascent scrub:** pinned 140vh; scroll climbs a route profile line, altitude counter rises to hut height, weather icons pass, ending at the hut door and headline.
- **Parallax:** ridge layers 0.85×/0.95×, book content 1.0×; stove glow breathes opacity 0.9–1.0, 5s.
- **Counters:** beds tonight, parties this season — mono count 1000ms from hut book.
- **Marquee:** route names with altitudes ticker, 55s linear.
- **Micro-interactions:** buttons press like a stamp (scale .97, 140ms); hover warms a row's left edge stove-orange; bunk selector cells fill like occupied beds.
- **Page transition:** book page turn — corner lift and sweep 550ms.
- **Progress:** altitude marker climbs the left margin profile with scroll.

## 6. Signature elements
### 6.1 Hut-book table
Entries as ruled rows: date, party, route, beds, note in italic. Tonight's row highlighted with stove-orange edge; full nights stamped "FULL — 24/24". Data from hut book only. Screen readers: real table. Reduced: static rows.
### 6.2 Ascent profile hero
SVG route profile with altitude counter scrubbed as in §5; hut marked at summit with lit window. Fallback: complete profile, hut lit, headline present. Mobile: unpinned profile, counter at final altitude. Budget: SVG stroke + transforms.
### 6.3 Bunk selector
Booking grid of bunk cells (real bed count from book); taken bunks filled stone, chosen bunks orange; keyboard navigable, aria-labelled "Bunk 7, lower, free". It books actual beds, not abstract rooms.
### 6.4 Weather board
Conditions panel: wind, temperature, visibility, updated timestamp from record; stale (>6h) shows "last noted" honestly; storm state uses weather-red with plain instruction. Never invents a forecast.
### 6.5 Sign-in form
Booking as hut-book sign-in: party name, size, route in, soup option; submit writes the entry into the book table live (row writes in) and stamps "SIGNED IN". Errors warden-plain: "Party of 9 needs two entries — bunks are in sixes."
### 6.6 Route cards
Approach routes as book-margin cards: distance, ascent, grade, time, last party's note. Hover: profile mini-line draws. Closed routes stamped with reason and date from record.
### 6.7 Stove footer
Footer by stove light: beds tonight, warden's name, season dates, emergency number prominent. No glow effects over the emergency line.

## 7. Page application map
Home: ascent hero, hut book, weather board. Listing: route cards / hut network entries. Detail: single route with profile and recent entries. About: hut history from old books. Booking: bunk selector + sign-in form. Safety: weather board expanded, turnaround rules.

## 8. Worked example — hero
Book-cream ground, ruled lines faint. Mono label "REFUGE — 2,412 M — 24 BEDS". Headline writes in: "Sign the book. / Soup's on." Scroll climbs the profile: altitude counter rises 1,180→2,412 m, route line draws, hut window lights at summit; below, tonight's book row glows: "Party of 4 — via Col route — 4 beds". Counter: 19 of 24 beds taken (book). No-JS: full profile, lit hut, same row.

## 9. Anti-slop
Summit-stock hero photos with lens flare (cure: profile line, book, weather). "Conquer the mountain" copy (cure: routes, grades, soup). Rustic wood-texture backgrounds (cure: ruled paper, stone frames). Fake availability urgency (cure: book counts). Weather widgets with invented forecasts (cure: noted conditions + timestamp).

## 10. Quality gate
- [ ] Every bed count/entry traces to the hut book; totals re-add.
- [ ] Write-in reveals watchdogged 850ms; no row left blank.
- [ ] Weather data timestamped; stale data labelled, never refreshed by invention.
- [ ] Reduced/no-JS: profile complete, book readable, booking usable.
- [ ] System cursor; stove breathing opacity-only, paused off-screen.

## 11. Components, voice, scroll map, budget, build order
Buttons: stove-orange, cream text, stamp press. Inputs: ruled book lines, mono data. Badges: FULL/route stamps. Alerts: weather board style. Voice: warden-plain — "Boots off at the door. Dinner at seven." Errors give the house rule and the fix. Scroll map: ascent hero → book → routes → weather → sign-in → stove footer. Budget: ≤400KB, SVG-first, parallax first cut. Build order: hut-book data → table → profile → bunk selector → form → static pass → gate. Breakpoints: ≥1200px book spreads with centre spine and climbing offsets; 768–1199px offsets reduce, spine rule dropped; <768px single ruled column, ascent profile unpinned, bunk selector grid wraps to four cells per row with labels intact. Edge cases: a party larger than remaining beds is offered the waitlist entry in the book with its position stated, never an overbooking; route cards for closed routes remain visible with reason and date, because turning back is information too.
