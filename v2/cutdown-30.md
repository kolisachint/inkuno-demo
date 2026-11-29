# Cutdown, 30.0 s, 1920x1080, 30 fps — Inkuno retheme plan (docs only, not yet built)

Same grid, look and footage contract as `trailer-60.md` (read it first; shot styles, plates,
accept chips, brackets, card layouts and the camera-rect convention are defined there).
120 BPM, 15 bars, bar N starts at (N-1) x 2.0 s. The cutdown keeps the pending-accept arc and
shows three feature cards. Its score is its own arrangement (`score.md` §5.2), not a cut of the
60 s mix.

**Status: retheme plan** (2026-11-29). Footage is a real Mac window capture at 4K/30 (GPUI Dark
`#1C1C1E`), replacing the hoocode take's terminal-grid geometry. Clip-frame numbers below are the
hoocode take's and go stale on the re-record: regenerate `v2/recording/cues.json` from the Inkuno
Mac take, then regenerate `v2/cutdown30/edit.json` + `events.json` from it. Do not hand-edit timings.

## 1. Structure (planned)

| Bars | Time | Act | Score section |
|---|---|---|---|
| 1 | 0.0–2.0 | Wordmark + typed note title | OPEN |
| 2–3 | 2.0–6.0 | **Write.** | PLANS |
| 4–5 | 6.0–10.0 | **Ask.** CLI draft, pending (bar 5 ends with a short air gap) | ASKS, RISE |
| 6 | 10.0–12.0 | **Approve.** accept lands | DROP |
| 7 | 12.0–14.0 | **Keep.** versions + sync | DROP |
| 8 | 14.0–16.0 | "An agent's edits wait beside the note." | BREATH |
| 9–11 | 16.0–21.5 | Three feature cards (card 3 is 1.5 s) | FEATURES |
| 11–13 | 21.5–26.0 | Lockup (diamond on 22.0) + tagline | LOCKUP |
| 14–15 | 26.0–30.0 | Install card, end | END |

## 2. Shot list (planned; times = grid, footage refs = hoocode take, regenerate)

| # | Time | Visual | Footage (hoocode-take refs → replace) | Camera | Out | SFX |
|---|---|---|---|---|---|---|
| 1 | 0.0–2.0 | Wordmark text `inkuno` (Inter 800 72 px) types 0.40–1.83 at 30 ms/char; blue diamond over the dotted `i` lights on frame 2 (0.067); note title `# Trip plan` types under it (JetBrains Mono 500 48 px, top 640), blue cursor follows. | — | wordmark 1.00 → 1.04 | hard cut 2.0 | `blip-eye` 0.067; `key-tick` per frame of typing; `key-enter` 1.95 |
| 2 | 2.0–4.0 | Wide editor; `Write.` plate centred (1480, 300), 2.0–3.9. | TUI-drawn → panel lands (1x) | 1.0 → 1.03; 3.6 → 4.0 push to title `{1.8, 633, 780}` | — | `whoosh-in` 3.6 |
| 3 | 4.0–6.0 | Checklist renders styled; brackets on the title row 4.0–5.4. | panel lands (1x) | drift 1.03x | hard cut 6.0 | |
| 4 | 6.0–8.0 | Pending card (`inkuno write` proposal) with the diff above, cut in already zoomed; brackets on the pending header 6.0–7.0; `Ask.` plate centred (1500, 690), 6.0–7.4. Chip `accept` pressed on 7.5 (card resolves on that frame). | draft → pending (1.7x) → answered (0.47x) | `{1.5, 730, 700}`, drift 1.03x | hard cut 8.0 | `blip-card` 6.0; `key-press` + `spark-micro` 7.5 |
| 5 | 8.0–10.0 | Comment card; brackets on the passage 8.0–8.8. Chip `resolve` pressed on 9.25 (card gone on 9.267), held through the short air gap 9.9375–10.0. | comment (2x) → hold 9.25+ | `{1.7, 655, 742}`, drift 1.02x | **hard cut on the drop** 10.0 | `blip-card` 8.0; `key-press` + `spark-micro` 9.25 |
| 6 | 10.0–12.0 | **Blue.** `rev 3 saved` (right edge), brackets 10.0–10.5; `Approve.` plate centred (500, 380) 10.0–10.55; 10.6 → 11.6 pan left to `git status: clean`. | versions → git clean (0.72x) | `{2.0, 1440, 459}` → `{2.0, 570, 560}` | hard cut 12.0 | (music: DROP sub hit) |
| 7 | 12.0–14.0 | `● kept · 3 beats · 0 lost` line; brackets 12.0–13.25; `Keep.` plate centred (1460, 290) 12.0–13.9. | keep row (1x) | `{1.6, 690, 743}`, drift 1.02x | hard cut 14.0 | `chime-landed` 12.0 |
| 8 | 14.0–16.0 | Brand card: blue diamond, spark on 14.0; headline; accept-chip legend at 15.0 (as trailer shot 14). | — | static | hard cut 16.0 | `spark-sting-short` 14.0 |
| 9 | 16.0–18.0 | Feature card `02 / STYLED`: Styled as you type. / headings grow · bold renders · file stays plain | — | | cut | `card-tick` 16.0 |
| 10 | 18.0–20.0 | Feature card `06 / AGENTS` (wipe in): Agents on the command line. / read · new · edit · append · write | — | | cut | `card-tick` 18.0 |
| 11 | 20.0–21.5 | Feature card `08 / KEEP`: Versions and sync. / rev save · git or a cloud folder | — | | cut to black 21.5 | `card-tick` 20.0; (music: fill, short gap 21.9375–22.0) |
| 12 | 21.5–24.0 | Lockup builds over black (wordmark 21.5, diamond 21.6), **diamond spark on 22.0**, arc, tagline rule, `You + Agents…`, cursor (as trailer shot 24, shifted). | — | 1.00 → 1.02 | — | `spark-sting` 22.0 |
| 13 | 24.0–26.0 | Tagline at 24.0; 25.6 → 26.0 lockup moves up (centre y 250, 640 px), tagline out. | — | | — | |
| 14–15 | 26.0–30.0 | Install panel; tarball line (`curl -LO …/inkuno-linux-x86_64.tar.gz && tar -xzf … && sudo install inkuno /usr/local/bin/`) types 26.0–27.2; 27.5 `open …/inkuno-macos.dmg · cargo install --path crates/inkuno --locked`; 28.0 `Linux x64 · macOS 11+ · MIT · v0.0.19` + URL. Cursor glow pulse on 26.0, blinks on beats to 29.0, then solid. Last frame = complete end card. | — | static | none | `spark-micro` 26.0; `key-tick-soft` 26.0–27.2; music: final chord 26.0, silence by 29.95 |

## 3. Notes

- Retime note for the re-record: the pending-accept arc must land its answers on grid frames
  (7.5, 9.25); hold the second answer through the short air gap (9.9375–10.0) into the drop.
- Card 11 headline (the KEEP card) merges versions + sync because it is the only keep card. All
  three cards use verified claims (`direction.md` §6).
- Audio cue times above are absolute and will seed `v2/cutdown30/events.json` after the re-record.
