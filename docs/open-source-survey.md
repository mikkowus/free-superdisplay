# Open-source survey: free SuperDisplay alternative

Survey date: **December 23, 2026**. All repo facts below were checked against the actual repos / project pages on that date. Where a date is a "last push" or "latest release," it's what the repo showed that day.

**V1 spec this survey is against:** Windows AND Linux hosts · USB only · basic touch back to the host (pen pressure deferred) · true extended desktop at the tablet's native resolution · personal use first, fastest/easiest path, reuse open source, ignore publishing and Windows driver signing for now.

## TL;DR

- **Windows half already exists as an assembled stack:** Apollo (Sunshine fork with a built-in virtual display) + Moonlight/Artemis on the tablet + USB tethering for the link. People are already running tablets as extra monitors this way. Zero new code needed for a first demo; the work is setup and a USB link.
- **Linux half already exists as a finished product:** **UScreen** (MIT, Rust) does *exactly this project* on Linux — EVDI virtual display, ADB-over-USB transport, hardware encode/decode, touch *and* pen, ~15–22 ms measured latency, release 1.2.22 on Dec 20, 2026. On Linux the honest recommendation is "use it / study it / fork it," not "build our own."
- **The only genuinely missing piece in the whole design is a clean USB transport for the Moonlight protocol on Windows**, because Moonlight's video/control channels are UDP and `adb reverse` only forwards TCP. Working workarounds exist (USB tethering, gnirehtet-style reverse tethering, and one 2026 Moonlight fork with a UDP↔TCP bridge over ADB). That's glue, not new protocol work.
- **License shape if we ever publish:** the virtual-display drivers are MIT/permissive, the streaming stack (Sunshine/Moonlight) is GPL-3.0, and the remote-desktop stacks (RustDesk, Deskreen, Weylus) are AGPL-3.0. Forking Moonlight/Sunshine makes the whole product GPL-3.0. Building on UScreen's approach (MIT host + LGPL libevdi) keeps things permissive on Linux.

---

## 1. Windows virtual display drivers (IddCx)

An IddCx (Indirect Display Driver Class eXtension) driver is a *user-mode* driver — it can't blue-screen the machine the way a kernel driver can, and Windows treats its output as a real monitor you can extend the desktop to. This is the only sane way to get a virtual monitor on Windows.

| Project | Repo | License | Status (Dec 23, 2026) | What it gives us |
|---|---|---|---|---|
| Microsoft IddSample | github.com/microsoft/Windows-driver-samples (`video/IndirectDisplay`) | Microsoft sample license (MS-PL family; the community forks state "MIT and CC0 or Public Domain for changes I made, consult Microsoft for their license") | Reference code, updated with the WDK samples; IddCx 1.4-era sample | The starting point everyone forks. Enumerates one monitor, demonstrates the swap-chain processing loop, and then *does nothing with the frames* — all production behaviour is TODO blocks. Fine as a learning base, not usable as-is. |
| **Virtual-Display-Driver (VDD)** | github.com/VirtualDrivers/Virtual-Display-Driver | **MIT** | **Very active.** Release line in the 26.x series, fixes in "26.12.2" (Dec 2026), WinGet package `VirtualDrivers.Virtual-Display-Driver` (carries 25.7.23), IddCx 1.11, signed x64 + ARM64 packages, HDR (Win11 23H2+), custom EDID, per-resolution/refresh config via XML / named pipes | A finished, installable virtual monitor: any resolution/refresh, including a tablet's exact native mode (e.g. 1524×1000). This is the driver Sunshine/OBS/VR users already install. **We would not write a driver at all — we'd install this.** |
| SudoVDA | github.com/SudoMaker/SudoVDA | MIT / CC0 (same sample lineage) | Repo last updated **Apr 14, 2025** — quiet as a standalone repo, but it's the driver *bundled inside Apollo*, which is where its development effectively happens. IddCx 1.10, installed with a project certificate (`CN=sudovda@su.mk`) added to Trusted Root/Publishers | Creates/removes a virtual display *on demand when a stream starts*, sized to the connecting client, with a fixed per-client identity so Windows remembers the layout. That on-demand behaviour is exactly right for a tablet monitor. Comes free if we use Apollo. |
| RustDeskIddDriver | github.com/rustdesk-org/RustDeskIddDriver | MS-PL (Microsoft Public License) | Created 2022; small repo, plug-in/plug-out monitors + mode updates, ships with a test app (`RustDeskIddApp`) showing how to install the driver and create the device from code | Useful mainly as a *code example* of driving an Idd driver programmatically (create device, install, plug/unplug monitors). If we ever wrote our own host app that manages a virtual display itself, this is the pattern to copy. Not needed if VDD/Apollo handle display creation. |
| ge9 / roshkins IddSampleDriver forks | github.com/ge9/IddSampleDriver, github.com/roshkins/IddSampleDriver | MIT / CC0 | Older, mostly superseded by VDD and SudoVDA | Historical. VDD began as a fork of this line. No reason to start here in 2026. |

**Signing/testing notes (Windows):**
- VDD ships **signed** release packages (signed through SignPath, per the project and third-party guides), so on x64 Windows it installs *without* enabling test signing. ARM64 may still need test signing on some Windows builds.
- SudoVDA (via Apollo) installs with the project's own certificate added to the Trusted Root and Trusted Publishers stores — also no test-signing mode, but you're trusting the project's cert.
- If we built our *own* driver from the Microsoft sample, personal use would mean either test-signing mode (`bcdedit /set testsigning on`, with the desktop watermark and Secure Boot off) or self-signing + trusting our cert like SudoVDA does. Avoidable entirely by using VDD or Apollo — another reason not to write a driver.
- Practical warning from VDD's own docs: uninstall VDD before major GPU/chipset driver updates; a virtual display driver can scramble display priority and cause a black screen on boot (recoverable via Safe Mode uninstall).

**Verdict, Windows display:** solved problem. Install VDD (or take SudoVDA via Apollo). Nothing to write.

---

## 2. Linux virtual display

Linux has four real routes, in order of how turnkey they are for a *live desktop session*:

### a) EVDI (DisplayLink) — the route UScreen uses
- **Repo:** github.com/DisplayLink/evdi — DisplayLink (Synaptics).
- **License — split, read carefully:** kernel module **GPL-2.0**, `libevdi` library **LGPL-2.1-or-later** (changed from LGPL-2.1-only in the 1.14.x line), everything else MIT. GitHub's repo-level tag says "MIT," which is only true of the leftover files.
- **Status:** actively maintained. Latest release **v1.15.1, Sep 15, 2026** (preliminary kernel 7.2 support in 1.15.0, Jul 2026). Ships via DKMS; distro packages exist (Debian ships evdi-dkms in main).
- **What it gives us:** a DRM virtual display whose frames are handed to a user-space program through libevdi — i.e. the display *and* the frame source for our encoder in one piece. It's how DisplayLink docks work. UScreen (below) is the proof this is the right Linux foundation: virtual output at the tablet's own resolution and physical size, visible in Display settings, no dummy plug.
- **Cost:** an out-of-tree kernel module built by DKMS; needs the module loaded and permissions set up. No signing problem like Windows (unless Secure Boot is on, in which case DKMS module signing / MOK enrolment is the usual dance).

### b) Compositor-native virtual outputs — no kernel module at all
- **GNOME / Mutter (46+):** the XDG Desktop Portal ScreenCast API can create a **virtual monitor** (`SourceType::Virtual`) on the fly — no root, no kernel module. Capture comes back through the same portal via PipeWire, and input can go back through the RemoteDesktop portal. Also `gnome-shell --headless --virtual-monitor WxH` for a fully headless session, and GNOME Remote Desktop builds on this.
- **KDE / KWin:** virtual outputs via its screencast protocol / portal virtual source; `krfb-virtualmonitor` is a small existing tool that asks KWin for a new output and serves it over VNC.
- **wlroots (Sway, Hyprland, etc.):** the headless backend creates `HEADLESS-*` outputs at any mode (`create_output` over Sway's IPC); capture via wlr-screencopy. Sunshine's `wlr` capture backend can capture these virtual outputs.
- **X11:** the old, reliable path — `xserver-xorg-video-dummy` (the "dummy driver") or a virtual screen in xorg.conf, then any X11 capture. Works everywhere X11 does, irrelevant on Wayland sessions.
- **Trade-off:** compositor-native is zero-install and permission-friendly, but it's per-compositor work (GNOME ≠ KDE ≠ wlroots code paths) and mostly gives you *capture of* a virtual output rather than one unified API. Good fallback, more glue.

### c) VKMS — real, but a testing tool, not a product path
- **What it is:** the kernel's built-in Virtual Kernel Mode Setting driver (docs at docs.kernel.org/gpu/vkms.html), GPL-2.0 as part of the kernel. Software-only KMS device for testing and headless machines; recent kernels add configfs so you can assemble instances (planes/CRTCs/encoders/connectors) at runtime.
- **The catch, found the hard way by others in 2026:** stock vkms has **no EDID support**, and GNOME/Mutter refuses a monitor with no EDID — so on GNOME Wayland a stock vkms output simply doesn't become a usable monitor. An out-of-tree patched fork, `monitorize-vkms` (dynamic EDID generation, DKMS), does work and has been used to put a 1920×1080 extended monitor on GNOME 49 and stream it (via RustDesk), but it's a patched kernel module with symbol clashes against stock vkms that need stripping. Interesting, fragile, not the fastest path.

### d) What Sunshine does on Linux (capture, not display creation)
Sunshine does **not** create virtual displays on Linux. It *captures* existing outputs with several backends (from its own config docs, checked Dec 2026):
- `kms` — DRM/KMS grab (needs `CAP_SYS_ADMIN`), `wlr` — wlroots screencopy (can capture Hyprland virtual displays), `kwin` — KWin screencast, `portal` — XDG portal + PipeWire, `x11` — XCB (slowest), `nvfbc` — NVIDIA framebuffer capture.
So a Sunshine-on-Linux build still needs one of (a) or (b) above to *create* the extra display; Sunshine then captures and encodes it. Apollo's built-in virtual display is **Windows-only**; its README says Linux support is "planned."

**Verdict, Linux display:** use EVDI (proven, one API, exactly what UScreen does), with compositor-native virtual outputs as a no-kernel-module alternative on GNOME 46+ / KDE / wlroots. Avoid VKMS for a real product.

---

## 3. Streaming / capture / encode stacks

### Sunshine + Moonlight — the centre of the Windows plan
- **Sunshine (host):** github.com/SunshineStream/Sunshine (the old LizardByte/Sunshine address is the same project). **GPL-3.0**, C++. **Very active:** ~45k stars, org repos updated Dec 22–23, 2026; latest stable release v2026.914.233613 (Sep 15, 2026) with newer Dec 2026 prereleases.
  - **Gives us:** desktop capture (Windows: DXGI Desktop Duplication `ddx`, or Windows Graphics Capture `wgc`; Linux: see §2d), hardware encode for **NVIDIA NVENC, AMD, Intel** (plus software fallback), the Moonlight/GameStream protocol (pairing, RTSP control, encrypted RTP video, input channel), a web UI for pairing/config, and input injection on both OSes (see §5). In other words: everything except the virtual display and the USB link.
  - **Caveat (new in current Sunshine):** full driver-backed virtual HID (raw-input keyboard/mouse, most gamepads) now goes through LizardByte's **libvirtualhid / Virtual HID Driver, which needs a paid machine licence**. Without it, Sunshine falls back to **SendInput for keyboard/mouse** and ViGEmBus for Xbox 360/DS4 pads. For our v1 (basic touch → pointer), the free SendInput / synthetic-pointer path is enough — but "Sunshine is 100% free for full input" is no longer strictly true, and that's worth knowing before building on it.
- **Moonlight (clients):** github.com/moonlight-stream — `moonlight-qt` (desktop), **`moonlight-android`** (Android), `moonlight-ios`, and **`moonlight-common-c`** (the GameStream protocol core, C). **All GPL-3.0.** Org repos updated Dec 23, 2026 — actively maintained. Moonlight Android: Java, ~7.9k stars, hardware MediaCodec decoding, touch/mouse/gamepad/pen input back to the host.
  - **Can we reuse/fork the Android client?** Yes — that's the intended pattern (there are many live forks: Artemis, and even a Fold-specific "moonlight-fold" fork from Oct 2026). Forking it means our Android app is **GPL-3.0** too, and upstream asks derivative apps to change the name/app ID (the Fold fork does exactly this). Reusing it saves us writing a decoder, a protocol client, pairing, and input handling — months of work.
  - **The USB problem, stated plainly:** Moonlight is an **IP** protocol. Its video/audio/control streams are largely **UDP**. `adb reverse`/`adb forward` carry **TCP only**, so you cannot just ADB-tunnel stock Moonlight. See "USB transport" below — this is *the* technical gap in the whole project.
- **Apollo + Artemis (the Sunshine fork aimed at exactly this use):**
  - Apollo: github.com/ClassicOldSong/Apollo, **GPL-3.0**, Sunshine fork. Headline feature: **built-in virtual display via SudoVDA** that is created when a stream starts, sized to the client's native resolution/refresh, with a fixed identity per client, then removed when the stream ends; headless mode for dual-GPU laptops, no dummy plug. **Windows-only virtual display.** Last push to the original repo was **May 21, 2026**, and its stable line is v0.4.6 (Jul 2025) / v0.4.7-alpha — clearly slower-moving than upstream Sunshine in late 2026 (a separate "Apollo 2026" continuation fork also exists). Still the most turnkey Windows host for "tablet as a monitor."
  - Artemis (formerly Moonlight Noir): github.com/ClassicOldSong/moonlight-android, **GPL-3.0**, Apollo's paired Android client, "currently the best fork of Moonlight … for office usage" per its README, with integrated virtual-display controls from the client side.
  - **Gives us:** on Windows, Apollo + Artemis is the closest thing to SuperDisplay that already exists: plug in, stream starts, a monitor at the tablet's native resolution appears. The gap vs. our spec is the same USB/UDP transport issue, plus Apollo's slower maintenance.

### USB transport for an IP streaming protocol (the real glue problem)
Options people are actually using in 2026, in order of preference for v1:
1. **USB tethering (RNDIS/NCM).** Turn on USB tethering on the tablet; the PC gets a real IP address on the cable's subnet; stock Moonlight connects to that address. True IP link, UDP works, no code. Downside: it's a tether (the tablet offers the PC internet over it — you may need to remove the default route on the USB interface, which at least one 2026 Sunshine-tablet plugin does automatically), and the user has to toggle a setting. Multiple 2026 write-ups and plugins (e.g. Noctalia's Tablet Display plugin, the `subdisplay` glue script) use exactly this and note it beats Wi-Fi for frame rate and latency.
2. **gnirehtet (reverse tethering)** — github.com/Genymobile/gnirehtet, **Apache-2.0**, by the scrcpy authors. Gives the Android device network access *through* the PC over ADB (relay on PC + a small VPN app on device). Used in the wild to run Apollo/Moonlight tablets over USB. More moving parts than tethering (a VPN prompt on the tablet, an extra relay), but no tethering plan/setting issues.
3. **ADB reverse + a UDP↔TCP bridge.** At least one Dec 2026 Moonlight-Android fork (jonas-oliveira-coder/moonlight-android, with a matching Sunshine fork) implements a "hybrid USB connection": USB tethering if present, else `adb reverse` for the TCP ports plus a local **UDP↔TCP bridge on port 48015** so the UDP stream can cross ADB. Proof it can be done, but it's a young single-author fork — treat as a reference implementation, not a dependency.
4. **Skip IP entirely (the UScreen design).** UScreen's host daemon just forwards its own ports over `adb` and speaks its own TCP-friendly protocol to its own Android app. If we ever write our own protocol instead of reusing Moonlight's, ADB forwarding is enough and the UDP problem disappears. This is the strongest argument for the UScreen architecture — and the strongest argument against reusing Moonlight for a USB-first product.

### Deskreen — open, but the wrong shape
- github.com/pavlobu/deskreen, **AGPL-3.0**, TypeScript/Electron. Streams the desktop with **WebRTC to a browser** on the tablet — no client app at all.
- Status: slowing. Last commit Jul 8, 2026, latest release v3.2.16 (Jul 2026), health trackers call it "slowing / 0 contributors in the last 90 days."
- **Limits for us:** the open Community Edition is feature-limited (a Pro edition is planned), it has **no virtual display of its own** — its own README says they're still "looking for a solution to get rid of Dummy Display Plugs" and need native drivers for Win/Mac/Linux. So Deskreen gives us a WebRTC screen-share, not an extended monitor, and no touch story worth reusing. **Verdict: reference only. Not a base.**

### spacedesk — nothing to reuse
- spacedesk (datronicsoft) is **closed source / proprietary**. Free for private, non-commercial use under an expiring licence; commercial use is a paid licence. There is no public source for its driver, protocol, or viewer to build on. It's the commercial benchmark (its own Windows driver + viewer, touch/pen back), and that's all it is for this project. **Verdict: competitor, not a building block.** (Note: unrelated third-party tools sometimes bundle the *open-source VDD* for their extended mode — that's VDD being reused, not spacedesk.)

### scrcpy — wrong direction, right teacher
- github.com/Genymobile/scrcpy, **Apache-2.0**, C/Java. **Very active:** v5.1 released Dec 11, 2026, ~150k+ stars.
- Direction is reversed (it mirrors the *Android* screen to the PC), so none of its video path is reusable for us. What *is* worth borrowing/learning:
  - **ADB transport done right:** push a small server to the device over ADB, talk over an ADB tunnel socket, no installed app, no root. This is the cleanest known pattern for "host program ↔ Android over one USB cable," and it's Apache-2.0 so code-level reuse is licence-friendly.
  - **Its Android-side server and input-injection code** (it injects input *into* Android; we need the mirror image of that on the tablet side — capturing touch — and on the host side).
  - **gnirehtet** (above) comes from the same authors and solves our USB-networking problem.
  - Newer scrcpy even has Android *virtual display* support (running apps on a separate device-side display) — device-side, not useful here, but shows how far the ADB tooling goes.
- **Verdict: study it for the ADB/USB pattern and reuse gnirehtet; don't build on scrcpy itself.**

### RustDesk — capture/input reference, AGPL price tag
- github.com/rustdesk/rustdesk, **AGPL-3.0**, Rust (+ Flutter UI), very active, ~136k stars.
- Its `scrap` crate (`libs/scrap`) is a clean cross-platform capture abstraction: **Windows DXGI Desktop Duplication, Linux X11 + Wayland via xdg-desktop-portal/PipeWire (GStreamer), macOS Quartz** — a good reference for how to structure our own capture layer if we ever write one.
- Its Windows virtual display is the separate RustDeskIddDriver (§1); on Linux headless it leans on dummy plugs / xorg dummy driver.
- It's a *remote desktop* (mirrors an existing session, ID/relay model), not an extended-monitor product, and AGPL-3.0 is the most restrictive licence in this survey (network-use copyleft). **Verdict: read `scrap` for design, don't fork RustDesk.**

### OBS / virtual-camera tricks — a dead end for this
OBS Virtual Camera makes a *camera* device, not a monitor; Windows has no built-in "virtual monitor" output from OBS. The useful OBS-adjacent pattern is the reverse: OBS users install **VDD** to give OBS a screen to capture. Nothing in OBS gives us a display, a low-latency tablet client, or touch. **Verdict: not a building block.** (The one exception: OBS's capture/encode plumbing is a fine reference, but Sunshine already does this better for our purpose.)

### UScreen — the discovery of this survey (Linux)
- **Repo:** github.com/majmichu1/UScreen, **MIT** (Rust host; bundles an LGPL-2.1-or-later libevdi client), site: majmichu1.github.io/UScreen.
- **Status:** young and fast-moving — ~169 stars, release **1.2.22 on Dec 20, 2026**, weekly Saturday releases, external users reporting working installs (Arch + KDE, Fedora 44 KDE). Single maintainer (majmichu1) — bus-factor risk is real.
- **What it is:** a finished, packaged implementation of *this exact project* for Linux hosts: EVDI virtual display at the tablet's native resolution/physical size → NVENC/VAAPI (or x264) hardware encode → **ADB-over-USB** to a native Android app (Android 8.1+, MediaCodec decode) → touch **and** S Pen (pressure, tilt, eraser, button) back as a real Linux graphics-tablet device via uinput. Measured **~22 ms median (H.264) / 15–18 ms (HEVC)** encode→display on its reference setup (Bazzite, KDE Plasma 6 Wayland, RTX 5060, Galaxy Tab S9 Ultra). Packages for Debian/Ubuntu, Fedora/openSUSE, Arch, plus a tarball. No Wi-Fi, no tethering, no dummy plug, no account.
- **What it gives us:** on Linux, *everything*. Even if we don't adopt it, its architecture (EVDI + ADB-forwarded custom protocol + MediaCodec client + uinput) is the proven template, and it's MIT, so forking or borrowing is licence-clean.
- **Limits:** Linux host only (no Windows host at all), KDE/Wayland is the reference desktop (GNOME/X11 input mapping is newer and, per its own FAQ, not yet confirmed on real hardware for pen/touch mapping), and it's one maintainer's project.

---

## 4. Android client side

| Option | Repo / source | License | Notes |
|---|---|---|---|
| **Moonlight Android** | github.com/moonlight-stream/moonlight-android | GPL-3.0 | The obvious client if the host is Sunshine/Apollo. Hardware decode (MediaCodec), touch as mouse/absolute pointer, gamepad, pen support in the protocol. Updated Dec 23, 2026. Fork it, rename it, keep it GPL. |
| **Artemis** (Moonlight Noir) | github.com/ClassicOldSong/moonlight-android | GPL-3.0 | Moonlight fork paired with Apollo; adds client-side controls for Apollo's virtual display (resolution/refresh requests). The right client if we use Apollo on the host. |
| Moonlight forks with USB work | e.g. github.com/jonas-oliveira-coder/moonlight-android | GPL-3.0 | Adds USB-tethering detection + ADB reverse tunnel with a UDP↔TCP bridge (§3). Small/young, but it's prior art for the exact missing piece. |
| **UScreen's Android app** | part of github.com/majmichu1/UScreen (APK in each release) | MIT | Native app, MediaCodec decode, touch + pen capture, launched automatically by the host daemon over ADB. The model to copy if we write our own client: it does *less* than Moonlight (no pairing, no game protocol) and that's why it's simpler. |
| Weylus web client | part of github.com/H-M-H/Weylus | AGPL-3.0-or-later (mixed with BSD-3-Clause parts; GitHub tags the repo NOASSERTION) | No app at all — a web page served by the host captures touch/pen in the browser and shows the stream. Clever and zero-install, but browser video/input latency and the separate virtual-display setup make it a worse fit than a native app for a monitor. Weylus itself is also quiet now: latest release 0.11.4 is over a year old, no commits in the last ~90 days per trackers. |
| Deskreen viewer | part of pavlobu/deskreen | AGPL-3.0 | Browser viewer over WebRTC. Same browser-client trade-offs as Weylus, plus no input story for a monitor use case. |

**What a from-scratch client would need** (if we ever write one): a Surface + MediaCodec H.264/HEVC decoder loop, a socket to the host, touch-event capture and forwarding, and keep-awake/fullscreen handling. That's genuinely small — UScreen's app is the proof — *provided* the host protocol is ours. The expensive client is Moonlight's, because the GameStream protocol is big; that's why forking beats writing there.

---

## 5. Touch injection back to the host

Our v1 need is narrow: tablet touch → host pointer, on the virtual display only.

**Windows**
- **SendInput (user32)** — the standard, no driver, no licence. Absolute mouse positioning with `MOUSEEVENTF_ABSOLUTE | MOUSEEVENTF_VIRTUALDESK` maps a point onto the multi-monitor desktop, so "touch on tablet = click at that spot on the virtual monitor" is a coordinate transform plus SendInput. This is what Sunshine falls back to for keyboard/mouse, and it's enough for basic touch-as-pointer.
- **Synthetic pointer injection (`InitializeTouchInjection` / `InjectTouchInput`, Win10 1809+)** — the proper API when you want touches to arrive as *touch/pen* rather than mouse clicks. Sunshine's Windows input code already does this (runtime-resolved function pointers, touch-slot management for up to 10 contacts). If we fork Sunshine/Apollo, we inherit this. If we write our own host glue, this is the API to call — still no driver needed.
- **Virtual HID (VHF / a UMDF HID driver)** — needed only when apps demand real HID devices (raw-input games) or for virtual gamepads. That's the layer Sunshine now licences (libvirtualhid) and ViGEmBus used to fill for gamepads (ViGEmBus is end-of-life). **Out of scope for v1 basic touch.** Avoid writing a HID driver; it's the Windows-signing problem all over again.

**Linux**
- **`/dev/uinput`** — the one true answer. Create a virtual input device (mouse, touchscreen, or graphics tablet) from user space and write input events; every desktop sees it as real hardware. Needs write access to `/dev/uinput` — the standard setup is a `uinput` group + udev rule (Weylus's and Sunshine's docs both spell this out; Sunshine requires uinput access for its virtual keyboard/mouse/gamepad on Linux). UScreen uses this to present the S Pen as a real tablet device; for basic touch we'd create a virtual touchscreen/pointer and map it to the virtual output.
- **Compositor portals (Wayland)** — the XDG RemoteDesktop portal can inject pointer/keyboard input with a user grant, no uinput permissions needed. Nicer permission story, per-compositor quirks, and it's session-mediated (slightly more latency/indirection). Reasonable v2 refinement on GNOME/KDE; uinput is the v1 workhorse.
- **X11:** XTest (`libXtst`) fake input — trivial, X11-only, fallback of last resort.

**Verdict, input:** nothing to invent. Windows = SendInput now, synthetic touch injection when we want real touch; Linux = uinput. Both are already implemented inside Sunshine (GPL) and UScreen/Weylus (MIT/AGPL) if we want reference code.

---

## 6. Licence compatibility (if we ever publish)

Personal use: none of this matters — you can combine anything on your own machines. Publishing changes it:

| Piece | Licence | Effect on a combined product |
|---|---|---|
| VDD, SudoVDA, Microsoft sample lineage | MIT / CC0 / MS-PL | Permissive. Can be bundled with anything, including a GPL product. MS-PL (RustDeskIddDriver) is a weak-copyleft *file-level* licence — keep its files under MS-PL, don't relicence them. |
| EVDI | module GPL-2.0, libevdi LGPL-2.1-or-later, rest MIT | Normal Linux pattern: we *use* the kernel module and *link* libevdi. LGPL linking is fine from both permissive and GPL code as long as the library stays replaceable/attributed. UScreen already ships this combination under an MIT umbrella with the LGPL piece kept separate — copy that structure. |
| Sunshine, Apollo, Moonlight (all clients + common-c) | **GPL-3.0** | **The gravity well.** Fork or link these and the combined work we distribute must be GPL-3.0 with source offered. GPL-3.0 is compatible with MIT/CC0 components (they flow in) and with AGPL-3.0 (GPLv3 §13 allows combining with AGPLv3 into an AGPL-governed whole). It is **not** compatible with GPL-2.0-only code in a single combined work — not an issue here since the GPL-2.0 piece (evdi module) stays a separate kernel module we don't distribute as part of the app. |
| RustDesk, Deskreen, Weylus | **AGPL-3.0** | Strongest copyleft here, including the network-use clause. Combining AGPL code with our GPL-3.0 code is allowed but the result is effectively AGPL. Simplest policy: **don't build on these** — read them for design only (which is what this survey does). Weylus adds a wrinkle: its licence is mixed (AGPL-3.0-or-later + BSD-3-Clause parts, flagged NOASSERTION by GitHub), so even its status needs a file-by-file check before any reuse. |
| scrcpy, gnirehtet | Apache-2.0 | Permissive and GPL-3.0-compatible. Safe to reuse code from, with notices. |
| UScreen | MIT (+ bundled LGPL libevdi) | The permissive anchor. A product built UScreen-style (own protocol + EVDI + own Android app) can stay MIT/permissive on Linux. |
| libvirtualhid / Virtual HID Driver (Sunshine's) | Proprietary, paid licence | Not open. Only relevant if we needed driver-backed HID input on Windows; v1 doesn't. |
| spacedesk, SuperDisplay | Proprietary | Nothing reusable, by definition. |

**Publishing bottom line:** if the product is "Apollo/Sunshine + Moonlight fork," the product is GPL-3.0, full stop — fine for a free open-source release, which is the stated goal ("a FREE version"). If we ever wanted a permissive (MIT) product, the only surveyed path is the UScreen architecture rebuilt for Windows (own simple protocol + VDD for the display + own Android client), keeping Sunshine/Moonlight out of the codebase entirely.

---

## 7. Recommendation

### Shortest realistic path to a working Windows → Android demo (USB)

**Reuse, don't build.** In order:

1. **Host: install Apollo** (github.com/ClassicOldSong/Apollo). It brings Sunshine's capture/encode/input *and* SudoVDA, which creates a virtual display at the tablet's native resolution when the stream starts. Fallback if Apollo's slower maintenance bites: upstream **Sunshine + VDD** (install VDD, pre-create a monitor at the tablet's native resolution, point Sunshine at that display) — more manual, but upstream Sunshine is the most actively maintained piece in this whole survey.
2. **Tablet: install Artemis** (Apollo's client) or stock **Moonlight Android**. Set the stream resolution to the tablet's native resolution. Basic touch already works in these clients (touch → absolute pointer on the host, via Sunshine's SendInput/synthetic-pointer code).
3. **USB link: turn on USB tethering** on the tablet and connect Moonlight to the PC's address on the tether subnet (remove the USB default route on the PC if it hijacks your internet). This is the known-working 2026 recipe. If tethering is a problem on a given tablet, use **gnirehtet** (Apache-2.0) for reverse tethering over ADB instead.
4. **Expected result:** a real extended Windows desktop on the tablet, over the cable, hardware-encoded, with basic touch — with **zero lines of new code**. Everything after this is polish.

**What we'd glue/write for a v1 we'd call "ours" (Windows):**
- A small launcher script/app that: detects the tablet over ADB, starts tethering-or-gnirehtet, reads the tablet's native resolution, makes sure the virtual display matches, starts Apollo/Sunshine, and opens the client. (Prior art exists: 2026 community scripts do most of this with AutoHotkey + gnirehtet.)
- Optionally, the ADB-UDP-bridge trick from the existing Moonlight fork, if we want to drop the tethering toggle. That's the only real engineering item on the Windows list, and it's optional for a demo.

**What must be written from scratch (Windows): nothing, for a demo.** A *productised* Windows version with our own name on it = fork Apollo/Sunshine + fork Artemis/Moonlight (GPL-3.0), rebrand, and write the launcher above. No new driver, no new protocol, no new decoder.

### Linux path

**Don't build this. Start from UScreen.**
1. Install **UScreen** (MIT) on the Linux host and its APK on the tablet, enable USB debugging, plug in. That *is* the v1 Linux spec — EVDI extended display, ADB USB transport, hardware encode/decode, touch (and pen, which we deferred, already done). Verified upstream on KDE Plasma/Wayland (Bazzite/Fedora/Arch); treat GNOME/X11 input mapping as "test it" per UScreen's own FAQ.
2. If we want it under our project's umbrella: **fork UScreen** (MIT-clean; keep its LGPL libevdi piece as-is) rather than reimplementing. Contributions/fixes go back upstream where possible — it's a one-maintainer project, so a fork should stay close to upstream.
3. Only if UScreen doesn't fit (e.g. a desktop it doesn't handle): fall back to **EVDI (or a GNOME/KDE/wlroots virtual output) + Sunshine's Linux capture/encode + Moonlight Android over USB tethering** — the Linux mirror of the Windows recipe, with uinput for touch (Sunshine already does this). More glue, no new components.

### The one strategic choice to make before writing code

There are two architectures on the table, and they don't mix cheaply:

- **A. Assemble the GPL stack** (Apollo/Sunshine + Moonlight/Artemis on Windows; UScreen or Sunshine+Moonlight on Linux). Fastest to a demo by far — days, not months. Cost: the Windows half is GPL-3.0 if published, and USB on the Moonlight protocol will always be a workaround (tethering/gnirehtet/bridge) because the protocol is UDP-over-IP.
- **B. Build the UScreen pattern for Windows** (VDD for the display + a small custom TCP-over-ADB protocol + a small custom Android client with MediaCodec + SendInput/synthetic touch on the host). Real work — a host service, a protocol, and an Android app — but it's the only design where USB is native rather than bolted on, the only permissive-licence path, and most of it has a working MIT reference implementation (UScreen) to copy the shape from, plus scrcpy (Apache-2.0) as the reference for ADB transport.

**Recommendation:** do **A now** to have a working Windows demo and a working Linux install (UScreen) this week, and learn what actually annoys us in daily use. Decide on **B** only after that, with real usage data — B is a project, A is a setup task. That matches the v1 rule: fastest and easiest first, personal use first.

---

## Sources (checked Dec 23, 2026)

- Virtual-Display-Driver — https://github.com/VirtualDrivers/Virtual-Display-Driver
- Microsoft Indirect Display Driver Sample — https://github.com/microsoft/Windows-driver-samples/tree/master/video/IndirectDisplay
- SudoVDA — https://github.com/SudoMaker/SudoVDA
- RustDeskIddDriver — https://github.com/rustdesk-org/RustDeskIddDriver
- EVDI — https://github.com/DisplayLink/evdi
- VKMS (kernel docs) — https://docs.kernel.org/gpu/vkms.html
- Sunshine — https://github.com/SunshineStream/Sunshine · docs — https://docs.lizardbyte.dev
- Apollo — https://github.com/ClassicOldSong/Apollo · Artemis — https://github.com/ClassicOldSong/moonlight-android
- Moonlight — https://github.com/moonlight-stream/moonlight-android · https://github.com/moonlight-stream/moonlight-common-c
- UScreen — https://github.com/majmichu1/UScreen · https://majmichu1.github.io/UScreen/
- scrcpy — https://github.com/Genymobile/scrcpy · gnirehtet — https://github.com/Genymobile/gnirehtet
- Weylus — https://github.com/H-M-H/Weylus
- Deskreen — https://github.com/pavlobu/deskreen
- RustDesk — https://github.com/rustdesk/rustdesk
- spacedesk licence terms — https://www.spacedesk.net (proprietary; no source)
