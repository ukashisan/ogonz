# Handoff: install Ogonz on the Fire TV

Status (2026-12-09): everything is built and published. What's left is
installing the app on the Firestick and running the park on a computer. That
work has to happen on the user's computer, because a cloud session can't
reach the home network.

## What exists

- **Repo:** `ukashisan/ogonz`, branch `main` (PR #5 merged, commit 784969b).
- **Park server:** `npm start` (`server/server.js`, Node 22+, no
  dependencies).
  - Runs the simulation and saves to `ogonz-save.json`.
  - Serves the game on port 8080 and answers LAN discovery on UDP 41234.
  - Prints the computer's LAN address on startup.
- **Fire TV app:** `tv/` (Java WebView, package `app.ogonz.tv`, minSdk 22).
  - CI (`.github/workflows/tv.yml`) builds the APK and publishes it as release
    `tv-latest`:
    https://github.com/ukashisan/ogonz/releases/download/tv-latest/ogonz-tv.apk
  - The server's `/apk` route redirects to that same file.
  - The APK is signed with `tv/app/ogonz.keystore`, so newer builds install
    over older ones.
- **On the TV:** the app finds the computer by UDP broadcast, or the address
  can be typed in. Play/pause, fast-forward and rewind change the speed;
  Menu returns to the connection screen.

## Remaining steps (run on the user's computer)

Firestick: Fire TV Stick 4K, last known IP `192.168.2.20` (DHCP; it was
`.75` before). ADB debugging must be on.

1. Get the code and start the park:
   ```sh
   git clone https://github.com/ukashisan/ogonz && cd ogonz
   npm start          # leave running; allow Node through the firewall (private networks)
   ```
2. Install the app with adb:
   ```sh
   curl -LO https://github.com/ukashisan/ogonz/releases/download/tv-latest/ogonz-tv.apk
   adb connect 192.168.2.20:5555     # accept "Allow USB debugging" on the TV, tick Always allow
   adb devices -l                     # must say "device", not "unauthorized"
   adb -s 192.168.2.20:5555 install -r ogonz-tv.apk
   adb -s 192.168.2.20:5555 shell monkey -p app.ogonz.tv -c android.intent.category.LAUNCHER 1
   ```
   Getting adb:
   - Mac: `brew install android-platform-tools`
   - Windows PC "mastercontrol": `C:\sideloader2\sideloader_deps\platform-tools\adb.exe`
3. Check:
   - The TV should show the park within a few seconds.
   - Screenshot: `adb -s 192.168.2.20:5555 exec-out screencap -p > shot.png`
   - Logs: `adb -s 192.168.2.20:5555 logcat -d | grep -i -E "ogonz|chromium"`

## If something fails

- **`adb connect` times out:** the TV's IP has changed. Find it under
  Settings → My Fire TV → About → Network, or scan the subnet for port 5555.
- **The app shows "No park found":** check that the computer and the TV are
  on the same Wi-Fi, that `npm start` is running, and the firewall. Or type
  the address `npm start` printed.
- **The page shows "Looking for the park on your computer…":** the server
  stopped. Restart `npm start`; the page reconnects by itself.

## Untested so far

- The APK has never run on a real Firestick; CI built it, nothing more.
- UDP discovery has only been tested locally.

## Letting a cloud Claude session do the install

The session needs the user's computer attached:
1. In the Claude desktop app on that computer, open Settings → Claude Code →
   Remote Control, turn it on, and add a project folder (not the home folder).
2. Ask the session to connect to that computer.

On 2026-12-09, "mastercontrol" was listed but offline, and the Mac wasn't
listed at all.
