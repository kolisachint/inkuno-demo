# Contributing to the Inkuno demo

Thank you for taking the time. This repo holds Inkuno's launch demo assets: the recorded session, the 60 s trailer, the 30 s cutdown and the 15 s teaser. Small, reviewable changes are welcome; anything that changes the story starts as an issue first.

App contributions go to [kolisachint/inkuno](https://github.com/kolisachint/inkuno) (see its `CONTRIBUTING.md`). Here we cover the demo.

## Before you write

- **A bug** (wrong caption, drifted cue, broken build script): open an issue with the film, the timestamp and the steps to reproduce.
- **A new beat or a rebrand**: open an issue first and wait for an answer. The four-beat flow ("Write. Ask. Approve. Keep.") and the tagline ("You + Agents, nothing applied without your say-so") are deliberate; changes to them need agreement before work starts.
- **A typo or a small fix**: a pull request is enough.

## Example: a good issue

> **Title:** `fix(demo): teaser 1x1 caption overflows safe area at 0:07`
>
> **Body:**
>
> ```markdown
> Film: out/v2/hoocode-teaser-1x1.mp4
> At 0:07 the "Approve." caption clips the 1x1 safe area on the right.
>
> Steps:
> 1. `python3 v2/teaser15/1x1/build.py`
> 2. Open `out/v2/hoocode-teaser-1x1.mp4`, pause at 0:07.
>
> Expected: caption inside the safe area, as in the 16x9 render.
> Got: last word clipped (screenshot attached).
>
> Suggested fix: shrink caption to 92% width in the 1x1 project only.
> ```

Why it works: names the film, gives a timestamp, shows how to reproduce, states expected vs got, suggests a bounded fix.

## Example: a good pull request

> **Title:** `fix(demo): keep teaser 1x1 caption inside safe area`
>
> **Body:**
>
> ```markdown
> Fixes #42.
>
> What: narrows the "Approve." caption to 92% width in `v2/teaser15/1x1/` only.
> Why: it clipped the right safe-area edge at 0:07 (see issue).
> Touched: `v2/teaser15/1x1/build.py` + regenerated `out/v2/hoocode-teaser-1x1.mp4` and its poster.
> Not touched: `v2/trailer60/`, `v2/cutdown30/`, `v2/teaser15/{9x16,16x9}/`, `recording/`.
> Checked: `git status -sb` shows only the intended files; rebuilt 1x1 and watched 0:05–0:10.
> ```

Why it works: links the issue, explains what and why, lists touched and explicitly untouched films, says how it was verified.

## Rules

- **One film per change.** Never regenerate all four films in one PR; reviewers check them one at a time.
- **Do not touch** `v2/music/`, `v2/trailer60/`, `v2/cutdown30/`, `v2/teaser15/`, `recording/` or `out/*.mp4` unless your issue/PR says so. Unrelated film rebuilds are the demo equivalent of an unrelated refactor: they hide the real diff.
- **Text stays small.** Changes are text-only and under 2 MB. Generated video is committed, but only the films your change rebuilds.
- **Brand facts live in `brand/`.** Tagline, palette, fonts and install lines come from `brand/brand.json`; captions use `brand/wordmark.txt`. If your change renames or recolors, update `brand/` first and say so in the PR.
- **Verify before you push:** `git status -sb` shows only intended files, and you have watched the affected timestamps end to end.
