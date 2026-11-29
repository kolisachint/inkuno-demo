# Inkuno — You + Agents, nothing applied without your say-so

**Write. Ask. Approve. Keep.**

Inkuno is a fast, minimal note-taking app: notes are plain Markdown files in a folder you choose, styled as you type — headings grow, bold and italics render, tables behave (cells wrap, `Tab` moves between them, spreadsheet paste just works), and the file on disk stays plain Markdown (CommonMark + GitHub Flavored Markdown).

And when an agent helps — drafting, restructuring, drawing a diagram — its edits wait beside your note until you accept or reject them: You + Agents, nothing applied without your say-so.

The app lives at [github.com/kolisachint/inkuno](https://github.com/kolisachint/inkuno). **This repo holds its launch demo assets**: the recorded terminal session, the 60 s trailer, the 30 s cutdown and the 15 s teaser (see [Demo pipeline](#demo-pipeline) below).

## Why Inkuno

- **Fast.** The window opens in about 75 ms. A keystroke costs about a millisecond, even in a 5,000-line note.
- **Markdown WYSIWYG.** Headings grow, bold and italics render, the line you are editing shows its Markdown. The file on disk stays plain Markdown: CommonMark + GitHub Flavored Markdown, so every note reads the same on github.com.
- **Tables that behave.** Cells wrap, `Tab` moves between them, pasting from a spreadsheet just works.
- **Pictures and highlights, still plain text.** Images as HTML, underline with `<u>`, colour with `<mark>` — every other app keeps showing the text.
- **Comments that stay plain.** A comment is an HTML comment (`the text<!-- comment: the comment -->`), which GitHub hides. Review threads live in the note, not in a sidecar database.
- **Open formats.** One `.md` file per note, trash in `.trash`, versions in `.inkuno/revisions/`, pending agent edits in `.inkuno/pending`. Everything is readable with any editor and syncable with git or a cloud folder — no proprietary store, no sync server.
- **Mac and Linux today, iOS from source.** macOS 11+ via signed-step-aside DMG (one extra click, see install), ready-made Linux x86_64 binary or `cargo`, iOS builds from source — no App Store build yet.

## Human-agent collaboration

This is the heart of Inkuno: you and your agents share the same notes, and you stay in charge.

1. **Write.** You type; Inkuno autosaves plain Markdown.
2. **Ask.** Any agent with a shell runs the `inkuno` command on your vault: `inkuno read Plan --json` to read (it keeps a token), `inkuno new` / `edit` / `append` for small writes, `inkuno comment` to annotate (`Ctrl + Shift + M` does the same in the UI), `inkuno render --check` to validate a Mermaid diagram, `inkuno show` to open a note in your window.
3. **Approve.** A full rewrite goes through `inkuno write`: only the differences land, as pending changes shown green (added) and red struck-through (removed). Put the caret in a change and press `Ctrl + Enter` to accept, `Ctrl + Backspace` (or the palette / right-click menu) to reject. You cannot type inside a pending change until you decide it.
4. **Keep.** Accept, and the note's history gains automatic revisions. Reject, and the text stays as it was. Conflicts never eat your words: same-line clashes become a `Note (conflict …).md` copy, never `<<<<<<<` markers.

Stale reads are refused (the token no longer matches — the agent re-reads and retries), writes that touch lines you changed are refused or merged, and pending notes refuse a second `write` until you decide. The guide's [Agents page](https://github.com/kolisachint/inkuno/blob/main/docs/user/src/agents.md) documents every command.

## Who it is for

- **Students** — lecture notes, checklists and diagrams in one quiet window (`Ctrl + P` finds or creates, `F10` lists every command, `F1` every shortcut).
- **Professionals** — project plans, meeting notes and reviews as files you own, synced with the tool you already trust.
- **Vibe-coders** — dictate the idea, let the agent draft the doc, approve the diff. Your notes become the spec your agents read.

## Install

| System | Get it |
|---|---|
| macOS 11 or later | [`inkuno-macos.dmg`](https://github.com/kolisachint/inkuno/releases/latest/download/inkuno-macos.dmg) — drag to Applications |
| Linux x86_64 | ready-made binary (below) |
| Anything else | build from source (below; needs Rust 1.98+) |

```bash
# Linux x86_64
curl -LO https://github.com/kolisachint/inkuno/releases/latest/download/inkuno-linux-x86_64.tar.gz
tar -xzf inkuno-linux-x86_64.tar.gz
sudo install inkuno /usr/local/bin/
```

```bash
# From source
git clone https://github.com/kolisachint/inkuno.git
cd inkuno
cargo install --path crates/inkuno --locked
```

The macOS download is unsigned (no paid Apple Developer account), so the first launch needs one extra click: System Settings › Privacy & Security › Open Anyway — or `xattr -dr com.apple.quarantine /Applications/Inkuno.app`. Full details in the [install guide](https://github.com/kolisachint/inkuno/blob/main/docs/user/src/install.md). Inkuno never checks for updates: fetch a new release when you want one.

## Open to collaborate — one Apple-shaped caveat

Inkuno is open source (MIT) and open to contributions: bug reports and small fixes welcome, features start as an issue (see [CONTRIBUTING.md](CONTRIBUTING.md) for good-PR / good-issue examples). What we cannot automate is Apple's trust chain: agents can prep the macOS DMG and the iOS/Xcode build for you, but **you** click Gatekeeper's Open Anyway and **you** run TestFlight — no agent can sign, notarize or accept Apple's dialogs on your behalf.

## Demo pipeline

Everything for the launch films lives in `v2/`; the finished films are committed in `out/v2/`.

| File | What it is |
|---|---|
| `out/v2/hoocode-trailer-60s.mp4` | 60 s trailer, 1920x1080, with score and SFX |
| `out/v2/hoocode-trailer-30s.mp4` | 30 s cutdown, 1920x1080 |
| `out/v2/hoocode-teaser-{9x16,1x1,16x9}.mp4` | 15 s teaser in three aspects (+ `-poster.png`) |
| `out/v2/hoocode-v2.mp4` | the 1080p demo recording (4K master rebuilt by `v2/recording/`) |

Pipeline (each step has a README in its folder):

1. **Direction**: `v2/direction.md`, shot lists `v2/trailer-60.md`, `v2/cutdown-30.md`, `v2/teaser-15.md`.
2. **Recording**: `v2/recording/` records an asciinema cast and renders exact cue times to `cues.json`.
3. **Score**: `v2/music/` synthesizes the original score in Python: `python3 v2/music/score.py --film <trailer60|cutdown30|teaser15> --events v2/<film>/events.json`.
4. **Films**: HyperFrames projects in `v2/trailer60/`, `v2/cutdown30/`, `v2/teaser15/{9x16,1x1,16x9}/`. Each `build.py` turns `cues.json` into the edit so picture and sound cannot drift.

## Folders

| Path | What it is |
|---|---|
| `brand/` | Brand facts: `wordmark.txt`, `brand.json` (name, tagline, warm-notes palette, Inter + JetBrains Mono OFL, install lines). |
| `recording/` | VHS recording of the scripted session (`hoocode.tape`, `run-mock.sh`, `reset-sample.sh`). |
| `trailer/` | 45 s HyperFrames project wrapping the recording (`storyboard.md` is the scene plan). |
| `teaser/` | The 15 s social teaser (see `teaser/`). |
| `out/` | Generated media, committed per `.gitignore`. |
| `CONTRIBUTING.md` | How to contribute to the demo, with example PR and issue bodies. |
