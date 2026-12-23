# Phone → tablet design: Pixel 10 as the computer, Android tablet as the screen

Design date: **December 23, 2026**. All project/app facts below were checked against repos, Play Store listings, Google/Samsung pages, and Android developer docs on that date. Latency figures marked "typical/reported" are community-typical ranges, not measurements we made.

**The job:** stream a desktop from a Pixel 10 (Android 16, Android Desktop Mode, USB-C DisplayPort alt mode out) to an Android tablet — onn 8.1" (2026), Galaxy Tab S10 FE, or Galaxy Z Fold 6 — where the phone is the computer and the tablet is a bigger touchscreen display. Audience beyond Michael: someone whose only computer is their phone, plus a ~$80 tablet, gets a laptop-size desktop. Free / open-source, **no root on either device** (anything needing more than stock settings is flagged where it appears).

**Headline finding:** this phase is much less "build it" than expected. Android-to-Android scrcpy clients already exist and are actively maintained, and current scrcpy can run a **virtual display with desktop mode on the phone itself** and stream that — no capture dongle, no physical monitor, and real touch injection into the desktop session. The recommended v1 is a fork-and-polish of an existing client, not a new streaming stack.

---

## 1. What the Pixel 10 / Android 16 actually outputs

Verified facts:

- **Hardware:** Pixel 10 USB-C is USB 3.2 with **DisplayPort alt mode** (Google store spec page; Pixel 8+ all have it). Wired video out tops out at **1440p@60** in practice — Google does not enable 4K@60 on Pixels; expect 1920×1080 or 2560×1440 modes depending on the display/build (Plugable's Pixel guide, checked Dec 2026).
- **Desktop Mode is real and shipped:** Android 16's connected-display desktop reached general availability with **Android 16 QPR3 (March 2026 Pixel Drop)** for Pixel 8/9/10. On a supported build you may still need **Developer options → "Desktop experience features"** on (Plugable/frontbuffer guides). When a display connects, the phone prompts: **Desktop** or **Mirror**.
- **Desktop mode behaviour:** a separate desktop session on the external display — taskbar, freeform resizable/snappable windows, its own status bar — while **the phone's own screen stays independent and usable**. Under the hood Android projects a *virtual display* to the external output. Settings live at Settings → Connected devices → External displays (resolution, size, rotation). One external display only. Frame rate capped at 60 Hz. No wireless display mode, and — unlike Samsung DeX — **Pixel Desktop Mode does not offer "use your phone's screen as a trackpad"** (Techlicious review). Phones also get hot in sustained desktop use; newer Pixels' bypass charging at the 80% limit helps (Android Authority).
- **Mirror mode** is the alternative: the phone's main screen, duplicated. Simpler, and it's the only mode the no-privilege software capture path (MediaProjection) can see — see §3.

What DeX does that we'd be replicating (Samsung-only, the Pixel has none of it): DeX is the same idea shipped since 2017 — desktop on an external display over cable or wirelessly (Miracast TVs), **the phone's screen becomes a touchpad** on request, pointer can flow between phone screen and display, and tablets can run DeX on their own screen. Our gap list vs DeX: (a) no built-in phone-as-touchpad on Pixel, (b) no wireless desktop out of the box, (c) desktop mode is younger/rougher. Our design has to supply (a) and (b) itself — and it can, because the tablet *is* the touchpad in our setup.

Tablet-side notes: the Tab S10 FE has **no video out and no DeX** (Samsung's own support page) — irrelevant here, it's the display, not the host. The Fold 6 as a client gives a 2160×1856 canvas; the onn gives 1524×1000 over a USB 2.0 port (matters only for the wired routes, §2/§4).

---

## 2. Route 1 — wired hardware: DP out → capture dongle → tablet

**Chain:** Pixel 10 → USB-C hub with HDMI out (or USB-C→HDMI cable) → HDMI cable → UVC HDMI capture dongle → tablet USB port → UVC viewer app (USB Camera by ShenYao, Noir, nExt Camera, "HDMI In: Capture Card Monitor" — all live Play Store listings, checked Dec 2026).

- **What you see:** exactly what a monitor would show, including the real Desktop Mode session. This is the only route where the desktop session is a genuine physical display.
- **Quality ceiling is the dongle + tablet port, not the phone.** Cheap MS2109 dongles (~$10–15): MJPEG **1080p30** over USB 2.0. MS2130 dongles (~$15–25): 1080p60, but only over a USB 3 port/cable — the **onn is USB 2.0, so on the onn this route is capped at 1080p30 MJPEG no matter what dongle you buy**. Tab S10 FE (USB 3) can use the better dongles. Text will be visibly softer than a native stream; HDCP content (Netflix etc.) is black, as with all capture cards.
- **Latency:** typically ~100–250 ms glass-to-glass on the cheap dongles (capture + MJPEG + app preview). Fine for documents, settings screens, video; poor for fast pointer work — and see touch, next.
- **Touch back: none. Verified by omission and by design** — UVC is a one-way video class; the viewer apps are view-only (the crash-cart guide built on this exact setup states it plainly: "view-only by default… you cannot type into it without extra hardware"). Control has to come from a *separate* channel: a Bluetooth mouse/keyboard paired to the phone, or the tablet doubling as a Bluetooth HID device (§3d). One viewer app ("HDMI In") even advertises exactly that pairing — view over UVC, control over Bluetooth HID — which confirms the pattern.
- **Power:** two hungry ends. Phone side: use a hub with **PD passthrough** (e.g. the Anker 555-class hub the Pixel guides recommend) so the phone charges while outputting; bypass charging then keeps heat/battery wear down. Tablet side: the dongle is powered *by the tablet*; a powered USB-C hub between dongle and tablet (PD in, host mode out) can charge the tablet at the same time — check the specific hub supports charge-while-hosting, not all do.
- **Cost:** ~$15 dongle if you already own a USB-C→HDMI adapter/hub; ~$40–50 all-in if you own nothing.

**Verdict:** works today, zero software to write, but it's a *monitor*, not a touchscreen — and on the onn it's a 1080p30 MJPEG monitor. It's the fallback and the demo, not the product.

---

## 3. Route 2 — software: both devices are Android

Two apps: a **host** on the phone (capture + encode + input injection) and a **client** on the tablet (decode + display + touch capture). Video encode/decode is the easy half — MediaProjection/MediaCodec are standard. **Input injection is the crux**, and capture has one wall that decides the whole architecture. Take them in order.

### 3a. The capture wall: MediaProjection can't see the desktop

- A normal app captures with **MediaProjection**: user consent prompt per session (Android 10+), captures **the main display only**. droidVNC-NG's README states it outright: *"Due to limitations in Android API, secondary displays are not supported."* FLAG_SECURE windows (banking, DRM video) come out black.
- Consequence: a pure-app host can stream **mirror mode** (the phone's main screen, in its phone UI) but **cannot stream the Desktop Mode session**, which lives on a secondary/virtual display. Any design that starts "host app uses MediaProjection" silently gives up the desktop — that's the trap in this phase.
- The escape hatch is running the capture code as the **shell user** (via ADB), which is what scrcpy's server does: it uses SurfaceControl-level capture of **any display by ID**, including external and virtual displays, and scrcpy 5.x can also **create** a virtual display (`--new-display=WxH/dpi`) and, since **scrcpy 5.2 (Dec 22, 2026), put it in desktop mode** (`--vd-desktop-mode`; 5.1 had fixed app launching on such displays). LocalDeX (open source) proves the pattern on-device: it pushes scrcpy-server, has it create a virtual display, and a full desktop environment (DeX, on Samsung) launches on it. On the Pixel the same trick should give us an **Android Desktop Mode session on a virtual display sized exactly to the tablet** — no cable, no dongle, no physical monitor. This is the single most important fact in this document. (Caveat: scrcpy issue #6143 shows desktop-mode-on-virtual-display had bugs in the Android 16 QPR1 beta era, with ADB-settings workarounds — `force_desktop_mode_on_external_displays`, `overlay_display_devices`. On current builds this needs an on-device test on Michael's Pixel 10 before we promise it.)

### 3b. Input injection, method by method (the crux)

| Method | What it can inject | What it cannot / limits | Setup cost |
|---|---|---|---|
| **scrcpy server (shell UID via ADB)** | Real `MotionEvent`/`KeyEvent` injection **into a chosen display ID** — absolute multi-touch, drags, scroll, full keyboard — into the desktop session itself, system UI on that display included. This is how every scrcpy client controls a phone, at 60 fps, with years of polish. | Can't bypass the lock screen/PIN (nothing can, legitimately). Needs USB debugging or Wireless debugging **enabled and authorised** on the phone. | Developer options on; one pairing (QR/6-digit code for wireless debugging, or an "allow USB debugging" tap for USB). No root, nothing installed on the phone — the server is pushed to /data/local/tmp and runs as shell. |
| **Shizuku on the phone** | Same prize through a different door: a Shizuku UserService runs as shell UID 2000, holds `INJECT_EVENTS`, and can call `InputManager.injectInputEvent()` — real key/motion events, multi-pointer, <1 ms (multiple open-source projects do exactly this, e.g. gamepad mappers, MapXr). Can also start the scrcpy-style server. | Same lock-screen limits as shell injection generally. Shizuku must be **restarted after every reboot** (via wireless debugging on-device, no PC needed on Android 11+). | Install Shizuku, start it via wireless debugging pairing, grant our host app permission. Flag: **optional power-user path**, not the default — more moving parts than scrcpy's push model for the same capability. |
| **AccessibilityService `dispatchGesture`** | Taps, long-presses, swipes, and (API 26+) multi-stroke gestures — on the **main display**. Global actions: Back/Home/Recents/notifications. Typing works via accessibility actions — any widget on Android 14+, text fields only on older versions. This is droidVNC-NG's input path, and it genuinely works for remote control of the phone UI. | **Main display only — it cannot target the desktop-mode display at all.** Gestures are pre-planned fire-and-forget strokes, not a continuous pointer stream: no hover, clunky drags, no smooth mouse-like movement. Blocked on the lock screen/keyguard and FLAG_SECURE windows; Android 16 additionally blocks gestures aimed at sensitive views. Google Play policy restricts AccessibilityService use — distribution would be sideload/F-Droid, not a normal Play listing. | User enables the service in Settings → Accessibility. No developer options, no pairing — the gentlest setup of any method here. |
| **Bluetooth HID device (tablet → phone)** | The tablet registers as a standard BT keyboard + mouse via the public **`BluetoothHidDevice` API (API 28+)**, no root, no companion app on the phone, nothing to enable on the phone beyond pairing. The phone treats it as real hardware: the cursor works **on the desktop display** (it's a real mouse), keyboard is excellent (physical keycodes). Working open-source proofs: AirDeck, GhostHID, Q25 HID Bridge (all GitHub, current). | Standard mouse reports are **relative** — the tablet becomes a *touchpad*, not a touchscreen: no tap-where-you-touch, no direct manipulation, no multi-touch gestures onto the desktop. A custom HID *digitizer* descriptor with absolute coordinates is theoretically possible (the API even has a `SUBCLASS2_DIGITIZER_TABLET` constant) but host-side support on Android is **unproven — treat as an experiment, do not design on it**. API quirk: the HID app registration is dropped when the app leaves the foreground, so the tablet app must stay foreground (fine — it *is* the display app) — and only one HID app can be registered at a time. Some budget ROMs disable the HID Device profile entirely. | Pair the two devices once in Bluetooth settings. That's it — the friendliest setup of all, and it works with *every* video route, including the capture dongle. |
| **Phone's own screen / a cheap BT mouse** | Full, real input, obviously. | Pixel Desktop Mode has **no phone-as-touchpad mode** (unlike DeX), so the phone screen only drives the phone UI, not the desktop cursor. A $10 Bluetooth mouse paired to the phone is the zero-code fallback for the hardware route. | None / pair a mouse. |

**Input verdict:** only the shell-level methods (scrcpy server, or Shizuku) deliver true touchscreen control *of the desktop session*. Accessibility can't even address that display. Bluetooth HID delivers a good *touchpad + keyboard* everywhere, including over the dumb hardware route. These two facts pick the architecture in §5.

### 3c. Existing software that already does pieces of this (verified, Dec 23, 2026)

| Project | What it is | Status | Use to us |
|---|---|---|---|
| **scrcpy** (Genymobile) | The server + protocol everything below builds on. Apache-2.0. | **v5.2 released Dec 22, 2026** — adds `--vd-desktop-mode`; `--new-display`, `--display-id`, `--list-displays` all current. Very active. | The engine. Server is pushed by the client; nothing installed on the phone. |
| **Scrcpy Android client** (dhun2666/scrcpy-client-for-android) | Full scrcpy 5.1 client **running on Android**: tablet mirrors/controls the phone over Wi-Fi (wireless-debugging pairing by QR/6-digit code, mDNS rediscovery) or via a PC-relayed USB target. MediaCodec decode, touch + "Precision Pad" + live keyboard, presets to 2560px/60fps, `displayId` and virtual-display support, "Adaptive Desktop". Apache-2.0. | v3.6.5, created Nov 2026, small (one dev, ~20 stars) but current and Android-16-targeted. | Closest thing to our client that exists. Fork candidate #1 — newest server version, desktop-aware. Risk: young, single maintainer. |
| **AScrcpy** (Ernest-su/ascrcpy) | Android-to-Android scrcpy client, Compose UI, bundles unmodified scrcpy 4.0 server, own ADB host implementation. Connections: TCP ADB, Android 11+ wireless debugging pairing, **USB Host** (tablet as USB host over a C-to-C cable). Touch/key → scrcpy control messages. Apache-2.0. | Current (crawled Dec 2026). | Fork candidate #2 — the **USB Host mode** is the wired-transport proof. Older server (4.0) predates `--vd-desktop-mode`, so desktop-on-virtual-display needs a server bump. |
| **ReviveLink** (bayazidzaman) | Android-to-Android scrcpy 4.1 client aimed at broken-screen phones: Wi-Fi pairing **and USB-C OTG mode** (in-app ADB host over the cable), 60 fps, multi-touch. | Created Oct 2026, active Dec 2026. (License: check repo before reuse.) | Second proof that ADB-over-a-plain-C-to-C-cable between two Androids works with the tablet as host. |
| **droidVNC-NG** (bk138) | VNC **server** app for Android: MediaProjection capture + AccessibilityService input, no root, any VNC client (incl. Android ones like AVNC) can connect. GPL-2.0. | Actively maintained (last push Dec 9, 2026), on F-Droid and Play. | The **no-developer-options fallback tier**: streams the phone's main screen (mirror mode only — secondary displays unsupported, per its own README), accessibility-grade input, VNC-grade latency/quality. Works today with zero code. |
| **LocalDeX** (ssdarealest) | Runs Samsung DeX on a **virtual display created by scrcpy-server** on the device itself; decodes it fullscreen on-device with touch/stylus translation. FOSS, Kotlin. | Current. | Architecture proof for "desktop session on a scrcpy virtual display" — on Samsung. Our Pixel version swaps DeX for Android Desktop Mode and sends the stream to a *second* device. |
| **MagicDesk** (mekhontsev) | Desktop environment for Android using virtual displays, viewable via scrcpy `--display-id`. | Current (Dec 2026). | Reference for virtual-display desktop UX on Android 15/16. |
| **Sunshine / Moonlight with an Android host** | — | **Does not exist.** Sunshine hosts are Windows/macOS/Linux only; Moonlight on Android is client-only ("phones and tablets act only as clients"). No credible Android-host port found. | Rule it out. The PC phase's stack does not transfer to this phase; scrcpy is the engine here instead. |
| **SuperDisplay / spacedesk with Android host** | — | No Android-host mode exists in either (both are PC-host products). | Ruled out. |
| **SecondScreen** (farmerbb) | Tweaks a phone for external displays: resolution/DPI profiles, backlight off, Chrome desktop mode. Needs **root or ADB-granted permissions**; explicitly "does not provide screen mirroring on its own." | Open source; Play listing last updated Sep 2024 — quiet. | Not a streaming solution. Possibly a handy companion on the *mirror-mode* fallback path. Not a base. |
| **DeskDock** (Florian Draschbacher) | Shares a **PC's** mouse/keyboard *into* an Android device over USB (opposite direction), proprietary, PC server required, accessibility-drawn cursor. | Last updated Dec 2023 — stale. | Prior art only; wrong direction, wrong era. |
| **ScreenStream-type apps** | MediaProjection → MJPEG/HLS to a browser. | Various, mostly adware-adjacent. | View-only, main-display-only, no input. Inferior to droidVNC-NG for the fallback tier. Not used. |

---

## 4. Transport between two Android devices

| Transport | How it works here | Realistic for v1? |
|---|---|---|
| **Home Wi-Fi (both on LAN)** | Wireless debugging (ADB-over-TLS) for scrcpy clients; plain TCP for VNC. Pairing by QR/6-digit code, mDNS rediscovery when the port changes. | **Yes** — the default. Every client above leads with it. |
| **Phone hotspot** | Pixel is the access point, tablet joins it; same as LAN, no router or internet needed. The phone is right there anyway. | **Yes** — the on-the-go default; arguably *the* v1 default, since the target user may not have home Wi-Fi. |
| **USB-C cable, tablet as ADB host** | Tablet runs an ADB *client* in USB host mode, phone is the USB device with USB debugging on; the client pushes scrcpy-server and talks ADB protocol directly over the cable. **Proven** by AScrcpy (USB Host) and ReviveLink (USB-C OTG). No IP layer at all. Bonus: the phone typically draws charge from the tablet over the same cable (slow, but something). Note the phone's single port is now occupied by data — **DP-out and ADB-over-USB are mutually exclusive**; this transport pairs with the virtual-display desktop, not the physical one. | **Yes** — the wired option, and the lowest-latency one. Needs a data-capable C-to-C cable and a one-time "allow USB debugging" authorisation. |
| **USB tethering (IP over USB)** | One Android tethering *to another Android* is not a standard supported configuration — Android's tethering targets PC hosts, and tablets don't generally bring up an RNDIS/NCM host interface for a phone. Nobody in the ecosystem uses it for this; the ADB-host mode above is the USB path that actually exists. | **No** — don't design on it. (Reverse-tethering tools like gnirehtet are PC-centric; not applicable phone↔tablet.) |
| **Wi-Fi Direct** | In principle a routerless IP link, but none of the existing clients speak it directly, and Android's Wi-Fi Direct group APIs are fiddly (group owner negotiation, no stable addressing story). The phone-hotspot path gives the same "no router" result with bog-standard infrastructure mode. | **No for v1** — hotspot covers the use case; revisit only if hotspot proves painful. |
| **Bluetooth** | Far too slow for video. | Only as the **input side-channel** (HID, §3d) alongside the hardware video route. |

---

## 5. Route comparison

| Route | Picture quality | Latency (typical) | Touch back into the desktop | Extra cost | Difficulty |
|---|---|---|---|---|---|
| **R1. Hardware capture** (DP→HDMI→UVC→tablet app) + BT mouse/keyboard | Capped 1080p30 MJPEG on USB-2 tablets (onn); 1080p60 possible on Tab S10 FE with MS2130 dongle. Soft text. | ~100–250 ms | **No** from the tablet screen. Real input only via separate BT peripherals or BT HID app (touchpad-style) | ~$15 dongle (+hub/cable if none owned) | Plug-and-play; fiddly power |
| **R2. scrcpy Android-to-Android, virtual-display desktop** (recommended) | Hardware H.264/H.265 at the tablet's **native resolution** (1524×1000 onn / 2304×1440 Tab / 2160×1856 Fold), 60 fps, crisp text | ~30–70 ms on LAN/hotspot; less over USB-ADB | **Yes — absolute multi-touch + keyboard, injected into the desktop session itself** (shell-level, display-targeted) | $0 | Install two apps, pair once (wireless debugging or USB auth) |
| **R3. scrcpy capturing the physical DP desktop** (phone also plugged into a monitor/hub) | Same codec quality as R2, of the real external session | Same as R2 | Yes, same channel, targeted at the external display ID | Hub/cable | Pointless unless a physical monitor is also attached — R2's virtual display replaces it. Listed for completeness. |
| **R4. droidVNC-NG + VNC client on tablet** | VNC/RFB: JPEG-ish, scaling on, frame rate modest; main phone screen only (**no desktop mode**) | ~150–500 ms typical | Partial: accessibility gestures on the main display; clunky drags; no desktop targeting | $0 | Easiest setup of all (no developer options) — and the weakest result |
| **R5. MediaProjection host app (from scratch)** | Hardware encode of the **main display only** | ~50–100 ms achievable | Only via accessibility (main display) or BT HID (touchpad) | $0 | Real development, and it *still* can't show the desktop. **Rejected** — §3a's wall. |
| **R6. BT HID tablet + phone's own UI** (no video stream at all) | n/a — you're looking at the phone | n/a | Touchpad + keyboard only | $0 | Not this product; it's the input half of R1. |

---

## 6. Recommended v1 design

**R2, built by forking an existing Android scrcpy client.** Specifics:

- **Phone side (the "host"):** *nothing installed.* The tablet app pushes the stock **scrcpy server (5.2)** over ADB and launches it as shell — the standard scrcpy model, unchanged. Server is told to create a **new virtual display at the tablet's native resolution with desktop mode** (`--new-display=<W>x<H>/<dpi> --vd-desktop-mode`), so the Pixel starts a genuine Android Desktop Mode session that exists only on that virtual display. Fallback if desktop-on-virtual-display misbehaves on Michael's build: stream display 0 in mirror mode (still fully controllable), and/or set the ADB global settings from issue #6143 as a documented workaround.
- **Tablet side (the client):** fork of **dhun2666/scrcpy-client-for-android** (Apache-2.0, scrcpy 5.1 server support, `displayId` + virtual-display + "Adaptive Desktop" already in, Android 16 target) — with **AScrcpy** (Apache-2.0) as the reference/second candidate, mainly because its **USB Host transport** is the piece the dhun client lacks. First engineering task is a spike: get the chosen client's server bumped to 5.2 and confirm `--vd-desktop-mode` works from it. If the fork fight gets ugly, ship AScrcpy + a 5.x server bump instead — decide from the spike, not from taste.
- **Transport v1:** **both** of the proven ones, in this order of polish: (1) **Wi-Fi via the Pixel's own hotspot** (or home Wi-Fi) with wireless-debugging QR pairing — zero cables, works on every tablet including the USB-2 onn; (2) **USB-C cable with the tablet as ADB host** — lowest latency, phone trickle-charges, for desk use. Same protocol either way; the client already abstracts the connection.
- **Touch:** the scrcpy control channel, unmodified. Absolute coordinates mapped 1:1 to the virtual display (it *is* the tablet's resolution, so touches land where they appear), multi-touch, scroll, plus an on-screen keyboard button and Back/Home/Recents controls in the client chrome. This is true touchscreen control of the desktop — the thing neither the capture route nor accessibility can do.
- **What our fork adds (the actual product work):**
  1. A one-tap **"Desktop" session type**: pick tablet → we set resolution/DPI presets per device (onn 1524×1000, Tab S10 FE 2304×1440, Fold 6 2160×1856), pass the desktop-mode flags, remember the pairing.
  2. **Pairing UX for non-technical users**: plain-language walkthrough of the one-time wireless-debugging pairing (the scary-looking step), with the USB-cable pairing as the guided alternative.
  3. Session niceties: keep-awake on both ends, reconnect on port change (mDNS — already in the dhun client), turn the phone's physical screen off during a session (scrcpy supports it) to save battery/heat.
  4. A **degraded fallback built in**: if the user won't enable developer options at all, offer the droidVNC-NG pairing (mirror mode + accessibility input) with honest labelling — or simply document it; decide after v1 works.
- **Explicitly not in v1:** pen pressure (the Tab S10 FE's S Pen is a v2 question, same as the PC phase), audio forwarding (scrcpy does it; leave it on if free, don't chase it), Wi-Fi Direct, USB tethering, Play Store distribution (developer-options requirement + accessibility-free design means sideload/F-Droid/GitHub releases are the channel — which suits this project anyway).

**Why not the others:** R1 stays as the zero-code demo and the no-dev-options escape hatch, but its picture is capped and its screen can't touch anything. R4/R5 hit the secondary-display wall — any amount of polish still can't show a desktop. R2 is the only route with native resolution, low latency, *and* real touch in the desktop session, and most of it already exists under Apache-2.0.

---

## 7. Dumb-but-working demo TODAY

**Demo A — $0, software only (do this first, ~15 minutes):**
1. On the **tablet**, install **AScrcpy** (or the dhun2666 Scrcpy Android client) from its GitHub releases.
2. On the **Pixel 10**: Settings → System → Developer options → turn on **Wireless debugging** → "Pair device with pairing code" (or QR).
3. In the tablet app, pair (code/QR), then connect. You now have the Pixel's screen, full-size on the tablet, **with working touch and keyboard** — over home Wi-Fi or the Pixel's hotspot.
4. Then try the party trick: the client's virtual-display / desktop options (dhun client: virtual display + Adaptive Desktop presets; on desktop scrcpy 5.2 terms that's `--new-display … --vd-desktop-mode`). If the Pixel starts a desktop session on the virtual display, the tablet is now running the full phone-desktop — that's the v1 product in embryo, before we've written a line.
   - Honest caveat: step 4 is the unverified-on-our-hardware step (see the QPR1-beta bug history in §3a). Steps 1–3 (mirror + control) are well-trodden.

**Demo B — ~$15, hardware (the "real monitor" version):**
Pixel → USB-C hub with HDMI out + PD in (or a USB-C→HDMI cable) → HDMI → **MS2109/MS2130 capture dongle** → tablet → **USB Camera** or **Noir** app. Choose **Desktop** at the phone's connect prompt. The tablet shows the true Desktop Mode session. Control it with any Bluetooth mouse/keyboard paired to the phone — or install a Bluetooth HID app (e.g. AirDeck) on the tablet and use the tablet as the phone's touchpad/keyboard. Michael likely already owns the hub/cable half of this; the dongle is the only purchase.

Demo A proves the product; Demo B proves the fallback. Do A first — it's free and it's the actual architecture.

---

## 8. Build vs reuse

**Reuse as-is:**
- scrcpy server 5.2 (Apache-2.0) — capture of any/virtual display, hardware encode, shell-level input injection, audio. *The entire hard half.*
- An existing Android scrcpy client as the fork base (dhun2666's, Apache-2.0; or AScrcpy, Apache-2.0) — ADB host implementation (wireless pairing + USB host), MediaCodec decode, touch translation, session UI.
- Android Desktop Mode itself — Google ships the desktop; we just give it a display.

**Write (our code, in the fork):**
- "Desktop session" presets + first-run pairing walkthrough (the product layer, §6).
- Per-tablet resolution/DPI profiles; session defaults (screen-off phone, keep-awake, reconnect).
- Glue if needed: server-version bump in the client, `--vd-desktop-mode` plumbing if the fork base doesn't expose it yet.
- Later/optional: the BT-HID touchpad mode *inside* our tablet app (for pairing with the R1 hardware route) — the BluetoothHidDevice plumbing is well-trodden (AirDeck/GhostHID are references), a few hundred lines, not v1.

**Write from scratch: nothing in the streaming path.** If we ever outgrow scrcpy (branding, protocol changes), the honest cost is reimplementing an ADB-host client + control protocol — a rewrite, not a component swap. Accept that; scrcpy's licence (Apache-2.0) makes forking safe.

**Licence shape:** the whole v1 can stay **Apache-2.0 / permissive** (scrcpy + either client). Only the optional fallback tier touches GPL (droidVNC-NG is GPL-2.0) — and that stays a *separate app we point to*, not code we combine, so it doesn't infect the fork.

---

## 9. Open questions only Michael can answer

1. **Wired or wireless first?** The evidence says both transports work and the protocol doesn't care. USB-ADB is lower-latency and charges the phone but ties them together with a cable and spends the phone's only port; hotspot Wi-Fi is cable-free but adds radio latency and battery drain on both. Which do we polish first — desk setup (USB) or couch setup (Wi-Fi)?
2. **Primary tablet target?** Tab S10 FE (biggest, USB 3, S Pen later) vs onn (the actual "cheap tablet for someone" story, USB 2, smallest screen) vs Fold 6. The design is identical; the *presets, testing order, and marketing story* aren't.
3. **Is "turn on Developer options + wireless debugging" an acceptable setup step for the wider audience?** It's the gate to everything good in this design (no root, but it *looks* technical and Android nags about it). If the answer is "must work without it," the product degrades to R4 (mirror + accessibility) and the desktop goes away — that's a product decision, not a technical one.
4. **Desktop-on-virtual-display vs mirroring the phone UI** — if the virtual-desktop spike (Demo A step 4) turns out flaky on the Pixel 10's current build, do we ship mirror-mode-with-control first and keep desktop as a flagged experiment, or hold for desktop? (My recommendation if asked: ship mirror first; it's 90% of the usefulness for most people and it's proven.)
5. **Does the phone need to stay usable during a session?** With a virtual display it does (its own screen is free) — but touch input from the tablet goes to the desktop session only. Confirm that's the wanted behaviour vs "tablet takes over the phone entirely."

---

## Sources (checked Dec 23, 2026)

- Google Store, Pixel 10 specs (USB Type-C 3.2) — https://store.google.com/in/product/pixel_10_specs?hl=en-IN
- Plugable KB, Android 16 Desktop Mode with a Pixel (DP alt mode, QPR1 Beta+, 1080p/1440p modes, no 4K60) — https://kb.plugable.com/how-to-use-android-16-desktop-mode-with-a-pixel-phone-and-usb-c-display-or-hub
- Thurrott, Android 16 QPR3 delivers Desktop Mode (GA, March 2026, taskbar/freeform, tablets extend across displays) — https://www.thurrott.com/mobile/android/333445/android-16-qpr3-delivers-long-awaited-desktop-mode
- Techlicious, Pixel Desktop Mode (no wireless mode, no phone-as-trackpad; hub + PD) — https://www.techlicious.com/tip/pixel-desktop-mode/
- Android Authority, Desktop Mode hands-on (virtual display projection, phone screen independent) — https://www.androidauthority.com/try-android-16-desktop-mode-on-pixel-3565393/
- scrcpy releases (5.2, Dec 22 2026: `--vd-desktop-mode`; 5.1: `--list-displays` details, `--vd-name`) — https://github.com/Genymobile/scrcpy/releases
- scrcpy issue #6143 (desktop mode + `--new-display` on Android 16 QPR1 beta; ADB settings workarounds) — https://github.com/Genymobile/scrcpy/issues/6143
- Scrcpy Android client (dhun2666) — https://github.com/dhun2666/scrcpy-client-for-android
- AScrcpy (Ernest-su) — https://github.com/Ernest-su/ascrcpy
- ReviveLink (bayazidzaman) — https://github.com/bayazidzaman/ReviveLink
- droidVNC-NG (bk138) — README: MediaProjection + AccessibilityService, "secondary displays are not supported," no root — https://github.com/bk138/droidVNC-NG
- LocalDeX (ssdarealest) — scrcpy-server virtual display running a desktop environment — https://github.com/ssdarealest/LocalDeX
- Shizuku input injection prior art: MapXr Shizuku spec (UserService as shell UID, `InputManager.injectInputEvent`) — https://github.com/halfmonty/mapxr/blob/HEAD/docs/spec/android-shizuku-spec.md ; GameMapperMind (IInputManager injection paths) — https://github.com/NanoMindExplorer/GameMapperMind
- Accessibility `dispatchGesture` survey (multi-stroke, lock-screen/FLAG_SECURE limits, Android 16 sensitive-view blocking) — https://github.com/shenxyt/iphone-ian/blob/HEAD/research/android-control-survey.md
- BluetoothHidDevice API reference (API 28+, registerApp, subclasses incl. digitizer tablet) — https://developer.android.com/reference/android/bluetooth/BluetoothHidDevice
- BT HID apps: AirDeck — https://github.com/compasify/AirDeck/ ; GhostHID — https://github.com/ShubhamJ010/ghost-hid
- UVC viewer apps: Noir (Play Store; USB2 = MJPEG ≤1080p30, USB3 notes) — https://play.google.com/store/apps/details?id=me.dt2dev.uvcpreview.free ; HDMI In: Capture Card Monitor (MS2109 vs MS2130, BT control feature) — https://indietower.com/apps/android/com.tamtv.hdmimonitor ; Android crash-cart guide (UVC = view-only) — https://www.bigiron.cc/guides/android-phone-as-a-server-crash-cart
- Samsung DeX (phone-as-touchpad, wireless DeX; Tab S10 FE: no HDMI out / no DeX) — https://www.samsung.com/latin_en/support/apps-services/what-is-samsung-dex/
- SecondScreen (farmerbb; needs root/ADB grants, no mirroring of its own) — https://play.google.com/store/apps/details?id=com.farmerbb.secondscreen.free
- DeskDock PRO (PC→Android input sharing, proprietary, Dec 2023) — https://play.google.com/store/apps/details?id=com.floriandraschbacher.deskdock.pro
- Moonlight (Android = client only; Sunshine hosts are PC OSes) — https://play.google.com/store/apps/details?id=com.limelight
