# Real iOS simulator captures — Plain Files

Captured from the installed `com.inkuno.Inkuno` app on the booted iPhone-17-Test simulator (iOS 27.0, `CE7322B9-BB83-4606-B877-26CC50A7437F`). No mock UI or composited pixels.

## Captures

- `01-library.png` — Inkuno home/library with one Markdown note visible (156 KB, under 1 MB).
- `04-ios-demo.mp4` — 10.28-second H.264 simulator recording of the app home/library (861 KB, under 15 MB).

## Retake notes

The editor and pending-review sheet were not reachable in this headless simulator session: app launch via `simctl` worked, but there is no touch-input interface available through `simctl`. The Files app also did not render a vault view, so no Files screenshot is included rather than mislabeling a blank frame. An attempted XCUITest build could not run because the checked-out iOS source tree is missing `CommentCard.swift` and `CommentPopover.swift`. Retake `02-editor.png` and `03-pending.png` with a working UI-test/touch driver, then capture a Files-app vault view if review is still unavailable.
