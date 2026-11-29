# Teaser, 15.0 s, three aspects from one timeline — Inkuno retheme plan (docs only)

Read `direction.md` first. One shared timeline module (all times below) and one score WAV
(`score.md` §5.3); three compositions differ only in layout. **Status: retheme plan**
(2026-11-29) — the times below are the hoocode take's grid (unchanged); copy, cues and colours
are Inkuno's. Not yet rebuilt: regenerate `v2/recording/cues.json` from the Inkuno take, then
`python3 v2/teaser15/build.py` (rebuild steps: `v2/teaser15/README.md`) to rewrite the numbers.

- 9:16 1080x1920 → `out/v2/inkuno-teaser-9x16.mp4`
- 1:1 1080x1080 → `out/v2/inkuno-teaser-1x1.mp4`
- 16:9 1920x1080 → `out/v2/inkuno-teaser-16x9.mp4`
- posters (frame 0) → `out/v2/inkuno-teaser-<aspect>-poster.png`

Footage (planned): `out/v2/inkuno-v2-4k.mp4` (3840x2160, 30 fps, ~30 s) — a real Mac window
capture of the Inkuno GPUI window (Dark `#1C1C1E`) at 4K/30, replacing the old terminal-grid take.
Footage times are clip seconds from `v2/recording/cues.json` (re-derived from the Mac take);
`v2/teaser15/build.py` turns them into in-points so each cue's first frame lands on its beat, and
writes `v2/teaser15/events.json` from the same numbers.

Grid: 120 BPM, a 2-beat pickup (0.0–1.0), then 7 bars; bar N starts at 1.0 + (N-1) x 2.0 s.
Must read with sound off (social autoplay): every beat has its word on screen.

## 1. Timeline (shared; times = grid, footage refs = hoocode take, regenerate)

| Time | Bar.beat | Beat | Content | Footage (clip in-point, speed) | Audio (SFX from events.json) |
|---|---|---|---|---|---|
| 0.0–1.0 | pickup | WORDMARK | Wordmark text `inkuno` (lowercase, Inter 800) types over the GPUI Dark field; blue diamond over the dotted `i` lights at **0.5** with glow 18 → 8 px. Fully drawn on frame 0 (poster), diamond dim. Linear drift 1.0 → 1.035. | none | music: reverse swell; `blip-eye` 0.5 |
| 1.0–3.0 | 1.1 | **Write.** | 1.0 hard cut: beat slams (on screen from the downbeat frame, scale 1.12 → 1.0, 0.25 s expo.out), label `01 / 04`, window. Camera cuts in at 0.94 and pushes to 1.0 over 1.0–1.5 (power3.out). Styled title `# Trip plan` appears at 1.2; the checklist renders styled **1.5** and brackets snap on it (1.5). The outline streams on under the fixed panel. | panel cue lands on 1.5, 1.0x | music: sub hit, motif D5 |
| 3.0–5.0 | 2.1 | **Ask.** | 3.0 cut: `Ask.`, `02 / 04`; pending card is already up (`inkuno write Trip plan --author agent`, proposed text, `accept · reject`). Push 3.0–3.5; brackets on the pending header at 3.5. **4.5**: chip `accept` slams in over the window's bottom-right corner, presses, blue diamond micro-spark. **4.6**: the card leaves in the footage, brackets off. 4.8–5.0 hold. | draft cue lands on 4.6, 1.0x; still hold 4.8–5.0 | `blip-card` 3.0; `key-press` + `spark-micro` 4.5; music: motif F#5, kick/hats/clap |
| 5.0–7.0 | 3.1 | **Approve.** | Pending → accepted. 5.0 cut: `Approve.`, `03 / 04`; the window holds the pending list (`2 changes waiting`) with brackets on the pending title, and the status chip reads `● 2 waiting` (dim). **5.467**: the accept lands live, `rev 3 saved`, versions row; brackets off; the chip flips to `◆ kept · 0 waiting` (signal, diamond pop). 5.6–6.0 push in 1.15x (left edge fixed) onto the versions row; brackets on `rev 3 saved` at **6.0**. 6.9375–7.0 freeze (short air gap). | still (first frame after accept) 5.0–5.467; versions cue, 1.0x, 5.467–6.9375; still 6.9375–7.0 | `blip-card` 5.0; `glitch-tick` 5.467; music: motif A5, A7sus4 → A7, snare roll 6.0–6.9375, short gap 6.9375–7.0 |
| 7.0–9.0 | 4.1 | **Keep.** | 7.0 cut (the drop): `Keep.`, `04 / 04`; `● kept · 4 beats · 0 lost · …s` is on screen on the first frame, with the ticked checklist and the sync row `git status: clean`. Push 7.0–7.5; brackets on `● kept` at 7.5. | keep cue on 7.0, 1.0x | `chime-landed` 7.0; music: DROP sub hit, motif B5; sting pre-suck 8.5–9.0 |
| 9.0–11.0 | 5.1 | SPARK | 9.0 cut to the field: blue diamond centre, arcs draw and kiss; **spark at 9.0**: diamond 0 → 1.0 (back.out(2.2), peak about 1.18) over 0.30 s, glow on the diamond 0 → 24 → 8 px; arcs draw 9.05–9.40. Drift 1.0 → 1.03. **9.5**: tagline rises in (28 px, 0.45 s expo.out). | none | `spark-sting` 9.0 |
| 11.0–13.0 | 6.1 | LOCKUP | 11.0 cut: Inkuno wordmark lockup draws; diamond pops 0.4 → 1.0 (11.0–11.3), arc draws 11.0–11.25, tagline rule and `inkuno` fade up 11.05–11.45. Cursor: on 11.5–12.0, rests while the install line types, on 13.5–14.0, solid from 14.0. 11.5: sub-line rises in. 11.9: install box fades in (0.1 s); 12.0–12.867: the command types, 44 chars on 27 frames (char k on frame 360 + ⌊27k/44⌋), blue block cursor after it. | none | `key-tick-soft` one per char at its frame (score.py keeps 27, one per frame); music: Gmaj9 → Asus2 |
| 13.0–15.0 | 7.1 | END | 13.0: `Linux x64 · macOS 11+ · MIT` and `v0.0.19` fade in (0.3 s); the lockup's diamond pulses 1.0 → 1.35 → 1.0; install cursor off. Frame 14.967 = complete end card. | none | `spark-micro` 13.0; music: Dmaj9 add9, fade 13.5 → 14.95, zeros to 15.0 |

Copy (exact):

- Beats: `Write.` `Ask.` `Approve.` `Keep.` (full stop `#3A85F7`)
- Step labels: `01 / 04` … `04 / 04` (JetBrains Mono, `#737477`)
- Chips: `accept` + `accept all`, `resolve`, `reject`
- Tagline (9.5): "You + Agents, nothing applied without your say-so."
- Sub-line (11.5): "A fast, minimal note-taking app."
- Install (12.0): `$ cargo install --path crates/inkuno --locked`
- 13.0: `Linux x64 · macOS 11+ · MIT` and `v0.0.19`

## 2. Per-aspect layout (as built for the hoocode take; copy tokens swapped, geometry kept)

All positions are px at the delivery size, `(x, y, w, h)`. Footage window: `#1C1C1E`, 2 px
`#38393B` border, radius 20, 16 px inset, footage area `#1C1C1E` with radius 6, `overflow: hidden`,
shadow `0 40px 120px rgba(0,0,0,.55)`. Beat: Inter 800, tracking -0.04em, full stop `#3A85F7`.
Step label: JetBrains Mono 500, `#737477`, +0.12em. Chip: `#1C1C1E`, 2 px `#38393B`, radius 12; key
word JetBrains Mono 700 `#3A85F7`; label JetBrains Mono 500 `#737477`. Brackets: 28 px arms,
3 px `#3A85F7`, glow `rgba(58,133,247,.40)`, 14 px / 5 px padding around the cue's cells.
Geometry (boxes, crops, pushes) is unchanged; only tokens and copy move.

### 9:16 (1080x1920)

Key copy stays within y 250–1520 (platform UI above and below); sides 64–72.

| Element | Box | Notes |
|---|---|---|
| Wordmark group (0–1 s) | wordmark 560 px wide from y 470; tagline centred below | `inkuno` Inter 800 96 px; tag Inter 500 34 px. Group spans y 470–1180. |
| Beat | x 68, top 250 | 200 px. |
| Step label | right-aligned at x 1008, top 318 | 28 px (beside the beat, not under it). |
| Footage window | (40, 490, 1000, 1030) | inner 964 x 994, bottom at 1520. Shows the title/checklist rows at about 30 px, pending/versions rows about 36 px. |
| Chip | right edge 1056, top 1380, h 132 | chip mono 700 40 px; over the window's bottom-right corner; bottom 1512. |
| Diamond | 860 wide at (110, 470) | |
| Tagline | (64, 1010, 952) centred | Inter 700 84 px, 2 lines. |
| Lockup | 980 wide at (50, 420) | End-card group spans y about 500–1250, optically centred in the safe zone. |
| Sub-line | centred, top 744 | Inter 500 46 px `#737477`. |
| Install box | (64, 860, 952) | Mono 500 40 px, 1 line + wrap. |
| platforms / version | centred, top 1146 / 1204 | mono 32 px `#737477` / 40 px `#3A85F7`. |

### 1:1 (1080x1080)

5% margins (54 px).

| Element | Box | Notes |
|---|---|---|
| Wordmark group | wordmark 380 wide from y 262; tagline below | name 72 px, tag 28 px. |
| Beat | x 56, top 50 | 150 px. |
| Step label | right-aligned at x 1026, top 110 | 24 px. |
| Footage window | (54, 236, 972, 790) | inner 936 x 754. |
| Chip | right edge 1004, top 900, h 116 | chip 34 px. |
| Diamond | 620 wide at (230, 250) | |
| Tagline | (60, 640, 960) centred | Inter 700 64 px, 2 lines. |
| Lockup | 760 wide at (160, 206) | |
| Sub-line | centred, top 476 | 36 px. |
| Install box | (64, 576, 952) | mono 27 px, 1 line. |
| platforms / version | centred, top 802 / 856 | 27 px / 30 px. |

### 16:9 (1920x1080)

Title-safe 96 px sides, 54 px top/bottom.

| Element | Box | Notes |
|---|---|---|
| Wordmark group | wordmark 440 wide, tagline to its right, centred row at y 330 | name 136 px, tag 42 px. |
| Beat | x 92, top 384 | 176 px. |
| Step label | (98, 600) | 24 px. |
| Footage window | (760, 72, 1064, 936) | inner 1028 x 900. |
| Chip | right edge 1856, top 892, h 128 | chip 38 px. |
| Diamond | 760 wide at (580, 200) | |
| Tagline | (96, 700, 1728) centred | Inter 700 80 px, 1 line. |
| Lockup | 1000 wide at (460, 170) | |
| Sub-line | centred, top 540 | 44 px. |
| Install box | (236, 650, 1448) | mono 34 px, 1 line. |
| platforms / version | centred, top 830 / 884 | 30 px / 34 px. |

## 3. Footage crops (regenerate from the Inkuno take; hoocode-take geometry below is reference)

Same crop contract as the hoocode take: four punch-ins (title/checklist, pending card, versions
row, keep row), window never more than half empty, chips over the window's bottom-right corner,
brackets riding inside the push. Re-derive the cell grid from the Inkuno recording (font, rows,
cue rows in `cues.json`) and rewrite `teaser.js` `SHOTS` — do not reuse the hoocode cell numbers.

## 4. Notes

- The teaser has no blue-tension beat of its own: 15 s fits one idea per bar; the
  pending → accepted turn (bar 3) is the tension → release.
- Frame 0 is the poster on most platforms: the wordmark must be fully drawn at frame 0
  (diamond dim is fine).
- The beat, label and window positions are the same for all four acts within an aspect: only
  content changes, so the cuts read as one rhythm.
- No window frame is more than about half empty.
