---
status: active
project: meta
type: synthesis
created: 2026-12-07
---

## 1. Test the VLC 4 build (run 5) on the Surface

- **Why it ranks where it does:** This item is the immediate next step on active work in [[Active Priorities]] and carries a clean confirmation path that unblocks closing sub-project 3 (camera wall).
- **Blocked on:** Nathan testing the build on the Surface.

## 2. Plan the camera wall in VLC (sub-project 3)

- **Why it ranks where it does:** This is explicitly marked as "Next up" in [[Active Priorities]] right after the completed swipe-to-seek work, representing the active development queue.
- **Blocked on:** Nathan testing the VLC 4 build from entry 1.

## 3. Decide on Cloudflare Pages hosting and account setup for the Undermoot demo

- **Why it ranks where it does:** This carries open decisions and external steps that sit in the critical path for launching the game on itch.io as documented in [[Selling Undermoot]].
- **Blocked on:** Nathan creating the Cloudflare account and deciding on the hosting plan.

## 4. Decide on the itch.io launch strategy for Undermoot

- **Why it ranks where it does:** This is a core commercial decision for [[Selling Undermoot]] that determines whether to ship with existing material or finish Step 0 gaps (testers, playtime, art).
- **Blocked on:** Nathan's decisions regarding the itch.io account, launch timing, procedural art quality, and whether to finish Step 0.

## 5. Install the NVIDIA graphics driver on the HP laptop

- **Why it ranks where it does:** This unblocks valid performance testing for both the colony game bench and tiny11 image verification as noted in [[Building tiny11 images]] and [[colony-game]], moving the HP off software rendering.
- **Blocked on:** Nathan running the driver installation.

## 6. Fix the Undermoot playtime measurement script (`1ab4137`)

- **Why it ranks where it does:** The script is currently marked with a BROKEN banner in the codebase, leaving a blind spot in Step 0 of [[Selling Undermoot]] regarding measured play time.
- **Blocked on:** Debugging the health reading loop in `scripts/measure-playtime.mjs`.

## 7. Review and post the upstream backtalk Whisper repetition loop issue (#54)

- **Why it ranks where it does:** The local patch `cd7198b` is currently carrying a fix for the Whisper loop while waiting on upstream response to issue #54.
- **Blocked on:** Jared's response on the GitHub issue [jaredrhod/backtalk#54](https://github.com/jaredrhod/backtalk/issues/54).

## What the brief does not say

The brief does not state whether Nathan has created the itch.io account, whether the Equifax credit ban was ever put in place (left open in [[Security incident 2026-09-12]]), whether the Cloudflare account has been created, or what the current status or response is on upstream issue #54 for backtalk.
