---
status: active
project: meta
type: synthesis
created: 2026-12-28
---

## 1. Tune Undermoot's performance on the HP and run a real-hardware test
- **Why it ranks where it does:** The HP has no NVIDIA graphics driver and currently runs the game on software rendering, achieving only 2.8 to 13.7 fps. While [[Active Priorities]] lists the HP driver install as parked by Nathan, installing the R470 branch driver and re-running the test note (`Documents/undermoot-bench.html`) is required to verify the game runs acceptably on low-end hardware before launch steps proceed.
- **What it is blocked on:** Nathan running the NVIDIA driver installation on the HP.

## 2. Decide on the hosting and account setup for selling Undermoot
- **Why it ranks where it does:** The game build, PWA support, discovery mechanics, and missing-driver detection are complete. Moving forward with selling the game depends entirely on external accounts and deployment choices that only Nathan can initiate.
- **What it is blocked on:** Nathan creating an itch.io account, a Cloudflare account for direct-upload hosting of the PWA demo, and deciding whether to complete Step 0 (outside playtesters, measured play time, and art decisions) before launching.

## 3. Tune the smoke test frame-rate check for colony-game
- **Why it ranks where it does:** The smoke test suite for [[colony-game]] is stable at 85 checks, but occasional failures on the 4 fps frame-rate check during fan builds need monitoring to determine if the threshold is too strict.
- **What it is blocked on:** Nothing technically; it is ready to observe during subsequent test runs.

## 4. Watch upstream issue #54 on backtalk
- **Why it ranks where it does:** The Whisper repetition loop issue with `temperature=0.0` was posted as [jaredrhod/backtalk#54](https://github.com/jaredrhod/backtalk/issues/54). Until upstream responds or integrates a fix, local patch `cd7198b` must be maintained in the local clone.
- **What it is blocked on:** A response from upstream maintainers.

---

### What the brief does not say
- The current status of the HP NVIDIA driver installation after it was parked.
- Whether Nathan has created the itch.io or Cloudflare accounts needed for Undermoot's release.
- Any updates or responses from upstream regarding backtalk issue #54.
