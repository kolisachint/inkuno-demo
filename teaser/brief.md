# Inkuno teaser, 15 s (Huashu Motion) — retheme plan (docs only, not yet rendered)

## Format
- Primary: 1080 x 1920 vertical, 30 fps, exactly 15.0 s, no soundtrack.
- Optional variant: 1080 x 1080 (1:1) via `om fork teaser teaser-square --size 1080x1080`. Not rendered yet; the layout needs its own pass.
- No "Made with huashu-motion" line (`data-om-signature="off"`).

## Brand rules
- Follow `v2/FOOTAGE.md`: product footage must be real app captures; mocks are forbidden.
- Real footage crops of the editor are allowed: the teaser cuts crops of the recorded Inkuno
  window (title styling on, checklist rendering, pending card) per `v2/teaser-15.md` §3. Never
  mock a terminal, a shell prompt or CLI output the app did not print; type only the exact
  `inkuno` command lines from the brand install list.
- Wordmark: `inkuno`, lowercase, Inter 800, `#FAF7F2`; amber diamond over the dotted `i`.
- Colours: background `#1C1917`, ink `#FAF7F2`, muted `#A8A29E`, accent `#E9A23B`, rule `#44403C`,
  title gradient `#E9A23B` to `#C2707E` (tagline/lockup only).
- Type: Inter for the name, version, tagline and install command (mono for the install command:
  JetBrains Mono, OFL); Inter 800/900 for the headline words.
- Copy: name `inkuno`, version `v0.0.19`, tagline "You + Agents, nothing applied without your
  say-so.", beats "Write. Ask. Approve. Keep.", promise "nothing applied without your say-so.".

## Beats
| Time | Beat | Content |
|---|---|---|
| 0.0 - 3.0 s | Wordmark | `inkuno` types in beside the amber diamond; tagline rises under it. Frame 0 already shows the wordmark dimmed (poster). |
| 3.0 - 7.0 s | Kinetic beats | "Write." (3.0), "Ask." (4.33), "Approve." (5.66). Each punches in from 1.34x scale and hard-cuts out. Full stop in amber. |
| 7.0 - 11.0 s | Editor crops | styled title + checklist crop, pending-card crop with the `accept` chip; real footage only, no mock UI. |
| 11.0 - 15.0 s | Closer | Wordmark; `inkuno v0.0.19`; tagline; install box with the command typed out; keep line. Hold to 15.0. |

Install command (typed in the box, 12.95 - 13.85 s):
```
$ cargo install --path crates/inkuno --locked
```

## Out of scope
- No music or sound effects (the brief does not ask for them). Add with `om sound` if wanted.
- No narration.
- No terminal mock-ups: footage crops come from the recorded Inkuno window, not from a TUI.
