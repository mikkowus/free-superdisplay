# Setup guide — tablet as a second monitor (Option A: assemble the existing stack)

Goal: an Android tablet shows a **real extended desktop** (not a mirror) from your PC, over a **USB cable**, at the tablet's **native resolution**, with **basic touch** working on it. No new code — this is installing and connecting existing open-source pieces.

**Status:** setup phase. This guide has not been run end-to-end on Michael's machines yet; it's the recipe for the first hands-on session.

**Versions and links checked:** Wednesday, December 23, 2026, against the projects' GitHub release pages (via the GitHub API) and the UScreen site. Exact versions are pinned below so the guide and the downloads match.

---

## Test tablets, in the order to try them

| # | Tablet | Native resolution | Refresh | Why this order |
|---|---|---|---|---|
| 1 | Galaxy Tab S10 FE | **2304 × 1440** (verified against Samsung's official specs) | 90 Hz | Best drawing screen, USB 3 (fastest cable link), real S Pen later |
| 2 | Galaxy Z Fold 6 (open, main screen) | **2160 × 1856** | 120 Hz | Nearly square, so it's the odd one — good second test |
| 3 | onn 8.1" tablet (2026) | **1524 × 1000** | 60 Hz | USB 2.0 only, so the cable caps the bandwidth. Expect it to work, just not as smooth |

**You need:** a USB **data** cable (a charge-only cable will do nothing — if the PC doesn't react when you plug in, it's the cable), the PC, and about 30–45 minutes the first time.

---

## Part 1 — Windows (Apollo + Artemis + USB tethering)

Apollo is the host program. It's a fork of Sunshine with one big extra: it creates the fake (virtual) monitor for you, sized to the tablet, when a stream starts. Artemis is its matching Android app.

### Downloads (Windows path)

| What | Version (checked Dec 23, 2026) | Link |
|---|---|---|
| Apollo (PC host) | **v0.4.6** stable (Jul 13, 2025). Newer pre-release v0.4.7-alpha.1 exists (Aug 12, 2025) — skip it, use stable | Direct: https://github.com/ClassicOldSong/Apollo/releases/download/v0.4.6/Apollo-0.4.6.exe · All releases: https://github.com/ClassicOldSong/Apollo/releases |
| Artemis (tablet app) | **v20.2.6** stable (Aug 8, 2025). Newer pre-release v20.3.0-experimental.9 exists — skip it | Direct APK: https://github.com/ClassicOldSong/moonlight-android/releases/download/v20.2.6/artemis-nonRoot_game-release.apk · All releases: https://github.com/ClassicOldSong/moonlight-android/releases |

### Steps

1. **Clean up first (important).** Apollo's own release notes say to remove any *other* virtual-display software before using it, because two fake-monitor drivers fight each other. If Virtual-Display-Driver (VDD) is already installed on the PC from other use, uninstall it for now. (It comes back in the fallback in Part 3, and only there.)
2. **Install Apollo on the PC.** Run `Apollo-0.4.6.exe` and let it install. It also installs its virtual display driver (called SudoVDA) and adds its own certificate to Windows' trusted stores so the driver is accepted — that's expected, not a warning sign. Let it through the Windows Firewall prompts (private network).
3. **First run — make the Apollo login.** Apollo opens a web control page in your browser at https://localhost:47990 (same as Sunshine's — your browser will complain about the self-signed certificate; that's normal for a local page, proceed anyway). The first visit asks you to create a username and password. This is only for the local control page — remember it, you'll use it for pairing in step 7.
4. **Install Artemis on the tablet.** Download the APK from the link above (on the tablet itself is easiest), open it, and allow "install from this source" when Android asks. The file you want is `artemis-nonRoot_game-release.apk` — one APK, no picking between variants on the stable release.
5. **Samsung gotcha (Tab S10 FE and Fold 6):** Samsung's Game Booster / Game Helper can lock Artemis to a low frame rate. Either turn Game Booster off, or remove Artemis from it, before testing.
6. **Turn on USB tethering on the tablet.** Plug the tablet into the PC with the data cable first. Then on the tablet: **Settings → Connections → Mobile Hotspot and Tethering → USB tethering → on.** (On the onn tablet the wording is under Settings → Network & internet → Hotspot & tethering.) The PC will get a new network adapter — this is the cable acting as a little network, which is what makes the whole USB trick work.
7. **Find the PC's address on the tether link.** On the PC, open a command prompt and run `ipconfig`. Look for the adapter that appeared when you plugged in (it usually says "Remote NDIS based Internet Sharing Device" or similar) and note its IPv4 address — it's typically `192.168.42.x` or `192.168.137.x`. This is the address the tablet will connect to. It is *not* your Wi-Fi/LAN address.
8. **Pair the tablet with Apollo.**
   - Open Artemis on the tablet. If the PC doesn't appear on its own (auto-discovery often doesn't cross the tether link), tap **+ / Add host manually** and type the PC's tether address from step 7.
   - Tap the PC. Artemis shows a **4-digit PIN**.
   - On the PC, go back to the Apollo web page (https://localhost:47990), open the **PIN** page, and type the PIN in. The tablet is now paired and trusted.
9. **Set the resolution to the tablet's native one.** In Artemis: **Settings → Resolution** — pick (or add as a custom resolution) the exact native resolution of the tablet you're testing (see the table at the top: 2304×1440 for the Tab S10 FE, 2160×1856 for the Fold 6 open, 1524×1000 for the onn). Set the frame rate to the tablet's refresh rate (90 / 120 / 60) or 60 if it stutters. Apollo reads this and sizes its virtual display to match when the stream starts.
10. **Start the stream — pick "Desktop".** In Artemis, tap the PC, then the **Desktop** app entry. The stream should start, and on the PC a new monitor appears in **Settings → System → Display** at the tablet's resolution. Drag it to the side you want (left/right of your main screen) and make sure it's set to **Extend**, not Duplicate.
11. **Check it's really the second screen.** Drag a window off the edge of your main monitor — it should slide onto the tablet. Move windows back and forth once; if the mouse crosses at the wrong height, nudge the monitor up/down in that same Display settings page until the edges line up.
12. **Fix the internet gotcha (do this once).** USB tethering can make the PC try to use the *tablet* as its internet connection, which makes the PC's internet slow or weird while tethered. Fix by telling Windows the tether link is low priority:
    - Settings → Network & internet → Advanced network settings → open the tether adapter → More adapter options / Properties → Internet Protocol Version 4 (TCP/IPv4) → Properties → Advanced → **uncheck "Automatic metric"** and set **Interface metric: 100**. OK your way out.
    - (Same thing from an admin PowerShell, if you prefer: `Set-NetIPInterface -InterfaceAlias "<tether adapter name>" -InterfaceMetric 100`.)
    - Your normal adapter keeps its low automatic metric and stays the internet route; the tether link is now only used for traffic to the tablet's subnet — which is all the stream needs.
13. **Confirm basic touch works.** In Artemis, open **Settings → Input / touch settings** and set the touch mode to **direct / absolute touch** (not "trackpad" mode, which moves a cursor relatively like a laptop touchpad). Then, on the streamed desktop: tap a window's title bar — it should select where you tapped, not where the mouse happened to be. Drag a window across the tablet screen with one finger. Scroll with two fingers if the app supports it. That tap-where-you-touch behaviour is the v1 pass mark. Pen pressure is **not** part of v1 — the pen will act like a finger/mouse for now.

**Daily use after setup:** plug in → USB tethering on → open Artemis → tap PC → Desktop. The virtual monitor appears while streaming and goes away when you disconnect.

---

## Part 2 — Linux (UScreen)

On Linux there's nothing to assemble: UScreen is a finished version of this exact idea (EVDI virtual display, ADB over USB, hardware encode, touch and pen back). It is also the *clean* USB design — it talks over the USB-debugging connection directly, so **no tethering is involved at all**.

### Downloads (Linux path)

| What | Version (checked Dec 23, 2026) | Link |
|---|---|---|
| UScreen (Linux host + tablet APK, same release) | **1.2.22** (Dec 20, 2026) | Releases: https://github.com/majmichu1/UScreen/releases · Project site: https://majmichu1.github.io/UScreen/ |

Release files for 1.2.22 (all under https://github.com/majmichu1/UScreen/releases/download/v1.2.22/):

| File | For |
|---|---|
| `uscreen_1.2.22_amd64.deb` | Debian 12+, Ubuntu 22.04+, Mint, Pop!_OS |
| `uscreen-1.2.22-1.x86_64.rpm` | Fedora, openSUSE |
| `uscreen-1.2.22-PKGBUILD.tar.gz` | Arch, Manjaro, EndeavourOS, CachyOS |
| `uscreen-1.2.22-linux-x86_64.tar.gz` | Bazzite, Nobara, anything else |
| `uscreen.apk` | The tablet |
| `SHA256SUMS` | Checksums for all of the above |

### Steps

1. **Install the host package** for your distro (commands from the UScreen site):
   - Debian/Ubuntu: `sudo apt install ./uscreen_1.2.22_amd64.deb`
   - Fedora: `sudo dnf install --allowerasing ./uscreen-1.2.22-1.x86_64.rpm` (the project says to have RPM Fusion enabled first)
   - openSUSE: `sudo zypper install ./uscreen-1.2.22-1.x86_64.rpm`
   - Arch family: unpack the PKGBUILD tarball, then `makepkg -si`
   - Anything else: unpack the generic tarball, then `./scripts/install.sh`
   
   The package sets up the EVDI kernel module (the same interface DisplayLink docks use). If your machine has **Secure Boot on**, the module may need the usual DKMS signing / MOK-enrolment step before it will load — if the display never appears, this is the first suspect (see Troubleshooting).
2. **Start the daemon:** `systemctl --user enable --now uscreen` (the tarball installer does this for you).
3. **Install `uscreen.apk` on the tablet** (allow "install from this source" when asked). Keep the APK and the host on the **same version** — 1.2.22's notes specifically warn that a mismatched host/app pair causes weird behaviour (it showed up as a laggy pen), and the daemon now warns about it too.
4. **Turn on USB debugging on the tablet:** Settings → About tablet → tap **Build number** 7 times to unlock Developer options, then Settings → Developer options → **USB debugging → on**.
5. **Plug in the cable.** Accept the "Allow USB debugging?" prompt on the tablet (check "Always allow from this computer"). That's the whole connection step — the daemon sees the tablet over ADB, launches the UScreen app on it, and creates the virtual display at the tablet's native resolution and physical size.
6. **Arrange it like a monitor.** Open your desktop's Display settings: the tablet is there as a normal output. Position it next to your real screen and drag windows onto it. Touch works on it immediately; on the Samsung tablets the S Pen also works — as a real graphics tablet, pressure and tilt included (that's beyond our v1 spec, but UScreen ships it anyway).
7. **If something's off, run `uscreen doctor`** — it checks the setup and explains what's wrong in plain terms.

Reference setup UScreen is developed on: KDE Plasma / Wayland (Bazzite, Fedora, Arch all have user reports working). GNOME/Wayland and X11 got pen/touch mapping in 1.2.8 but, per the project's own FAQ, that mapping is *not yet confirmed on real hardware* — display and stream still work there, input mapping may need manual fiddling.

---

## Part 3 — Fallback on Windows: upstream Sunshine + Virtual-Display-Driver

Use this if Apollo misbehaves (see Troubleshooting) or if you'd rather be on the actively maintained upstream. It's the same idea with the two jobs split: **VDD** makes the fake monitor (always there, set by hand), **Sunshine** streams it, stock **Moonlight** or Artemis receives it.

### Downloads (fallback)

| What | Version (checked Dec 23, 2026) | Link |
|---|---|---|
| Sunshine (PC host) | **v2026.914.233613** stable (Sep 15, 2026). A newer pre-release, v2026.1222.190142 (Dec 22, 2026), exists — skip it | Windows installer (`.msi`): https://github.com/SunshineStream/Sunshine/releases/download/v2026.914.233613/Sunshine-Windows-AMD64-installer.msi · All releases: https://github.com/SunshineStream/Sunshine/releases |
| Virtual-Display-Driver (VDD) | **26.12.3** (Dec 3, 2026), Virtual Driver Control **2.0.1**, IddCx 1.11 | Control app (signed, installs the driver): https://github.com/VirtualDrivers/Virtual-Display-Driver/releases/download/26.12.3/VirtualDriverControl-2.0.1-x64.exe · All releases: https://github.com/VirtualDrivers/Virtual-Display-Driver/releases |
| Moonlight (stock Android client) | **v12.2** (Sep 12, 2026) | APK: https://github.com/moonlight-stream/moonlight-android/releases/download/v12.2/app-nonRoot-release.apk (get the **nonRoot** one) · All releases: https://github.com/moonlight-stream/moonlight-android/releases · Also on the Google Play Store as "Moonlight Game Streaming" |

### Steps (short version — same shape as Part 1)

1. **Uninstall Apollo first** (or at least its virtual display) — same rule as before: one fake-monitor solution at a time.
2. **Install VDD:** run `VirtualDriverControl-2.0.1-x64.exe`, install the driver from inside it, set the display count to 1, and add your tablet's native resolution (2304×1440 / 2160×1856 / 1524×1000) as a display mode if it isn't already offered. Confirm the fake monitor shows up in Windows Display settings and set it to **Extend**.
3. **Install Sunshine** (the `.msi`), open https://localhost:47990, create the login, same as Apollo.
4. **Point Sunshine at the fake monitor:** in the Sunshine web UI, Audio/Video settings, set the **Output Name** to the virtual display (so the stream shows the second screen, not your main one). If the Desktop app streams your main monitor instead, this setting is why.
5. **Tablet side:** Moonlight (or Artemis) — USB tethering on, add the PC by its tether address, pair with the PIN in Sunshine's web UI, set the stream resolution to the tablet's native resolution, start the **Desktop** app, set touch to direct/absolute mode. Identical to Part 1, steps 6–13, including the interface-metric fix.

---

## Part 4 — If USB tethering is a problem: gnirehtet

If a tablet/carrier build won't tether, or tethering kills something you need, the alternative cable link is **gnirehtet** (by the scrcpy authors): it gives the *tablet* network access *through the PC* over the USB-debugging connection, and Moonlight traffic rides that instead.

- Version (checked Dec 23, 2026): **v2.5.1** — but note the date: **Jul 9, 2023**. It hasn't had a release in over two years; it still works, just don't expect updates.
- Windows download: https://github.com/Genymobile/gnirehtet/releases/download/v2.5.1/gnirehtet-rust-win64-v2.5.1.zip · Releases: https://github.com/Genymobile/gnirehtet/releases
- Shape of it: unzip on the PC, run `gnirehtet run` with the tablet plugged in and USB debugging on; accept the VPN prompt on the tablet; then pair/connect in Artemis/Moonlight using the PC address gnirehtet provides. Treat this as plan B — tethering is simpler.

---

## Troubleshooting

**The PC doesn't appear in Artemis/Moonlight.**
Auto-discovery usually doesn't cross the USB tether link. Add the host manually with the PC's *tether* address (Part 1, step 7) — not the Wi-Fi address. Also check: Apollo/Sunshine is actually running, and Windows Firewall allowed it on private networks.

**Pairing PIN is rejected or pairing loops.**
Make sure you're typing the PIN into the host that's actually running (Apollo and Sunshine both use https://localhost:47990 — if both are installed, the wrong one may be answering; this is another reason to only have one installed). Reboot the PC after a GPU driver update before re-pairing — Apollo's notes call this out. If it still loops, unpair/remove the client in the web UI and pair fresh.

**Black screen on the tablet, but the stream "connects".**
Usually one of three things: (1) the stream is showing your *main* monitor while the window you want is on the virtual one — drag a window onto the tablet display in Windows Display settings and look again; (2) in the Sunshine fallback, the Output Name isn't set to the virtual display; (3) in Apollo, the virtual display didn't get created — check the per-client settings in Apollo's web UI (there's an "Always create Virtual Display" option) and make sure no other virtual-display driver is installed alongside it.

**Wrong resolution / blurry / black bars.**
The stream resolution in the client and the virtual display's resolution must *both* equal the tablet's native resolution (table at the top). A mismatch in either place means scaling, which is the blur. In Apollo, the client drives the virtual display size, so fix it in Artemis' resolution setting. In the VDD fallback, the mode has to exist in VDD's list *and* be selected in Windows Display settings *and* in the client. Also check Windows display scaling on the virtual monitor — 100% is the clean 1:1 test.

**PC internet breaks or gets slow while the tablet is plugged in.**
That's the tethering route hijack. Do the interface-metric fix (Part 1, step 12). If it's already done and it still happens, unplug, confirm the PC is back to normal, and try gnirehtet (Part 4) instead.

**Stutter or lag over the cable.**
Lower the frame rate in the client to 60, then lower the bitrate a notch. On the onn tablet, remember its USB is 2.0 — some stutter there is the cable, not the software. On Samsung tablets, check Game Booster isn't capping Artemis (Part 1, step 5). A charge-only or damaged cable can also silently fall back to slow charging-mode data rates — swap the cable before blaming the apps.

**Touch moves a cursor instead of touching where you tap.**
The client is in trackpad/relative mode. Switch it to direct/absolute touch in the client's input settings (Part 1, step 13).

**Apollo-specific weirdness (freezes, HAGS issues, stutter after an update).**
Known territory: Apollo's own v0.4.6 notes say if you get stutters on v0.4.x, dropping back to v0.3.7-hotfix-1 is their suggested test, and there's a v0.4.7-alpha.1 pre-release aimed at HAGS freezing. Be honest about the trade-off: **Apollo's last stable is Jul 2025 and its last pre-release is Aug 2025** — it is maintained much more slowly than upstream Sunshine (stable Sep 2026, pre-release Dec 22, 2026). If Apollo fights you more than once, switch to Part 3 and stay there.

**Linux: UScreen display never appears.**
Run `uscreen doctor` first. Then check, in order: USB debugging actually on and the prompt accepted; host package and APK on the *same version*; the EVDI module loaded (`lsmod | grep evdi`) — if it isn't, and you have Secure Boot on, it's the DKMS module-signing issue from Part 2, step 1.

**Linux: display works, pen/touch lands on the wrong screen.**
You're probably on GNOME or X11, where UScreen's input mapping is newer and not yet confirmed on real hardware (project's own FAQ). KDE/Wayland is the confirmed path. The display/stream half working means the install is fine — it's the mapping layer.

---

## What "done" looks like for v1

- [ ] Tab S10 FE shows the Windows desktop, extended, at 2304×1440, over the cable
- [ ] A window dragged from the main monitor lands on the tablet
- [ ] Tap selects where you tap; one-finger drag moves a window
- [ ] PC internet still works normally while it's all plugged in
- [ ] Same three checks on Linux with UScreen
- [ ] Fold 6 and onn tests after the Tab S10 FE passes
