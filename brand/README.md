# brand

Brand facts for Inkuno, shared by the recording, the trailer and the teaser.

- `wordmark.txt`: the wordmark (`inkuno`, lowercase). Trailer and teaser captions use it as plain text; no TUI glyph.
- `brand.json`: name, version, tagline, the four-beat flow, colours, fonts and install lines. The trailer's colours and text come from here.
- `README.md`: this file.

## Facts

- **Editor first.** Inkuno is a WYSIWYG Markdown editor: headings grow, bold and italics render, tables behave (cells wrap, `Tab` moves between them, spreadsheet paste just works) — the file on disk stays plain Markdown (CommonMark + GFM, `docs/user/src/writing.md` tables).
- **Name:** `inkuno`, lowercase, one word.
- **Tagline:** "You + Agents, nothing applied without your say-so" — the collaboration promise, after the editor.
- **Beat:** "Write. Ask. Approve. Keep." — the four captions of the launch films.
- **Palette:** the GPUI app's default (Quiet) Dark theme, exactly. Deep neutral charcoal background (`bg` `#1C1C1E`), soft-white ink (`ink` `#E6E6E6`), grey muted text (`muted` `#737477`), system-blue accent (`accent` `#3A85F7`), neutral rule lines (`rule` `#38393B`), accent-to-link title gradient (`gradient` `#3A85F7` → `#8AB4F8`). Light sibling for reference: bg `#FFFFFF`, ink `#1F2225`, muted `#9C9FA0`, accent `#3A85F7`, rule `#EAEBEB`. Replaces the rejected warm honey palette (bg `#1C1917`, accent `#E9A23B`).
- **Sources:** `crates/inkuno-ui/src/theme.rs` `THEMES` table (Dark `[0x1c1c1e, 0xe6e6e6, 0x737477, 0x3a85f7, 0x232325, 0x2c2c2e, 0x38393b]`, Light `[0xffffff, 0x1f2225, 0x9c9fa0, 0x3a85f7, 0xfbfbfb, 0xffffff, 0xeaebeb]`) and `fixed_extras("Dark")` link `0x8ab4f8`; `docs/assets/screenshot-editor.png` (flat Quiet look: no rounded sheets, one faint sidebar shadow); `docs/user/src/settings.md` §Theme (16 themes, flat-look spec).
- **Fonts:** Inter (text) and JetBrains Mono (code), bundled in the binary under the SIL Open Font License (`crates/inkuno-ui/src/assets.rs`, `docs/design/app-ui.md` §fonts). Same pairing in the films.
- **Install:** ready-made Linux x86_64 tarball, macOS DMG, or `cargo install` from a clone (Rust 1.98+). URLs track `.../releases/latest/download/...` on `github.com/kolisachint/inkuno` (`docs/user/src/install.md`).
