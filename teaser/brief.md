# Inkuno teaser, 15 s — Plain Files retheme plan (docs only, not yet rendered)

## Format
- Primary: 1080 x 1920 vertical, 30 fps, exactly 15.0 s, no soundtrack.
- Optional variant: 1080 x 1080 (1:1) via `om fork teaser teaser-square --size 1080x1080`. Not rendered yet; the layout needs its own pass.
- No "Made with huashu-motion" line (`data-om-signature="off"`).

## Brand rules
- Follow `v2/FOOTAGE.md`: product footage must be real app captures; mocks are forbidden.
- Use only the capture plan in `v2/teaser-15.md` §3: editor → Finder → Files/iCloud → editor. Never mock a terminal, shell prompt, or unavailable iOS Inkuno app.
- Product name: `inkuno`, lowercase, Inter 800. **Plain Files** is this film concept, not the product name.
- Colours use the GPUI Dark palette only: background `#1C1C1E`, ink `#E6E6E6`, muted `#737477`, signal `#3A85F7`, rule `#38393B`, and the permitted lockup gradient `#3A85F7` to `#8AB4F8`.
- Type: Inter for the name, version, tagline and headings; JetBrains Mono for the install command. Inter 800/900 for beat words.
- Copy: name `inkuno`, version `v0.0.19`, tagline "Your words stay yours.", beats "Write. Save. Sync. Yours.", supporting line "A fast, minimal note-taking app.".

## Beats
| Time | Beat | Content |
|---|---|---|
| 0.0 - 1.0 s | Wordmark | `inkuno` sits on the GPUI Dark field; blue diamond is dim at frame 0 and lights at 0.5 s. |
| 1.0 - 3.0 s | Write | Real Inkuno editor: type `# Trip plan`, a bold line and table cells; styles render live. |
| 3.0 - 5.0 s | Save | Reveal `Notes/Trip plan.md` in Finder and its ordinary Markdown source. |
| 5.0 - 7.0 s | Sync | Match the Mac iCloud Drive folder to iPhone Files; this is dev-only Files footage, not a shipped iOS app. |
| 7.0 - 9.0 s | Yours | Reopen the same file in Inkuno; styled content and table match. |
| 9.0 - 11.0 s | Spark | Brand diamond and arcs; tagline rises. |
| 11.0 - 15.0 s | Closer | Wordmark, supporting line, `inkuno v0.0.19`, and the install command. Hold to 15.0. |

Install command (typed in the box, 12.0 - 12.9 s):
```
$ cargo install --path crates/inkuno --locked
```

## Out of scope
- No music or sound effects in this brief; visual timing is deferred from the unchanged score pending visual review.
- No narration.
- No terminal mock-ups: footage is the recorded Inkuno window, Finder, and dev-only Files/iCloud capture.
