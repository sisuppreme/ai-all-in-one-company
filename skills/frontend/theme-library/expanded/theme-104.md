# 104. The Signal Box at Dusk — Expanded

## 1. Concept & world
A railway signal box at last light: a row of lever frames, block instruments with bells, a track diagram above the windows, the signaller's register open. The page runs on interlocking logic — nothing moves until the route is set and locked. **One law:** sequence is safety; every transition respects order — set, lock, clear. **Declared record:** the train register (times, headcodes, routes); every time and status derives from it. Best for logistics, scheduling, infrastructure, operations tools, heritage rail. Not for spontaneous, playful, or luxury brands — this world is procedural and proud of it.

## 2. Palette
| Token | Hex | Role / ratio |
|---|---|---|
| `--dusk` | `#1D2733` | Ground; 56% |
| `--lever-red` | `#C0392B` | Stop / primary danger-action; ≤6% |
| `--signal-green` | `#2E9E5B` | Clear / go states; ≤6% |
| `--lamp-amber` | `#E8A33D` | Caution, focus ring; ≤4% |
| `--diagram` | `#E9E4D8` | Track-diagram paper, cards; 20% |
| `--ink` | `#161D26` | Text on diagram (12.4:1) |
Light mode is the box at noon: ground `#E9E4D8`, dusk becomes text, signal colours deepen 15% for contrast. Red/green never encode meaning alone — always paired with label and position.

## 3. Typography
Display: Oswald (condensed, sign-painted) for headings and headcodes. Body: Inter 16px/1.6. Data: IBM Plex Mono 13.5px for times and register entries; times always 24h "18:42". Scale 12/16/19/25/36/54. Labels: 11px mono uppercase +0.18em, like lever plates. Headcodes uppercase mono ("2K47").

## 4. Layout language
Track-diagram layout: content follows horizontal routes across a 12-column grid; sections are "roads" separated by diagram lines with pointwork junctions where content branches. A persistent left rail holds the lever frame (navigation). Density: diagram-sparse hero, register-dense tables. Whitespace is the cess beside the track — clear, purposeful, never cluttered with ballast decoration.

## 5. Full motion system
- **Lever-pull reveals:** sections enter as levers pulled: translateY 28px with resistance easing `cubic-bezier(.5,0,.15,1)` 600ms, ending in a 2px settle click.
- **Route-setting scrub:** pinned 140vh; scroll sets points, locks the route (line turns diagram-white), then the signal clears red→amber→green and content departs.
- **Parallax:** diagram layers 0.9×/1.0×; distant signals 0.8×.
- **Counters:** trains signalled today, minutes of delay — mono count 1000ms from register.
- **Marquee:** departure ticker of headcodes/times, 55s linear, pauses on hover.
- **Micro-interactions:** buttons travel like levers (translateY 3px, shadow collapses, 150ms); toggles are two-position with detent; hover lights a lamp dot amber.
- **Page transition:** signal sequence — red, amber, green dots 120ms apart, then wipe.
- **Progress:** a train describer dot advances along the top diagram line.

## 6. Signature elements
### 6.1 Lever-frame navigation
Left rail of numbered levers (SVG handles); active lever is pulled (rotated 32° toward viewer, plate lit). Clicking animates the pull 350ms before navigation. Mobile: rail becomes top bar, levers become plates. Reduced: instant state change, plate still lit. Merges: navigation is route-setting; order of levers is order of sections.
### 6.2 Track-diagram hero
SVG diagram of the site's own structure as routes and platforms; hover a platform to see its departures (real links). Scrub sets the route as in §5. Fallback: all routes drawn, signal green. Budget: one SVG, transform/opacity only.
### 6.3 Block-instrument status cards
Status shown as instrument faces: needle to LINE CLEAR / TRAIN ON LINE with bell icon state. Data from register; stale data (>5min) shows amber "NO BELL — check register". Reduced: needle static at correct reading.
### 6.4 Register table
Train register as ruled ledger: time, headcode, route, remarks in pencil italic. New entries type in mono, 30ms/char, only when genuinely new. Sorting slides rows like entries re-ruled. Screen readers: real table.
### 6.5 Signal aspect badges
Status badges are two-lamp signals: red over green, lit lamp full, unlit at 18%. Always with text label. Used for availability, build status, open/closed — never decorative.
### 6.6 The bell code form
Multi-step form as bell codes: each step rings its code (visual bell swing 400ms, no audio by default), progress shown as codes sent ("3–1 received"). Errors: "Code not understood — send again" with field highlighted amber. Reduced: codes listed statically.
### 6.7 Dusk footer
Footer is the box windows at night: lit panes, register closed line "Last train 23:58 — box closed", next opening time from register. No fake live clock unless data is live.

## 7. Page application map
Home: diagram hero, instrument cards, register. Listing: departures board from register. Detail: single route diagram + its register entries. About: the box's history, lever by lever. Booking/contact: bell-code form. Status page: block instruments full-screen.

## 8. Worked example — hero
Dusk ground. Mono label "BOX No. 4 — UP & DOWN MAIN". Headline lever-reveals: "Nothing moves / until the route is set." The diagram draws itself (stroke 900ms), points swing, route locks white, signal clears to green, and the 18:42 departure row slides in from the register with headcode 2K47. Counter: 96 trains signalled today. No-JS: diagram complete, signal green, register full.

## 9. Anti-slop
Steam-train nostalgia clip-art (cure: diagram, levers, register — the working box). Red/green as decoration (cure: aspects mean state, with labels). Fake live times (cure: register or "box closed"). Choo-choo copy (cure: procedural plainness). Brass-and-leather luxury styling (cure: painted wood, enamel plates).

## 10. Quality gate
- [ ] Every time/status traces to the train register; stale data flagged amber.
- [ ] Colour never alone: every aspect has label + position.
- [ ] Lever reveals watchdogged 850ms; route scrub has final-state fallback.
- [ ] Reduced/no-JS: route set, signal clear, register readable.
- [ ] System cursor; no audio without explicit opt-in.

## 11. Components, voice, scroll map, budget, build order
Buttons: diagram fill, ink text, lever travel. Inputs: register-ruled, mono. Alerts: aspect badges + text. Modals: instrument face enlarged. Voice: signaller-plain — "Route set. You're clear to the junction." Errors procedural, never apologetic theatre. Scroll map: diagram hero → instruments → register → lever story → bell form → dusk footer. Budget: ≤420KB, SVG diagram ≤60KB, parallax first cut. Build order: register data → diagram → levers → instruments → form → static pass → gate.
