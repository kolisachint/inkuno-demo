# Inkuno launch films v2: creative direction

Status: Inkuno retheme plan for implementers (2026-11-29). Docs only; nothing here is rendered.
The hoocode take (`out/v2/hoocode-v2-4k.mp4`, `v2/recording/cues.json`) is **stale reference**:
timing grids, camera math and pipeline order below are unchanged, but every product string,
verb, cue name and colour token is Inkuno's. Re-record the Inkuno take, regenerate
`v2/recording/cues.json`, then regenerate each film's `edit.json`/`events.json` from it.
Product: `inkuno` v0.0.19 (first release), a fast, minimal note-taking app. Written in Rust with GPUI.
Companion docs: `trailer-60.md`, `cutdown-30.md`, `teaser-15.md`, `score.md`, `recording.md`.

## 1. The idea

**Write. Ask. Approve. Keep.**

Four beats, four bars, four acts. The film leads with the editor first: a WYSIWYG Markdown
note that styles itself — the title grows, `- [ ]` renders a checklist, table cells wrap and
`Tab` moves between them — while the file on disk stays plain Markdown (CommonMark + GFM,
`docs/user/src/writing.md`). Then the collaboration: an agent drafts with the CLI, its changes
wait beside the note, and the plain files keep everything.

| Beat | What the viewer sees on screen (real Inkuno string/behaviour) | Source |
|---|---|---|
| Write. | styled typing: the first line becomes the note title, `- [ ]` renders a checklist, `**bold**` renders inline; the file on disk stays plain Markdown | `docs/user/src/writing.md`, Inkuno `README.md` ("Styled as you type") |
| Ask. | agent CLI draft: `inkuno write <note> --author NAME --text … --token T` proposes the note's full new text | `docs/user/src/agents.md` ("`inkuno write` … proposes the note's full new text") |
| Approve. | pending changes wait beside the note until you accept or reject them; a review comment reads `<!-- comment: … -->` (hidden on GitHub) | `agents.md` ("Pending changes"), `docs/user/src/comments.md` |
| Keep. | plain `.md` files in a folder you choose; `inkuno rev save`, versions list, sync with git or a cloud folder | `docs/user/src/vault.md`, `sync.md`, `agents.md` (`rev save/list/show/diff`) |

The product's own line carries the idea. The tagline (`brand/brand.json` of the Inkuno retheme):

> **You + Agents, nothing applied without your say-so.**

Supporting line: "A fast, minimal note-taking app." (Inkuno `README.md`, line 1 of the description).

Mid-film line (trailer and cutdown): "An agent's edits wait beside the note." (`agents.md`,
"Pending changes").

Every accept in the footage fires the blue diamond (picture + sound): one node is the agent, one
is you, and **the spark is your say-so**. The spark fires in full only at the logo moment, so the
logo pays off what the film showed.

## 2. Visual language

- **The editor is the hero, full-bleed.** Record the real Inkuno Mac window at 4K/30 (3840x2160,
  30 fps) in the GPUI Dark theme on `#1C1C1E`, so it sits edge to edge in 16:9. This Mac window
  capture replaces the old xterm/VHS terminal grid: no 117x32 geometry, no asciinema/VHS
  pipeline. Text in the wide shot should read about 27 px tall on a 1080p frame.
- **Punch-ins on the four moments.** Every act has one push-in to a cue (styled title line, CLI
  draft command, pending-changes card, versions/sync row). The camera moves; the footage pixels
  are never recoloured.
- **Focus brackets.** At each punch-in landing, four blue corner brackets (arms 28 px,
  stroke 3 px, `#3A85F7`, glow `0 0 12px rgba(58,133,247,0.40)`) snap around the cue text. They
  are the only graphic drawn over the footage apart from the beat plate and accept chips.
- **Beat plate.** Big beat (`Write.` etc.), Inter 800, `#E6E6E6`, the full stop in `#3A85F7`.
  Over footage it sits on a plate: `#1C1C1E` at 88% opacity, 1 px `#38393B` border, radius 20 px.
- **Accept chips.** When pending changes resolve: a chip, `#1C1C1E` fill, 2 px `#38393B` border,
  radius 12 px, key word in JetBrains Mono 700 `#3A85F7`, label in JetBrains Mono 500 `#737477`
  (exact card text: `accept`, `reject`, `accept all`).
- **Brand cards** (no footage): `#1C1C1E` field; panel `#1C1C1E`, 1 px `#38393B`, radius 20 px,
  with a blue glow `radial-gradient(circle at 30% 20%, rgba(58,133,247,0.15) 0%, transparent 50%)`.
- **Colour.** GPUI Dark tokens only, matching the app theme exactly: `#3A85F7` (signal),
  `rgba(58,133,247,0.15)` (dim), `rgba(58,133,247,0.40)` (glow), `#1C1C1E`, `#38393B`, `#E6E6E6`,
  `#737477`. The blue title gradient `#3A85F7 → #8AB4F8` is reserved for the tagline/lockup
  moment only. Blue is rare: one blue element per frame at most (the spark, the full stop, a
  bracket set, or one token in a line).
- **Footage colours are the product's.** The editor's own theme stays as recorded. Never reuse
  footage colours in the motion graphics.

## 3. Typography

Inter (variable, `teaser/assets/fonts/Inter-var.woff`) for display; JetBrains Mono
(`teaser/assets/fonts/jetbrains-mono-latin-{400,500,700}-normal.woff`) for anything the app or CLI
would print: commands, flags, note text, labels, versions. Tracking: display -0.04em, labels
+0.12em uppercase. Both faces ship in the app under the SIL Open Font License.

Sizes in px at the delivery resolution:

| Role | Face / weight | 16:9 1920x1080 | 1:1 1080x1080 | 9:16 1080x1920 |
|---|---|---|---|---|
| Beat (`Write.`) | Inter 800 | 168 | 150 | 200 |
| Headline (brand cards, tagline) | Inter 700 | 80 | 60 | 72 |
| Sub-headline | Inter 500 | 44 | 36 | 44 |
| Mono body (install, flags) | JetBrains Mono 500 | 36 | 30 | 34 |
| Chip word / label | JetBrains Mono 700 / 500 | 64 / 30 | 56 / 26 | 64 / 30 |
| Label (`01 / FILES`) | JetBrains Mono 500, caps, `#737477` | 22 | 22 | 26 |
| Minimum text anywhere | | 22 | 22 | 26 |

Safe areas: 16:9 title-safe 96 px each side. 1:1 margin 60 px. 9:16: no text above y=220 or
below y=1500 (platform UI), side margins 72 px.

## 4. Motion principles

- **Everything lands on the grid.** 120 BPM, 30 fps: 1 beat = 0.5 s = 15 frames, 1 bar = 2.0 s.
  Cuts on downbeats; secondary events on beats; type-on and ticks on 16ths (0.125 s).
- **Easing.**
  - Enter: `expo.out` (cubic-bezier(0.16, 1, 0.3, 1)), 0.45 s.
  - Exit: `power2.in`, 0.25 s, or a hard cut (preferred on downbeats).
  - Camera (punch-in, pan): `power3.inOut`, 0.40 s, **starting 0.40 s before the beat** so it lands
    on the beat. Slow drift between moves: linear, at most +4% scale per 2 s.
  - Spark: the diamond scales 0 → 1.18 → 1.0 over 0.30 s (`back.out(2.2)` is the only overshoot
    allowed in the films), glow `drop-shadow 0 → 24 → 8px rgba(58,133,247,0.40)`.
- **Beat slam.** Opacity 0 → 1 in 2 frames, scale 1.12 → 1.00 over 0.25 s `expo.out`; hard cut out.
- **Type-on.** One character per 32 ms for commands, a block cursor `_` in `#3A85F7` at the end.
  Cursor blink: on for 0.5 s, off for 0.5 s, phase-locked to the beat.
- **No** bounces, wiggles, 3D flips, blur-ins, light leaks, particle fields, starfields or countdowns.
- **Determinism.** Everything is a function of timeline time. Any inlined logo SVG's CSS `@keyframes`
  blink must be removed when inlined; the timeline drives blinking.
- Max punch-in: 2.0x of frame (the source is 1.5x the 1080p delivery, so 2.0x = 1.33x pixel upscale).

## 5. Brand asset usage (placeholder)

Inkuno ships no SVG lockup in this branch, so there is nothing to copy into `v2/assets/brand/`
yet. Until the marks land, build the end card from type and shapes only — never reuse
`hoocode.svg`, `symbol.svg`, `icon.svg`, `wordmark.svg`, `favicon.svg`, the owl (`tui/owl.txt`) or
any `-light`/`explore` study from the hoocode take.

| Placeholder | Used in | How |
|---|---|---|
| Wordmark text `inkuno` (lowercase, Inter 800, `#E6E6E6`) | End card of all films (trailer 48.0, cutdown 22.0, teaser 11.0); posters | Types/rises in per the film docs; the blue diamond sits over the dotted `i` at the spark frame |
| Blue diamond (CSS/SVG polygon, `#3A85F7`) | Teaser spark moment 9.0; trailer/cutdown "breath" card corner; feature-card corner motif | Scale 0 → 1.18 → 1.0 (`back.out(2.2)`), glow `rgba(58,133,247,0.40)`; arcs radiate out |
| Title gradient `#3A85F7 → #8AB4F8` | Tagline and lockup moment only | Nowhere else; one gradient moment per film |
| Editor stills (real footage crops) | Cold open, beat windows, posters | Crops of the recorded Inkuno window per the teaser/film crop tables; never a mock terminal |

When the real marks arrive, swap this section to a copy table (file → film → treatment) and keep
the placeholder geometry (sizes, timings) so the edit does not move.

## 6. Product facts the films use (all verified)

| Claim on screen | Source |
|---|---|
| A fast, minimal note-taking app. Written in Rust with GPUI. | Inkuno `README.md` ("A fast, minimal note-taking app … Written in Rust with GPUI") |
| Plain Markdown files in a folder you choose; sync with git, Syncthing or a cloud folder | `README.md` ("Plain files"), `docs/user/src/vault.md`, `sync.md` |
| Styled as you type; the file stays plain Markdown (CommonMark + GFM) | `README.md` ("Styled as you type"), `docs/user/src/writing.md` |
| Tables: cells wrap, `Tab` moves, spreadsheet paste works | `README.md` ("Tables") |
| `[[Links]]`, tags and daily notes | `README.md` ("Linked notes"), `docs/user/src/links.md`, `daily-notes.md` |
| Mermaid diagrams in notes; `inkuno render` checks and draws | `README.md` ("More than notes"), `docs/user/src/agents.md` (`render`) |
| Agents: `inkuno read`, `new`, `edit`, `append`, `write`, `comment` from any shell agent | `docs/user/src/agents.md` (Commands table) |
| Nothing applied without your say-so: `write` proposes, changes wait until accept/reject | `agents.md` ("Pending changes"), tagline in Inkuno `brand.json` |
| Comments are HTML comments GitHub hides; `Ctrl + Shift + M` annotates | `docs/user/src/comments.md` |
| Versions: `rev save/list/show/diff`; trash keeps deleted notes restorable | `agents.md` (Versions), `docs/user/src/navigation.md` (trash) |
| Keyboard first: palette `Ctrl + P`, commands `F10`, shortcuts `F1`, all rebindable | `README.md`, `docs/user/src/shortcuts.md` |
| 16 themes, Inter and JetBrains Mono built in (OFL); light and dark, in English | `README.md` ("Yours to dress"), Inkuno `brand.json` fonts |
| Linux x86_64 tarball, macOS DMG, or `cargo install` (Rust 1.98+) | `README.md` Install; Inkuno `brand.json` install lines |
| MIT · v0.0.19 (first release) | `LICENSE`, `crates/inkuno/Cargo.toml` `version = "0.0.19"` |
| Docs at kolisachint.github.io/inkuno | Inkuno `README.md` (website + published guide) |

Do not claim: Windows, a signed DMG (the macOS download is unsigned: one extra click on first
launch), automatic updates (Inkuno never checks), mobile/tablet clients, real-time collaboration
or a server (there is none: only `show` talks to the window, over 127.0.0.1), speed numbers beyond
the README's figures, Homebrew/crates.io installs.

## 7. Deliverables and pipeline

| Film | Size | Duration | Output |
|---|---|---|---|
| Trailer | 1920x1080 | 60.0 s (1800 frames) | `out/v2/inkuno-trailer-60.mp4` |
| Cutdown | 1920x1080 | 30.0 s (900 frames) | `out/v2/inkuno-trailer-30.mp4` |
| Teaser | 1080x1920 / 1080x1080 / 1920x1080 | 15.0 s (450 frames) each | `out/v2/inkuno-teaser-9x16.mp4`, `teaser-1x1.mp4`, `teaser-16x9.mp4` |

All 30 fps, H.264 High, yuv420p, CRF 16, AAC-LC 320 kb/s 48 kHz stereo. Render picture silent,
render score WAV (`score.md`), mux with `ffmpeg -i video.mp4 -i score.wav -map 0:v -map 1:a -c:v copy
-c:a aac -b:a 320k` (no `-shortest`; both are exactly the film length). The teaser's three aspects
share one timeline module and one WAV; only layout CSS differs. (`hoocode-*` files under `out/`
are the old take; leave them alone — do not re-render or delete here.)

Footage: one Inkuno recording (`recording.md`) feeds every film — a real Mac window capture at
4K/30. Each film's footage times are written as **cues** (named screen strings), resolved to
clip seconds in `v2/recording/cues.json` after recording; `cues.json` is re-derived from the
Mac take (the old xterm/VHS cue grid is retired).

## 8. hoocode v2 → Inkuno retheme changes

| hoocode v2 | Inkuno retheme (this doc) |
|---|---|
| Concept "Plans. Asks. Tests. Lands." (TodoWrite, clearance cards, HIT/exit codes, LANDED) | "Write. Ask. Approve. Keep." (styled typing, CLI draft, pending accept, versions/sync) |
| Cyan `#00F0FF` signal on near-black `#09090B`; owl glyph cold open | GPUI blue `#3A85F7` signal on `#1C1C1E`; wordmark-text cold open (no owl: Inkuno has none) |
| Real SVG marks (`hoocode.svg`, `symbol.svg`, `icon.svg`) | Placeholder type + diamond (§5) until Inkuno marks land |
| Red test fail → green re-run (tension → release) | Pending draft → accept (tension → release); no red fail beat |
| Eight/n-odd feature cards about binaries, providers, modes | Cards about files, styling, tables, links, diagrams, agents, pending, versions (§6) |
| D minor → D major score, dark cinematic | D major from bar 1, brighter pad cutoff, shorter gap, major-pentatonic spark (`score.md`) |
