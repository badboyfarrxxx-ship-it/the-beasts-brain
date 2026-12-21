---
status: active
project: meta
type: synthesis
created: 2026-12-21
---

## 1. Test and ship the VLC swipe-to-seek and exit-delay fixes

- **Why it ranks here:** Build runs 4 and 5 passed testing on the Surface (live picture while dragging, speed following the finger, and the stuck-on-close bug fixed), completing sub-projects 1 and 2 in [[Active Priorities]]. Testing and confirming this closes the active VLC work stream.
- **Blocked on:** Nothing; it is ready for Nathan's final check on the Surface.

## 2. Decide on the itch.io launch and Cloudflare hosting for Undermoot

- **Why it ranks here:** The free demo, full game, and installable PWA are built and tested across laptop, phone, and no-driver hardware, but steps 0 and 2 in [[Selling Undermoot]] (outside playtesters, measured play time, the art decision, and hosting the installable app) remain open.
- **Blocked on:** Nathan's decisions on outside playtesters, art, creating the itch.io and Cloudflare accounts, and where to host the Pwa demo.

## 3. Post-wipe credential rotation and Equifax credit ban decision

- **Why it ranks here:** This is a security item from [[Security incident 2026-09-12]] carried over across multiple daily notes. While the phone credentials, Gmail, Microsoft, and GitHub accounts were rotated on 09-12 and the Surface was wiped on 09-15, the remaining list (`H:\Surface backup 2026-09-12\sites-to-rotate-PRIORITISED.txt`), checking Claude log-outs, and deciding on an Equifax credit ban are still open and carry real risk if left.
- **Blocked on:** Working through the priority file on `H:`, checking Claude logout status, and Nathan's decision on the credit ban.

## 4. Install the NVIDIA graphics driver on the HP laptop

- **Why it ranks here:** The HP (GeForce 710A) runs on Windows' software renderer, forcing Chrome to fall back and causing the Undermoot benchmark to run at 3 to 11 fps. Running the benchmarked test file (`Documents/undermoot-bench.html`) and installing NVIDIA's R470 branch unblocks proper game testing on that machine.
- **Blocked on:** Nathan running the initial test file on real hardware, then downloading and installing the driver.

## 5. Replace the daisy-chained Genesys hubs with a powered USB 3 hub

- **Why it ranks here:** The external drives (`D:`, `E:`, `F:`, `H:`) still hang off the hub tree that dropped out and corrupted a drive on 09-01. Although less urgent since the Windows rebuild placed `Program Files` and `Users` on the internal `C:`, leaving the external drives on the faulty hub tree carries hardware risk.
- **Blocked on:** Acquiring and swapping in the single powered USB 3 hub into the USB-C port.

## 6. Point the camera wall at the remaining real cameras

- **Why it ranks here:** While the eufy camera was successfully brought live on 09-19 as proof of the chain (ffmpeg, server, browser), Smart Life (Tuya), Yi IoT, and VicoHome still need their brand-specific configurations, firmware preparation (such as `yi-hack-v4` for Yi IoT), and `cameras.json` entries filled out.
- **Blocked on:** Camera-side configuration steps (ONVIF switches, firmware flashing, and path discovery).

## 7. Review and publish the drafted backtalk upstream issue (#54)

- **Why it ranks here:** The local patch (`cd7198b`) for the Whisper repetition loop was implemented and tested, and a clean issue description was drafted in `my-agent/drafts/backtalk-issue-whisper-repetition-loop.md`. Publishing this upstream shares the fix and unblocks tracking.
- **Blocked on:** Nathan reviewing the draft and posting it to GitHub.

---

### What the brief does not say

- Whether the Claude "log out everywhere" action was performed prior to the 09-15 Surface wipe.
- Nathan's final decisions regarding the procedural art quality of Undermoot for selling.
- Whether the temporary firewall rule opened during the Undermoot phone test has been removed.
- The outcome of Nathan's review of the drafted vault root `CLAUDE.md` pull request.
