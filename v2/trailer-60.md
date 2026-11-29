# Trailer, 60.0 s, 1920x1080, 30 fps — Inkuno retheme plan (docs only, not yet built)

Read `direction.md` first. Grid: 120 BPM, bar = 2.0 s, bar N starts at (N-1) x 2.0 s. 30 bars.
Timing grid, camera grammar and pipeline are unchanged from the hoocode take; only the story,
copy and cue names are Inkuno's. Clip-frame numbers below are the hoocode take's and go stale on
the re-record: regenerate `v2/recording/cues.json` from the Inkuno take, then regenerate
`v2/trailer60/edit.json` + `events.json` from it. Do not hand-edit timings.

**Status: retheme plan** (2026-11-29). Footage `out/v2/inkuno-v2-4k.mp4` and the Inkuno
`v2/recording/cues.json` do not exist yet.

Footage (planned): `out/v2/inkuno-v2-4k.mp4` (3840x2160, 30 fps). Real Mac window capture of the
Inkuno GPUI window (Dark `#1C1C1E`) at 4K/30 — this replaces the hoocode take's 117x32 terminal-grid
geometry; the wide shot (1.0x) shows the whole Mac window; camera rects `{z, cx, cy}` as before. HyperFrames has no playback-rate
control, so the edit (cuts, speed ramps, holds) is baked frame-exact into a 4K plate
(`build.py --plate`); the composition only moves the camera over it.

"Clip f" = frame of the 4K clip (clip time = f / 30).

## 1. Structure (planned)

| Bars | Time | Act | Score section (`score.md`) |
|---|---|---|---|
| 1–2 | 0.0–4.0 | Cold open: wordmark, tagline, typed note title | INTRO, TYPE |
| 3–4 | 4.0–8.0 | **Write.** | PLANS |
| 5–8 | 8.0–16.0 | **Ask.** CLI draft, `write` proposes | ASKS |
| 9–11 | 16.0–22.0 | **Approve.** pending card, comment, accept | RED, RISE |
| 12–14 | 22.0–28.0 | accept lands, `rev save` | DROP |
| 15–16 | 28.0–32.0 | "An agent's edits wait beside the note." · the four beats | BREATH |
| 17–24 | 32.0–47.5 | Eight feature cards (card 8 is 1.5 s) | FEATURES |
| 24–26 | 47.5–52.0 | Inkuno lockup builds, diamond spark on 48.0; tagline | LOCKUP |
| 27–30 | 52.0–60.0 | Install card, end card | INSTALL, END |

## 2. Shot list (planned; times = grid, footage refs = hoocode take, regenerate)

| # | Time | Visual | Footage (hoocode-take refs → replace) | Camera | Out | SFX (events.json) |
|---|---|---|---|---|---|---|
| 1 | 0.0–2.0 | Wordmark text `inkuno` (Inter 800 96 px) types 1.07–1.40, blue diamond over the dotted `i` lights on 1.0 with glow; `You + Agents, nothing applied without your say-so.` (36 px `#737477`) rises at 1.5. | — | group 1.00 → 1.03 linear | hard cut 2.0 | `blip-eye` 1.0; `key-tick-soft` per wordmark char |
| 2 | 2.0–4.0 | Note title typed, JetBrains Mono 500 52 px at x=160: `# Trip plan` + `☐ book trains`; styled live (the `# ` line grows to title size). Blue block cursor follows, off 3.75–3.9. | — | 1.00 → 1.06 from the left edge | hard cut 4.0 | `key-tick` per char (one per frame); `key-enter` 3.95 |
| 3 | 4.0–6.0 | Wide editor; `- [ ]` checklist row renders styled while the file stays plain. Beat plate `Write.` centred (1480, 300), 4.0–5.9. | TUI-drawn → task-panel lands (1x) | 1.0 → 1.03; 5.6 → 6.0 push to title `{1.8, 633, 780}` | — | `whoosh-in` 5.6 |
| 4 | 6.0–8.0 | Outline view lists the note's headings; brackets around the title row 6.0–7.35. | panel lands (1x) | drift to 1.03x on the outline; 7.6 → 8.0 pull back to wide | — | `whoosh-out` 7.6 |
| 5 | 8.0–10.0 | Wide: table cells wrap, `Tab` moves. `Ask.` plate centred (1520, 640), 8.0–9.9. | read + table streaming (1.9x) | 1.0 → 1.04; 9.6 → 10.0 push to CLI `{1.5, 730, 700}` | — | `whoosh-in` 9.6 (−3 dB) |
| 6 | 10.0–13.0 | Pending card appears on 10.0: `inkuno write Trip plan --author agent` proposed full text above it; brackets on the pending header 10.0–11.25. Chip `accept` / `reject` (top-right, top 56) enters 12.15, pressed on 12.5: card resolves on the same frame. | CLI draft → pending (1x) → answered (0.47x) | drift 1.03x on the pending title | hard cut 13.0 | `blip-card` 10.0; `key-press` + `spark-micro` 12.5 |
| 7 | 13.0–16.0 | Comment `<!-- comment: confirm dates -->` lands on the passage on 13.0, cut in tighter; brackets on the passage 13.0–14.25. Chip `resolve` (top 360) enters 15.15, pressed on 15.5: comment resolves, text stays; hold. | (1x) → hold 15.5–16.0 | `{1.7, 655, 742}`, drift 1.03x | hard cut 16.0 | `blip-card` 13.0; `key-press` + `spark-micro` 15.5 |
| 8 | 16.0–18.0 | **Blue.** Pending-changes card `2 changes waiting` (right edge), brackets 16.0–16.9; `Approve.` plate in the empty left half, centred (520, 540), 16.0–16.95. 17.0 → 17.6 pan left to the diff rows. | pending list → diff (1.14x) | `{2.0, 1440, 556}` → `{2.0, 570, 621}` | hard cut 18.0 | `hit-buzz` 16.0 (kept as the tension ping; mix note in `score.md` §6) |
| 9 | 18.0–20.6 | `accept` pressed on the card on 19.0; the note text updates in place, brackets on the updated rows 19.0–20.2. Chip `accept all` (top 600) 20.15, pressed on 20.5: card gone. | diff → accepted (1x) | `{1.5, 730, 700}`, drift 1.04x on the diff | 20.6 → 21.0 pull back to wide | `blip-card` 19.0; `key-press` + `spark-micro` 20.5; `whoosh-out` 20.6 (−3 dB) |
| 10 | 20.6–22.0 | Wide: `rev save`, versions row, in slow motion; picture holds 21.9375–22.0 (short air gap). | versions (0.15x), hold last frame | wide creeps 1.0 → 1.06 (power1.in) | **hard cut on the drop** 22.0 | (music: RISE, short gap) |
| 11 | 22.0–24.0 | **Kept.** `rev 3 saved` (right edge), brackets 22.0–22.55; 22.6 → 23.6 pan left to `git status: clean`. | versions → git clean (0.72x) | `{2.0, 1440, 459}` → `{2.0, 570, 560}` | hard cut 24.0 | (music: DROP sub hit) |
| 12 | 24.0–26.0 | Wide: pending count `0 waiting`, summary streams. | summary (0.88x) | 1.0 → 1.03; 25.6 → 26.0 push to keep row | — | `whoosh-in` 25.6 (−3 dB) |
| 13 | 26.0–28.0 | `● kept · 4 beats · 0 lost · …` on 26.0 with the ticked checklist and sync row; `Keep.` plate centred (1460, 290), 26.0–27.9. | keep row (1x) | `{1.6, 690, 743}`, drift 1.02x | hard cut 28.0 | `chime-landed` 26.0 |
| 14 | 28.0–30.0 | Brand card: blue diamond (200 px, top 290), arcs hidden, diamond sparks on 28.0; headline (Inter 700 80 px) rises in; key legend (mono 36, keys blue) at 29.0. | — | static | hard cut 30.0 | `spark-sting-short` 28.0 |
| 15 | 30.0–32.0 | `Write.` `Ask.` `Approve.` `Keep.` stacked at x=480 (Inter 800 120 px), one per beat; the previous one dims to `#737477`. | — | static | hard cut 32.0 | (music: motif per beat) |
| 16–23 | 32.0–47.5 | Eight feature cards, 2.0 s each (card 8: 1.5 s), see §3. | — | — | hard cut on each downbeat | `card-tick` 32, 34, … 46 |
| 24 | 47.5–50.0 | Lockup (`inkuno` wordmark, 1100 px wide, centred at y 470): letters draw 47.5–47.9, diamond spark **on 48.0** (back.out, glow), arc 48.05–48.35, tagline rule 48.3, `You + Agents…` 48.4–48.8, cursor solid 48.8 then blinks on beats. | — | 1.00 → 1.02 | — | `spark-sting` 48.0 (pre-suck from 47.5) |
| 25 | 50.0–52.0 | Tagline "You + Agents, nothing applied without your say-so." (Inter 700 64 px) rises in at 50.0; 51.6 → 52.0 lockup moves up (centre y 250, 640 px wide), tagline out. | — | | — | |
| 26–27 | 52.0–56.0 | Install panel (1440x128, `#1C1C1E`) rises 51.85; `$ curl -LO https://github.com/kolisachint/inkuno/releases/latest/download/inkuno-linux-x86_64.tar.gz && tar -xzf inkuno-linux-x86_64.tar.gz && sudo install inkuno /usr/local/bin/` (mono 32) types 52.0–53.4; 54.0 `open …/inkuno-macos.dmg  ·  cargo install --path crates/inkuno --locked` (mono 30 `#737477`); 55.0 `Linux x64 · macOS 11+ · MIT · v0.0.19` (mono 24 `#737477`). | — | static | — | `key-tick-soft` per frame of typing |
| 28–30 | 56.0–60.0 | 56.0 URL `kolisachint.github.io/inkuno` (Inter 500 36, `inkuno` `#E6E6E6`, y 850); diamond glow pulse on 56.0; cursor blinks on beats to 59.0, then solid. Last frame = complete end card. | — | static | none | `spark-micro` 56.0; music: final chord, fade to silence by 59.95 |

## 3. Feature cards (bars 17–24)

Layout (all eight): `#1C1C1E` field. Panel 1440x560 at (240, 260), `#1C1C1E`, 1 px `#38393B`,
radius 20 px, glow `radial-gradient(circle at 30% 20%, rgba(58,133,247,0.15) 0%, transparent 50%)`.
Inside, x = 96 px: label (JetBrains Mono 500 22 px caps, `#737477`, tracking 0.12em) at top 116;
headline Inter 700 80 px `#E6E6E6` at 188; detail JetBrains Mono 500 36 px `#737477` at 350, tokens
in `#3A85F7` where marked `[...]`. Blue diamond (140 px) top-right; rests at 0.3, flashes to 1.0
on the downbeat.

Motion per card: downbeat hard cut; label static; headline rises 24 px with opacity, 0.45 s
`expo.out`; detail types from +0.5 s at 16 ms/char (snapped to frames). Cards 3 and 8 wipe in
(clip-path from the left, 0.3 s).

| Card | Time | Label | Headline | Detail |
|---|---|---|---|---|
| 1 | 32.0 | `01 / FILES` | Plain Markdown files. | one [.md] per note · a folder you choose |
| 2 | 34.0 | `02 / STYLED` | Styled as you type. | headings grow · [bold] renders · file stays plain |
| 3 | 36.0 | `03 / TABLES` | Tables that work. | cells wrap · [Tab] moves · spreadsheet paste |
| 4 | 38.0 | `04 / LINKS` | Linked notes. | [[links]] · [tags] · [daily notes] |
| 5 | 40.0 | `05 / DIAGRAMS` | Mermaid diagrams. | [render] checks and draws · lives in the note |
| 6 | 42.0 | `06 / AGENTS` | Agents on the command line. | [read] · [new] · [edit] · [append] · [write] |
| 7 | 44.0 | `07 / PENDING` | Nothing without your say-so. | drafts wait · [accept] or [reject] |
| 8 | 46.0–47.5 | `08 / KEEP` | Versions and sync. | [rev save] · [git] or a cloud folder |

## 4. Audio cue list (planned, `v2/trailer60/events.json`)

| Time | Cue |
|---|---|
| 1.0 | `blip-eye` (diamond lights) |
| 1.07–1.40 | `key-tick-soft` x8 (wordmark) |
| 2.07–3.57 | `key-tick` x39 (one per frame on which a typed character appears; spaces silent) |
| 3.95 | `key-enter` |
| 5.6, 25.6 / 9.6 | `whoosh-in` (0.4 s; 9.6 and 25.6 at −3 dB) |
| 7.6, 20.6 | `whoosh-out` (20.6 at −3 dB) |
| 10.0, 13.0, 19.0 | `blip-card` (pending/comment card appears on that frame) |
| 12.5, 15.5, 20.5 | `key-press` + `spark-micro` (chip pressed, card resolves on that frame) |
| 16.0 | `hit-buzz` (tension ping on the pending list; see `score.md` §6) |
| 26.0 | `chime-landed` (keep row) |
| 28.0 | `spark-sting-short` |
| 32.0 … 46.0 (every 2.0) | `card-tick` |
| 48.0 | `spark-sting` (full) |
| 52.0–53.4 | `key-tick-soft` (one per frame of typing) |
| 56.0 | `spark-micro` |

Music hits (sub hits, motif notes, risers, rolls, the short gaps 21.9375–22.0 and 47.9375–48.0)
are on the fixed grid in `score.py` and did not move.

## 5. Notes (hoocode-take deviations, kept for the re-record)

- Retheme deltas from the hoocode take: the red test fail (`HIT exit 101`, fix diff, re-run) is
  replaced by the pending-accept arc (draft → comment → resolve → accept); there is no fail buzz
  story and no re-run framing. The `exit 0`/`LANDED` frames become the versions row + `git clean`
  keep beat.
- Old deviations (kept so the re-record avoids the same traps): answers must land on grid frames;
  overlays never cover cue text (place plates/chips per shot against real frames); never show a
  transient state as a result.
- Last frame (59.967) is the complete end card.
