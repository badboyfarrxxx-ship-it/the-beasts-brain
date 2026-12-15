---
status: active
project: meta
type: synthesis
created: 2026-12-15
---

## 1. Test and decide on the free Undermoot demo build

- **Why it ranks where it does:** This unblocks publishing and making money from the program, which is one of the primary active goals. The build, tests, PWA packaging, smoke checks, and source backup are already complete, and the remaining steps are purely decisions and account creation.
- **What it is blocked on:** Waiting on Nathan's decisions regarding outside playtesters, play time, the art choice, and creating the itch.io and Cloudflare accounts. See [[Selling Undermoot]].

## 2. Install the NVIDIA graphics driver on the HP

- **Why it ranks where it does:** The HP currently falls back to the Windows software renderer, running Undermoot at an unplayable 3 to 11 fps and rendering performance tests invalid. Installing the R470 branch driver fixes the hardware limitation and allows real-hardware testing of the game.
- **What it is blocked on:** Parked by Nathan on 09-22; needs to be unparked and executed. See [[Building tiny11 images]] and [[colony-game]].

## 3. Implement video editing in the VLC sub-project

- **Why it ranks where it does:** Sub-project 1 (build pipeline), sub-project 2 (swipe to seek), and the camera wall in VLC are complete. Video editing is the next logical progression in the VLC project queue.
- **What it is blocked on:** Blocked on completing the camera wall setup steps. See [[VLC build pipeline]] and [[Active Priorities]].

## 4. Point the [[camera-wall]] at the remaining real cameras

- **Why it ranks where it does:** The eufy camera and fake cameras have proven the entire chain (ffmpeg, server, browser), but the remaining brand-specific cameras (Smart Life/Tuya, Yi IoT, VicoHome) still need their camera-side configuration and discovery runs.
- **What it is blocked on:** Needs the physical camera configurations: turning on ONVIF for Smart Life, probing Yi IoT for firmware requirements, and linking VicoHome. See [[Active Priorities]].

## 5. Address the remaining items from the credential rotation security list

- **Why it ranks where it does:** While credential rotation for Gmail, Microsoft, and GitHub was finished from the phone on 09-12 and the Surface was subsequently wiped on 09-15, the remaining items (saved cards, and every site in the Chrome and Edge password lists working down `H:\Surface backup 2026-09-12\sites-to-rotate-PRIORITISED.txt`) are still open work.
- **What it is blocked on:** Nothing blocks starting this from the password lists on the backup drive. See [[Security incident 2026-09-12]].

## 6. Decide on the Equifax credit ban

- **Why it ranks where it does:** This is a key security decision carried over from the 09-12 security incident that has not yet been resolved.
- **What it is blocked on:** Waiting on a decision from Nathan. See [[Security incident 2026-09-12]].

## 7. Review and post the backtalk Whisper-loop upstream issue

- **Why it ranks where it does:** The local patch (`cd7198b`) works around the repetition loop, but the drafted issue needs tracking and potential closure depending on upstream response.
- **What it is blocked on:** Nathan to review and monitor issue [jaredrhod/backtalk#54](https://github.com/jaredrhod/backtalk/issues/54). See [[backtalk voice - operating notes]].

---

### What the brief does not say

The brief does not state whether Claude's "log out everywhere" security action was completed before the Surface was wiped on 2026-09-15. It also does not record the final outcome of the HP's NVIDIA driver installation or whether Nathan has created the itch.io and Cloudflare accounts required to launch Undermoot.
