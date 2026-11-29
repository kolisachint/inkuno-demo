# Plain Files brand

Brand facts for the Plain Files demo, shared by the recording, trailer, and teaser.

- `wordmark.txt`: the Plain Files wordmark and launch line. Captions use it as plain text; no logo glyph.
- `brand.json`: name, version, tagline, four-beat flow, colours, fonts, and install lines. Film text and colours come from here.
- `README.md`: this file.

## Facts

- **WYSIWYG first.** Plain Files opens as an editor, not a file browser: headings grow, bold and italics render, and tables behave while you write. The document on disk remains plain Markdown (CommonMark + GFM).
- **Name:** Plain Files, two words.
- **Tagline:** “Your words stay yours.”
- **Beat:** “Write as you see it. Keep a .md file. Sync your folder. Review suggestions.” The order matters: start with writing, then make the file ownership, sync, and collaborative review visible.
- **Files, not lock-in.** One readable `.md` file per note lives in a folder you choose. Open it in another editor, keep it in Files or iCloud Drive, or sync it with the tool you already use. There is no proprietary document format or required sync service.
- **Agents suggest; you decide.** Agents can leave comments or proposed edits. Suggestions stay reviewable until you accept or reject them; the original file remains yours.
- **Platforms:** macOS is the primary experience. iOS is a developer-only build from source, not a shipped mobile product.
- **Palette:** retain the GPUI app’s Quiet Dark palette exactly: deep neutral charcoal background (`bg` `#1C1C1E`), soft-white ink (`ink` `#E6E6E6`), grey muted text (`muted` `#737477`), system-blue accent (`accent` `#3A85F7`), neutral rule lines (`rule` `#38393B`), and title gradient (`#3A85F7` → `#8AB4F8`). No accent tweak is needed: the restrained blue supports the familiar Files/iCloud story without claiming their brands. Light sibling: bg `#FFFFFF`, ink `#1F2225`, muted `#9C9FA0`, accent `#3A85F7`, rule `#EAEBEB`.
- **Fonts:** Inter (text) and JetBrains Mono (code), bundled under the SIL Open Font License. The films use the same pairing.
- **Install:** ready-made Linux x86_64 tarball, macOS DMG, or `cargo install` from a clone (Rust 1.98+). URLs track `.../releases/latest/download/...` on `github.com/kolisachint/inkuno`.
