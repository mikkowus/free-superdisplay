# free-superdisplay

A free, open-source alternative to SuperDisplay: turn an Android tablet into a **true second monitor** — an extended desktop at the tablet's own native resolution, over a USB cable, with touch sent back to the computer.

No subscription, no account, no cloud. Your screen never leaves the cable.

## What it is (and isn't)

SuperDisplay already does this well, but it's a paid, closed product. Everything needed to do the same job already exists as open source — it just isn't assembled in one place. This project is that assembly: pick the right existing pieces, pin known-good versions, write down the setup so a non-expert can follow it, and (later) write the small launcher that makes it feel like one product.

It is **not** a from-scratch streaming stack. If a component already exists and works, this project uses it.

## V1 spec

| | |
|---|---|
| Hosts | Windows **and** Linux |
| Client | Android tablet (Android 8.1+ for the Linux path) |
| Transport | **USB only** (quality and latency path). Wi-Fi is a later phase |
| Display | Real extended desktop at the tablet's **native resolution** — 1:1 pixels, no scaling |
| Input | **Basic touch** back to the host (tap where you touch, drag windows). Pen pressure is deferred to v2 |
| Audience | Personal use first. Fastest and easiest path wins; publishing polish and driver-signing concerns are explicitly out of scope for v1 |

Test tablets, in priority order: **Galaxy Tab S10 FE** (2304×1440), **Galaxy Z Fold 6** open (2160×1856), **onn 8.1"** (1524×1000).

## How v1 works — Option A: assemble the stack

We evaluated two architectures (see the survey in `docs/`). **Option A — assemble existing open-source pieces — was chosen on Dec 23, 2026.** Option B (building a USB-native host + protocol + Android client, following UScreen's design, on Windows) is deferred until Option A has been used for real and its annoyances are known from experience, not guessed.

### Windows

| Job | Component | License | Notes |
|---|---|---|---|
| Host: capture, encode, input | **Apollo** (Sunshine fork) | GPL-3.0 | Brings the virtual display with it (SudoVDA), created per-stream and sized to the tablet |
| Virtual display | **SudoVDA** (bundled in Apollo) | MIT / CC0 | On-demand virtual monitor at the client's native resolution |
| Tablet client | **Artemis** (Moonlight fork) | GPL-3.0 | Apollo's paired client; virtual-display controls from the tablet side |
| USB link | **USB tethering** (built into Android) | — | Moonlight's protocol is UDP-over-IP; tethering makes the cable a network link. One known gotcha (tether hijacking the PC's internet route) is covered in the setup guide |
| USB link, plan B | **gnirehtet** | Apache-2.0 | Reverse tethering over ADB, by the scrcpy authors, if tethering is a problem |

**Fallback if Apollo misbehaves:** upstream **Sunshine** (GPL-3.0, actively maintained) for the host + **Virtual-Display-Driver** (MIT, signed, IddCx) for a hand-configured virtual monitor + stock **Moonlight** (GPL-3.0) or Artemis on the tablet. More manual, but every piece is current.

### Linux

Nothing to assemble — **UScreen** (MIT; bundles LGPL-2.1-or-later libevdi) already *is* this product for Linux: EVDI virtual display at the tablet's native resolution, ADB-over-USB transport (no tethering at all), hardware encode/decode, touch *and* S Pen pressure/tilt back via uinput, ~15–22 ms measured latency. On Linux this project installs/forks UScreen rather than reinventing it.

### Licensing shape

The Windows stack is **GPL-3.0** end to end (Apollo/Sunshine + Artemis/Moonlight), which is fine for a free open-source release. The drivers it rides on are permissive (MIT/CC0). The Linux path stays permissive (MIT + LGPL library). A future Option B would be the permissive-everywhere path; that's one of its attractions, and one reason it's deferred rather than discarded.

## Status

**Setup phase** (Dec 23, 2026).

- ✅ Open-source survey done — every component checked against its actual repo (see `docs/open-source-survey.md`)
- ✅ Architecture decided: Option A
- ✅ Setup guide written with download versions/links verified Dec 23, 2026 (see `docs/setup-guide.md`)
- ⬜ First hands-on install: Windows + Galaxy Tab S10 FE
- ⬜ Linux install with UScreen
- ⬜ Fold 6 and onn 8.1" tests
- ⬜ Small launcher to glue the Windows steps together (detect tablet → set up link → match resolution → start host/client)

## Docs

- [Setup guide](docs/setup-guide.md) — step-by-step install for Windows (Apollo + Artemis + USB tethering, plus the Sunshine + VDD fallback) and Linux (UScreen), with troubleshooting
- [Open-source survey](docs/open-source-survey.md) — the full component-by-component research behind the architecture choice, including licenses and the Option A vs Option B trade-off

## Later phases (not v1)

- **Pixel 10 as the host:** stream a desktop *from* a Pixel 10 *to* the onn / Galaxy tablets — the phone becomes the computer and the tablet is just the bigger screen with touch. The hope is that it reuses this project's Android client side; it's scoped after v1 works.
- Wi-Fi transport as an option where the cable isn't practical.
- Pen pressure on Windows (it already works on the Linux/UScreen path).
- Option B: a USB-native Windows implementation, if living with Option A shows it's worth building.

## Credits

This project stands on: [Apollo](https://github.com/ClassicOldSong/Apollo) · [Artemis](https://github.com/ClassicOldSong/moonlight-android) · [Sunshine](https://github.com/SunshineStream/Sunshine) · [Moonlight](https://github.com/moonlight-stream/moonlight-android) · [Virtual-Display-Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver) · [UScreen](https://github.com/majmichu1/UScreen) · [gnirehtet](https://github.com/Genymobile/gnirehtet)
