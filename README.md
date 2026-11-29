# Plain Files — Your words stay yours

**Write. Save. Sync. Yours.**

Plain Files starts where writing starts: in a calm WYSIWYG Markdown editor. Headings grow, bold and italics render, and tables behave while you type. Then comes the important part: the document is a plain Markdown file in a folder you choose, readable in any editor and not trapped in an app.

Keep that folder in Files, iCloud Drive, git, or another sync tool you trust. There is no proprietary document format and no required sync service. On macOS, Plain Files is designed to feel at home alongside the folders you already use; iOS remains a developer-only build from source.

The app lives at [github.com/kolisachint/inkuno](https://github.com/kolisachint/inkuno). **Inkuno** is the product; **Plain Files** is this launch-film concept, not the product name. This repo holds the Plain Files demo assets (see [Demo pipeline](#demo-pipeline) below).

## Why Plain Files

- **WYSIWYG first.** Start in the editor: headings grow, bold and italics render, and the Markdown stays understandable when you need to see it.
- **Files on disk.** One `.md` file per note lives in a folder you choose. Open it elsewhere, move it, back it up, or read it years from now.
- **Sync on your terms.** Use Files, iCloud Drive, git, or a cloud folder you already trust. Plain Files does not require a proprietary store or sync server.
- **Tables that behave.** Cells wrap, `Tab` moves between them, and pasting from a spreadsheet just works.
- **Comments and suggestions.** A comment is an HTML comment (`the text<!-- comment: the comment -->`), which GitHub hides. Agent suggestions wait for your review instead of silently changing the file.
- **Open formats.** The file on disk is CommonMark + GitHub Flavored Markdown. Images and highlights remain readable markup, not app-only data.
- **Mac first; iOS for developers.** macOS is the primary experience. iOS builds from source for development; there is no shipped iOS app.

## Human-agent collaboration

Agents work with the same files you do, but they do not take ownership of them.

1. **Write.** You write in the WYSIWYG editor; Plain Files autosaves ordinary Markdown.
2. **Comment.** An agent can annotate the note with a comment, leaving the context beside the words it is discussing.
3. **Suggest.** Larger edits appear as reviewable suggestions. Read the proposed change in the document before it becomes part of your file.
4. **Decide.** Accept what helps or reject it. Your original words remain available until you choose otherwise.

The guide's [Agents page](https://github.com/kolisachint/inkuno/blob/main/docs/user/src/agents.md) documents the available commands.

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

Everything for the launch films lives in `v2/`. Nothing is finished yet: no masters, no final cues — `out/v2/` holds only the previous hoocode take (do not mistake it for Plain Files footage).

| File | What it is |
|---|---|
| Real captures | `tmp/capture/mac/`: four unedited Mac captures (`01-wysiwyg-table.png`, `02-finder-and-editor.png`, `03-saved-versions.png`, `04-vault-take.mp4`); see its README for the shot list and gaps vs the film plan |
| Concept comps | `tmp/preview/v2/`: four Pillow-rendered concept plates for review — not product footage, not film renders |
| Trailer plan | 60 s, 1920x1080 (`v2/trailer-60.md`); score deferred — `v2/score.md` and `v2/music/score.py` unchanged pending visual review |
| Cutdown plan | 30 s, 1920x1080 (`v2/cutdown-30.md`) |
| Teaser plan | 15 s in three aspects (`v2/teaser-15.md`, `teaser/brief.md`) |
| Masters | Pending: no 4K/30 master, no final cues yet |

Pipeline (each step has a README in its folder):

1. **Direction**: `v2/direction.md`, shot lists `v2/trailer-60.md`, `v2/cutdown-30.md`, `v2/teaser-15.md`.
2. **Recording**: `v2/recording/` captures the real Inkuno Mac window and resolves cue times to `cues.json`.
3. **Score**: `v2/music/` synthesizes the original score in Python: `python3 v2/music/score.py --film <trailer60|cutdown30|teaser15> --events v2/<film>/events.json`.
4. **Films**: HyperFrames projects in `v2/trailer60/`, `v2/cutdown30/`, `v2/teaser15/{9x16,1x1,16x9}/`. Each `build.py` turns `cues.json` into the edit so picture and sound cannot drift.

## Folders

| Path | What it is |
|---|---|
| `brand/` | Brand facts: `wordmark.txt`, `brand.json` (name, tagline, GPUI Dark palette, Inter + JetBrains Mono OFL, install lines). |
| `recording/` | Legacy VHS demo assets; the Plain Files launch capture plan lives in `v2/recording/`. |
| `trailer/` | 45 s HyperFrames project wrapping the recording (`storyboard.md` is the scene plan). |
| `teaser/` | The 15 s social teaser (see `teaser/`). |
| `out/` | Generated media, committed per `.gitignore`. |
| `CONTRIBUTING.md` | How to contribute to the demo, with example PR and issue bodies. |
