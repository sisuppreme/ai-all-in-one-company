# 109. The Night Market Lantern Row — Expanded

## 1. Concept & world
A night market lane after rain: lantern strings overhead, stall awnings, steam over grills, handwritten price cards, crowds moving stall to stall. The page is the lane — you walk it, stalls on both sides, everything lit warm against blue night. **One law:** every stall must earn its lantern; light marks what is open and real. **Declared record:** the stall register (stall, pitch number, opening nights, signature dish); every listing and time derives from it. Best for food markets, festivals, street-food brands, city guides, event line-ups. Not for quiet luxury or B2B software — abundance and appetite are the point.

## 2. Palette
| Token | Hex | Role / ratio |
|---|---|---|
| `--night-lane` | `#141B2E` | Ground; 50% |
| `--lantern-amber` | `#F2A93B` | Lantern light, primary accent; 10% |
| `--awning-red` | `#C2452D` | Stall awnings, action; 8% |
| `--steam` | `#EDE6D6` | Text on night (12.2:1); 20% |
| `--jade-sign` | `#2E7D6B` | Secondary signs; 6% |
| `--price-card` | `#FFF6E0` | Card surface, ink text; 16% |
Light mode is market morning (setup hour): ground `#F4EDE0`, night becomes text, lantern amber deepens to `#B97A14`. Amber on night is display/label only; body text is steam.

## 3. Typography
Display: Archivo Black / Archivo 800 tight — hand-painted sign energy, sentence case. Body: Inter 16.5px/1.6. Prices/pitches: IBM Plex Mono 14px ("PITCH 17", "RM 8"). Scale 12/16/20/28/42/66. Stall signs: uppercase +0.06em; price cards mono. Never faux-"Asian" display fonts — signs are painted Latin and real local script where the market uses it, set properly.

## 4. Layout language
Lane layout: a central walking column with stalls alternating left/right (offset 7/5 grid), lantern strings spanning section tops. Listing pages are pitch rows: numbered stalls in strict sequence. Density is market-dense in listings, breathing room at lane junctions (hero, conversion). Whitespace is wet pavement reflecting light — dark, glossy, never empty grey.

## 5. Full motion system
- **Lantern-light reveals:** stalls fade up 20px while their lantern brightens (radial glow opacity), 650ms ease-out, stagger 80ms down the lane.
- **Lane walk scrub:** pinned 140vh hero; scroll moves viewpoint down the lane, lantern strings parallax past, stalls pass left/right, ending at the featured stall.
- **Parallax:** lantern strings 0.8×/1.15× by depth, steam layers 0.9× (≤3 blurred shapes), stalls 1.0×.
- **Counters:** stalls tonight, dishes served — mono count 1000ms from register.
- **Marquee:** tonight's specials ticker strung like a banner, 45s linear.
- **Micro-interactions:** buttons swing gently like hanging signs on hover (rotate 0.8°, origin top, 300ms); stall cards lift 3px and lantern glow intensifies; price tags flip on hover to show portion size.
- **Page transition:** lantern string sweep — lights pass across 500ms.
- **Progress:** lanterns along the top string light one by one with scroll.

## 6. Signature elements
### 6.1 Lantern-string header
SVG catenary strings with lanterns; lit count = scroll progress; tonight's open stalls keep lanterns lit in listing view. Reduced: all lanterns lit, static. Budget: one SVG, opacity only. Merges: light literally means open.
### 6.2 Stall cards
Awning header (striped, stall's colour), pitch number, signature dish, price card, opening nights from register. Closed tonight: lantern dark, card dimmed 55%, "back Friday" label. Hover lift + glow. Mobile: full-width stalls, awning retained.
### 6.3 Lane-walk hero
Pinned scrub as in §5 with featured stall reveal. Fallback: featured stall framed by lantern strings, headline present. Mobile: unpinned, single stall hero. Budget: transforms only, steam shapes capped.
### 6.4 Price-card menu
Menu as pinned price cards in rows; sold-out items get a diagonal "FINISHED" card overlay with time from register. Prices mono, portions stated. It is the real menu, not a styled list.
### 6.5 Steam ambience
≤3 soft blurred shapes rising over grill sections, 8s loop, opacity ≤0.18, paused off-screen, removed <768px and under reduced motion. Never over text.
### 6.6 Pitch application form
Vendor/booking form as pitch application: pitch map picker (numbered grid from register, taken pitches dark), nights selector, submit hangs your sign (swing-in 400ms). Errors: "Pitch 17 is taken Fridays — try 19." Reduced: sign appears static.
### 6.7 Closing-time footer
Footer dims lantern by lantern to a single lit stall: last stall open, closing time from register, lane map link. No fake "open now" without register times.

## 7. Page application map
Home: lane-walk hero, stall lane, specials banner. Listing: pitch rows + night filters. Detail: stall front, price-card menu, pitch location. About: the lane's history, stallholder portraits. Events/booking: pitch application. Guide: lane map with numbered pitches.

## 8. Worked example — hero
Night-lane ground, lantern strings overhead. Mono label "TONIGHT — 43 STALLS LIT". Headline lantern-reveals: "Follow the light. / Eat standing up." Scroll walks the lane: strings parallax past, stalls pass, viewpoint settles at Pitch 17, steam rising, price card "CHAR KWAY TEOW — RM 8" flipping to portion on hover. Counter: 43 stalls tonight (register). No-JS: featured stall, strings lit, same count.

## 9. Anti-slop
Generic neon "street food" gradients (cure: lantern amber, awning red, night blue — three colours, earned). Faux-exotic fonts and clip-art dragons (cure: painted signs, real script set properly). Stock crowd photos (cure: stalls, price cards, pitch numbers). Fake "open now" (cure: register nights/times). Emoji food (cure: none).

## 10. Quality gate
- [ ] Every stall/time/price traces to the stall register.
- [ ] Lantern reveals watchdogged 900ms; closed stalls still readable.
- [ ] Amber never carries body text on night ground.
- [ ] Reduced/no-JS: lane lit, stalls complete, form usable.
- [ ] System cursor; steam capped, paused off-screen, never over text.

## 11. Components, voice, scroll map, budget, build order
Buttons: awning-red, steam text, sign swing. Inputs: price-card paper, mono. Badges: pitch-number tags. Modals: stall front enlarged. Voice: stallholder-plain — "Wok's hot. Two minutes." Errors suggest the next pitch. Scroll map: lane hero → stalls → specials → history → pitch form → closing footer. Budget: ≤500KB, imagery ≤130KB each, steam first cut, parallax second. Build order: register → stalls → lantern strings → lane scrub → form → static pass → gate. Breakpoints: ≥1200px stalls alternate down the lane; 768–1199px alternation softens to a two-column pitch grid; <768px single stall column, lantern strings reduce to one catenary, lane-walk hero unpinned. Edge cases: a stall closed for weather keeps its pitch with a dated note from the register rather than disappearing, so regulars can plan; price cards with long dish names wrap to two lines at full size, never abbreviating the dish into initials.
