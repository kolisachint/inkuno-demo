# Next session — inkuno-demo (Plain Files redesign)

Date: 2026-11-29. Branch `agent/demo-redesign` → PR to `main`.
Merge-base = `8b6eb8f` (verified, mains stationary at PR time).

## What's in this PR
- Concept B "Plain Files" (user-approved): WYSIWYG-first, then open `.md` on disk,
  no lock-in, Files/iCloud sync. Line: "Your words stay yours."
  Beats: Write. Save. Sync. Yours. (was Write/Ask/Approve/Keep.)
- Brand: GPUI Dark palette (`#1C1C1E/#3A85F7`, Inter + JetBrains Mono), `0.0.19`.
- Films: `v2/direction.md` §1 + trailer-60/cutdown-30/teaser-15 grids + scenario
  rewritten for Plain Files; Mac 4K window capture; iOS dev-only beat.
- Standing rule `v2/FOOTAGE.md`: REAL Mac app + REAL sim captures only, no mocks.
- Real captures `tmp/capture/mac/`: WYSIWYG table, Finder+editor, versions,
  8s vault take (from installed `/Applications/Inkuno.app` 0.0.19).
- Concept comps `tmp/preview/v2/`: 4 stills, clearly labeled (NOT product footage).
- Score untouched (user: decide after visuals) — still bright D-major 120 BPM.
- Verified: brand.json + scenario.json parse, `score.py` compiles,
  `git diff --check` clean, `out/` masters untouched, no full render.

## Pending (NOT in this PR)
- iOS retakes: `agent/demo-ios` has library + 10s clip only; editor/pending/Files
  shots depend on Luna `general-purpose#21` (showcase scheme + rebuild, was running
  at close on `agent/ios-showcase-scheme`). Check, verify, merge into a follow-up.
- Mac retake candidate: `02-finder-and-editor.png` has Stage Manager float (see
  `tmp/capture/mac/README.md`).
- User questions carried: end-card CTA (tagline only vs install cmd vs repo URL);
  teaser as verb-montage vs editor crop; full-film renders + score call.
- Preview branches on remote (review-only, NOT for main):
  `preview/real-mac`, `preview/real-ios`, `preview/plain-files-v2`, `preview/tmp-20261129`.
