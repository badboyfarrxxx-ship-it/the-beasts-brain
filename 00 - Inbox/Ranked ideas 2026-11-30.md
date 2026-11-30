---
status: active
project: meta
type: synthesis
created: 2026-11-30
---

## 1. Rotate credentials from the Chrome and Edge password lists
- **Why it ranks where it does:** This is the only remaining uncompleted security task from [[Security incident 2026-09-12]], following the credential rotation on Gmail, Microsoft, and GitHub, and the Surface wipe. Leaving saved passwords unrotated on a compromised machine carries a real risk of account takeover.
- **Blocked on:** Working down `H:\Surface backup 2026-09-12\sites-to-rotate-PRIORITISED.txt` (banks first).

## 2. Decide whether to put an Equifax credit ban on
- **Why it ranks where it does:** This is an open security recommendation from [[Security incident 2026-09-12]] that protects against identity theft following the credential leak and credential rotation.
- **Blocked on:** Nathan's decision.

## 3. Configure the Smart Life (Tuya) and Yi IoT cameras for [[camera-wall]]
- **Why it ranks where it does:** The eufy camera is live and proves the pipeline works, but the remaining three camera apps still need their device-side steps and config entries to finish the camera wall.
- **Blocked on:** Camera-side configuration (ONVIF switch and password reset for Tuya; probing or yi-hack firmware for Yi IoT; link tile for VicoHome).

## 4. Install the NVIDIA graphics driver on the HP and re-test [[colony-game]]
- **Why it ranks where it does:** The HP currently runs on Windows' software renderer because it lacks a GPU driver, causing low frame rates. Installing the R470 branch driver unblocks proper hardware performance testing on that machine.
- **Blocked on:** Running the Undermoot test file (`Documents/undermoot-bench.html`), installing the driver, and re-running the test.

## 5. Address the external drives hanging off the dropped hub tree
- **Why it ranks where it does:** The external drives (`D:`, `E:`, `F:`, `H:`) still hang off the hub tree that previously dropped out and corrupted a drive, carrying a risk of data loss if left unaddressed.
- **Blocked on:** Replacing the daisy-chained Genesys hubs with one powered USB 3 hub into the USB-C port (noted as done on 09-25 in the brief, but the subsequent notes state the physical drives still hang off the old hub tree).

## 6. Decide on the Undermoot launch plan, art, and hosting
- **Why it ranks where it does:** The demo build, PWA packaging, smoke tests, and sales research are complete, but turning the game into revenue is stalled pending founder decisions.
- **Blocked on:** Nathan's decisions regarding outside playtesters, whether the procedural art is good enough to sell, creating an itch.io account, and hosting the demo on Cloudflare Pages.

---

### What the brief does not say
- The brief does not state whether Claude's "log out everywhere" security step was completed before the Surface was wiped on September 15.
- The brief does not record whether the HP tiny11 installation result was verified after it was started.
- The brief does not provide the specific external drive letters or contents beyond noting that `D:`, `E:`, `F:`, and `H:` hang off the hub tree and that `E:` contains a pirated-software stash and program installs.
