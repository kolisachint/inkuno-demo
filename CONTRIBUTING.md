# Contributing to the Plain Files demo

Thank you for taking the time. This repo holds the demo assets for the Plain Files launch films (product: Inkuno): the recorded session, the 60 s trailer, the 30 s cutdown, and the 15 s teaser. Small, reviewable changes are welcome; anything that changes the story starts as an issue first.

Plain Files opens in a WYSIWYG Markdown editor, then makes its files-on-disk, open-format, sync-on-your-terms story clear. Agent help appears as comments and reviewable suggestions, never as silent ownership of a document. macOS is primary; iOS is developer-only.

App contributions go to [kolisachint/inkuno](https://github.com/kolisachint/inkuno) (see its `CONTRIBUTING.md`). Here we cover the demo.

## Before you write

- **A bug** (wrong caption, drifted cue, broken build script): open an issue with the film, the timestamp and the steps to reproduce.
- **A new beat or a rebrand**: open an issue first and wait for an answer. The four-beat flow ("Write. Save. Sync. Yours.") and the tagline ("Your words stay yours") are deliberate; changes to them need agreement before work starts.
- **A typo or a small fix**: a pull request is enough.

## Example: a good issue

> **Title:** `fix(demo): teaser 1x1 “Save.” caption overflows safe area`
>
> **Body:**
>
> ```markdown
> Film: the 1x1 teaser render
> At 0:07 the “Save.” caption clips the 1x1 safe area on the right.
>
> Steps:
> 1. Build the 1x1 teaser.
> 2. Open the render and pause at 0:07.
>
> Expected: caption inside the safe area, as in the 16x9 render.
> Got: last word clipped (screenshot attached).
>
> Suggested fix: shrink this caption to 92% width in the 1x1 project only.
> ```

Why it works: names the film, gives a timestamp, shows how to reproduce, states expected vs got, suggests a bounded fix.

## Example: a good pull request

> **Title:** `fix(demo): keep 1x1 files-on-disk caption inside safe area`
>
> **Body:**
>
> ```markdown
> Fixes #42.
>
> What: narrows the “Save.” caption to 92% width in the 1x1 teaser only.
> Why: it clipped the right safe-area edge at 0:07 (see issue).
> Touched: the 1x1 teaser build and its regenerated render and poster.
> Not touched: other teaser formats, the trailer, cutdown, or recording.
> Checked: `git status -sb` shows only the intended files; rebuilt 1x1 and watched 0:05–0:10.
> ```

Why it works: links the issue, explains what and why, lists touched and explicitly untouched films, says how it was verified.

## Rules

- **One film per change.** Never regenerate all four films in one PR; reviewers check them one at a time.
- **Do not touch** `v2/music/`, `v2/trailer60/`, `v2/cutdown30/`, `v2/teaser15/`, `recording/` or `out/*.mp4` unless your issue/PR says so. Unrelated film rebuilds are the demo equivalent of an unrelated refactor: they hide the real diff.
- **Text stays small.** Changes are text-only and under 2 MB. Generated video is committed, but only the films your change rebuilds.
- **Brand facts live in `brand/`.** Inkuno's tagline, palette, fonts and install lines come from `brand/brand.json` (Plain Files is the film concept, not the product name); captions use `brand/wordmark.txt`. If your change renames or recolors, update `brand/` first and say so in the PR.
- **Verify before you push:** `git status -sb` shows only intended files, and you have watched the affected timestamps end to end.
