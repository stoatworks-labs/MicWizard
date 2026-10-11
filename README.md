# MicWizard

> [!IMPORTANT]
> **MicWizard has moved into [RFutils](https://github.com/stoatworks-labs/RFutils).** Everything
> MicWizard does — discovering Shure, Sennheiser and AES67/Dante receivers, audio, battery and RF
> metering, the headphone cue (output choice, Solo/Mix, USB-input cue for analogue receivers),
> Dante routing through Companion, and Collect diagnostics — is RFutils' **Monitor** tab, beside
> WWB/WSM file conversion and frequency coordination. New features and fixes land there. This
> repository and its releases stay up, but are no longer developed.
>
> - **Get RFutils:** [stoatworks-labs.com/software/rfutils](https://stoatworks-labs.com/software/rfutils/)
>   · [GitHub](https://github.com/stoatworks-labs/RFutils)
>   · [Releases](https://github.com/stoatworks-labs/RFutils/releases)
> - **Moving across:** RFutils runs in your browser — open it as `http://localhost:8420` on the same
>   machine. Your `companion-routes.json` moves from `~/Library/Application Support/MicWizard/` to
>   `~/.rfutils/`, and RFutils' Monitor tab offers to import it; USB-input mappings need setting
>   once more. Details: [Coming from MicWizard](https://github.com/stoatworks-labs/RFutils#micwizard--monitor).
> - The output picker, Solo/Mix, USB-input cue, Collect diagnostics and the config import arrive
>   with the first RFutils release after v0.4.6. As with MicWizard, none of the monitoring has
>   yet been run against real receivers.
>
> The rest of this page describes MicWizard as last released (v0.2.3).

[![ci](https://github.com/stoatworks-labs/MicWizard/actions/workflows/ci.yml/badge.svg)](https://github.com/stoatworks-labs/MicWizard/actions/workflows/ci.yml)

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. Protocol adapters are built against a mix of publicly documented specs
> and best-effort reverse engineering - each adapter's module doc comment says which,
> and none of it has been validated against real hardware yet. See
> [Protocol status](#protocol-status) before relying on this for a live show.

An Electron app that discovers Shure and Sennheiser wireless mic receivers on the
local network, monitors their audio levels (via AES67) and battery/RF status, and
lets you cue any channel to your own headphones or a Bluetooth speaker - including
analog-only receivers patched into a USB interface. Optional Dante route
triggering is also available by pointing it at your own Bitfocus Companion
instance - see below, and note that's a separate feature from local monitoring.

[![Watch it running — 52 seconds](docs/video-thumb.png)](https://www.youtube.com/watch?v=eaK9vPy1WkA)

*A 52-second tour of the real app. Every device in it was discovered over the real
protocols - a fixture serving Shure Command Strings on TCP 2202, and two AES67 senders
announcing over SAP and then sending real L24 RTP - so the discovery, parsing, decoding
and metering are all the app's own. No wireless receiver was involved: see
[Protocol status](#protocol-status).*

![MicWizard showing Shure and Sennheiser receivers, an AES67 console feed, local headphone monitoring, and the Companion routing panel](docs/screenshots/main-view.png)

*Mockup with simulated data - captured from the real running app's own renderer
(not a hand-drawn design), but no real hardware is on this network.*

Same spirit as this author's other radio-mic tools -
[wsm-wwb-bridge](https://github.com/stoatworks-labs/wsm-wwb-bridge) (frequency
coordination file exchange) and [Dante-BabelBox](https://github.com/stoatworks-labs/Dante-BabelBox)
(cross-vendor Dante preamp control) - but for real-time monitoring instead of file
exchange or gain control.

<!-- downloads:start -->

## Download

**[v0.2.3](https://github.com/stoatworks-labs/MicWizard/releases/tag/v0.2.3)** — prebuilt for macOS, Windows and Linux. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel), Apple Silicon, Intel</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`micwizard-0.2.3-universal.dmg`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard-0.2.3-universal.dmg) | 230 MB |
| Apple Silicon · .dmg disk image | [`micwizard-0.2.3-arm64.dmg`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard-0.2.3-arm64.dmg) | 128 MB |
| Intel · .dmg disk image | [`micwizard-0.2.3-x64.dmg`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard-0.2.3-x64.dmg) | 135 MB |
| Universal (Apple Silicon + Intel) · .pkg installer | [`micwizard-0.2.3-macos-universal.pkg`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard-0.2.3-macos-universal.pkg) | 230 MB |
| Apple Silicon · .pkg installer | [`micwizard-0.2.3-macos-arm64.pkg`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard-0.2.3-macos-arm64.pkg) | 128 MB |
| Intel · .pkg installer | [`micwizard-0.2.3-macos-x64.pkg`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard-0.2.3-macos-x64.pkg) | 135 MB |
| Universal (Apple Silicon + Intel) · .zip archive | [`MicWizard-0.2.3-universal-mac.zip`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/MicWizard-0.2.3-universal-mac.zip) | 230 MB |
| Apple Silicon · .zip archive | [`MicWizard-0.2.3-arm64-mac.zip`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/MicWizard-0.2.3-arm64-mac.zip) | 128 MB |
| Intel · .zip archive | [`MicWizard-0.2.3-mac.zip`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/MicWizard-0.2.3-mac.zip) | 135 MB |

</details>

<details>
<summary><b>Windows</b> — x64 & ARM64, x64, ARM64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 & ARM64 · .exe installer | [`micwizard-0.2.3-setup.exe`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard-0.2.3-setup.exe) | 218 MB |
| x64 · .exe installer | [`micwizard-0.2.3-x64-setup.exe`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard-0.2.3-x64-setup.exe) | 113 MB |
| ARM64 · .exe installer | [`micwizard-0.2.3-arm64-setup.exe`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard-0.2.3-arm64-setup.exe) | 106 MB |
| x64 & ARM64 · portable .exe | [`micwizard-0.2.3-portable.exe`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard-0.2.3-portable.exe) | 218 MB |
| x64 · portable .exe | [`micwizard-0.2.3-x64-portable.exe`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard-0.2.3-x64-portable.exe) | 112 MB |
| ARM64 · portable .exe | [`micwizard-0.2.3-arm64-portable.exe`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard-0.2.3-arm64-portable.exe) | 106 MB |
| x64 · .zip archive | [`MicWizard-0.2.3-win.zip`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/MicWizard-0.2.3-win.zip) | 154 MB |
| ARM64 · .zip archive | [`MicWizard-0.2.3-arm64-win.zip`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/MicWizard-0.2.3-arm64-win.zip) | 153 MB |

</details>

<details>
<summary><b>Linux</b> — x64, ARM64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .deb package (Debian/Ubuntu) | [`micwizard_0.2.3_amd64.deb`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard_0.2.3_amd64.deb) | 100 MB |
| ARM64 · .deb package (Debian/Ubuntu) | [`micwizard_0.2.3_arm64.deb`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard_0.2.3_arm64.deb) | 96 MB |
| x64 · .rpm package (Fedora/RHEL) | [`micwizard-0.2.3.x86_64.rpm`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard-0.2.3.x86_64.rpm) | 90 MB |
| ARM64 · .rpm package (Fedora/RHEL) | [`micwizard-0.2.3.aarch64.rpm`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard-0.2.3.aarch64.rpm) | 85 MB |
| x64 · AppImage | [`micwizard-0.2.3-x86_64.AppImage`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard-0.2.3-x86_64.AppImage) | 126 MB |
| ARM64 · AppImage | [`micwizard-0.2.3-arm64.AppImage`](https://github.com/stoatworks-labs/MicWizard/releases/download/v0.2.3/micwizard-0.2.3-arm64.AppImage) | 128 MB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/MicWizard/releases](https://github.com/stoatworks-labs/MicWizard/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once — see [Windows SmartScreen & Defender Firewall](#windows-smartscreen--defender-firewall) for the one-time click-through.

<!-- downloads:end -->

## Architecture

```mermaid
flowchart LR
    MDNS["mDNS discovery<br/>Dante/AES67 + Sennheiser SSC"] --> REG["Device registry<br/>(main process)"]
    SHURE["Shure TCP scan<br/>(port 2202)"] --> REG
    SAP["AES67 SAP + RTP<br/>L16/L24 decode, RMS/peak"] --> REG
    REG -- IPC --> UI["Renderer UI<br/>device list + meters"]
    UI --> MON["Local monitor engine<br/>headphone / Bluetooth cue"]
    UI --> COMP["Companion HTTP client<br/>optional Dante route trigger"]
```

## Status: early scaffold, not yet tested against real hardware

What's implemented and structurally complete:

- **Device registry** ([src/main/deviceRegistry.ts](src/main/deviceRegistry.ts)) - merges
  partial info from every discovery source into one device list, pushed to the renderer
  over IPC.
- **Dante/AES67 mDNS discovery** ([src/main/discovery/mdns.ts](src/main/discovery/mdns.ts)) -
  browses `_netaudio-arc._udp` / `_netaudio-chan._udp`, the same service types verified
  against real Dante gear in Dante-BabelBox.
- **AES67 audio monitoring** ([src/main/audio/sap.ts](src/main/audio/sap.ts),
  [src/main/audio/aes67.ts](src/main/audio/aes67.ts)) - listens for SAP stream
  announcements, joins the RTP multicast group, decodes L16/L24 PCM, computes
  per-channel RMS/peak levels.
- **Shure Command Strings adapter** ([src/main/discovery/shure.ts](src/main/discovery/shure.ts)) -
  subnet TCP scan on port 2202, ASCII command protocol, battery/RF/audio metering.
  Built from Shure's publicly documented per-product "Command Strings" PDFs.
- **Sennheiser SSC adapter** ([src/main/discovery/sennheiser.ts](src/main/discovery/sennheiser.ts)) -
  mDNS finds the `_ssc._tcp` service and this opens the real SSC connection
  to it (that wiring was originally missing - mDNS was upserting a bare
  placeholder and nothing ever connected; fixed). The connection itself,
  and the exact metering field paths, are still more speculative than
  Shure's - see the file's doc comment.
- **USB input metering** ([src/renderer/src/audio/usbAudio.ts](src/renderer/src/audio/usbAudio.ts)) -
  Web Audio API capture + level metering, no native audio addon required.
- **Local headphone/speaker monitoring** ([src/renderer/src/audio/monitorEngine.ts](src/renderer/src/audio/monitorEngine.ts)) -
  a headphone icon next to every channel cues that channel's audio to a local
  output device you pick. See [Local monitoring](#local-monitoring-headphone-cue---not-dante-routing)
  below - this is a different feature from the Companion-based Dante routing
  panel, and easy to conflate with it.

What's blocked or not started:

- **Full Dante API integration** - blocked on Audinate's Dante Developer Program
  application (manual approval, NDA, license terms). See
  [src/main/audio/danteApi.ts](src/main/audio/danteApi.ts) for what this unlocks
  over AES67 and why nobody can just fetch the SDK on your behalf.
- Real-hardware validation of the discovery/metering adapters (Shure, Sennheiser,
  AES67 decode - see [Protocol status](#protocol-status)).

## Local monitoring (headphone cue) - not Dante routing

Every channel in the device list has a 🎧 button. This is entirely local and
has nothing to do with the network audio matrix or the Companion feature
below - clicking it plays that channel's audio out of whichever output
device you've picked in the bar above the device list (built-in speakers,
wired headphones, a paired Bluetooth speaker - anything the OS shows as an
audio output).

- **AES67 channels** play directly: the main process already decodes RTP
  into PCM for level metering, and now forwards the raw samples to the
  renderer - but only for channels someone's actually cueing, so idle
  channels don't cost anything extra. Playback is chunk-scheduled
  `AudioBufferSourceNode`s, not an `AudioWorklet` ring buffer, so treat it as
  "good enough to check a mic," not glitch-free broadcast monitoring.
- **Receivers with no network audio at all** (older/cheaper analog-only
  Shure/Sennheiser units) need a one-time mapping: physically patch that
  receiver's output into a channel on a USB audio interface, then click its
  🎧 button once to pick which USB input feeds it. That mapping is
  remembered (`localStorage`, keyed by channel) so you only do it once per
  receiver. As noted in [usbAudio.ts](src/renderer/src/audio/usbAudio.ts):
  Web Audio's `getUserMedia` generally can't isolate one channel out of a
  multichannel interface, so this works best with a dedicated 1-2 channel
  interface per receiver, or an interface whose channel pairs macOS/Windows
  already expose as separate devices.
- By default, cueing a channel is **solo** - starting one stops whatever else
  was playing, like a console's PFL. Flip the toggle in the monitor bar to
  mix multiple channels together instead.

This was validated with a synthetic SAP+RTP sender (no real Dante hardware
on hand) - see the AES67 row in [Protocol status](#protocol-status) below for
exactly what that did and didn't prove.

## Dante routing: this app has none, on purpose - it presses buttons in your Companion instead

This app never creates or changes Dante routes and contains no Dante
control-protocol code whatsoever, not even a stub. It only ever consumes
what's already routed: AES67 streams that exist on the network, or an audio
input device that's already receiving signal (which includes Dante Virtual
Soundcard / Dante Via inputs once you've routed into them yourself in Dante
Controller).

If you want a "press a button in this app and a Dante route happens"
experience, point it at your own [Bitfocus Companion](https://bitfocus.io/companion)
instance instead. Companion already has modules for this
([Dante Controller](https://github.com/bitfocus/companion-module-audinate-dantecontroller),
[Dante Domain Manager](https://github.com/bitfocus/companion-module-audinate-dante-ddm)) -
that's an actively maintained piece of software built for exactly this job,
whereas anything this app shipped itself would be a bespoke, unmaintained
one-off. Real Dante routing control requires either Audinate's licensed API
or an unofficial reverse-engineered client, and Dante itself is patented
technology - that's a call about what to run and trust that belongs in your
own Companion setup, not baked into this app.

How it works: this app is a plain HTTP client against
[Companion's documented remote-control API](https://companion.free/user-guide/v4.1/remote-control/http-remote-control/) -
setting custom variables and `POST`-ing `/api/location/:page/:row/:column/press`,
nothing Dante-specific about either. One button covers *every* route: Companion's
[Dante Controller module](https://github.com/bitfocus/companion-module-audinate-dantecontroller)
has a "Make Crosspoint" action whose four option fields
(`Source Channel Name`, `Source Device Name`, `Destination Channel`,
`Destination Device`) are all declared `useVariables: true` in its own source -
Companion resolves `$(custom:...)` in them at press-time. So instead of one
button per route, this app sets four custom variables then presses one button.

Setup:

1. In Companion, add the Dante Controller connection and configure it for your
   network as normal.
2. Create one button anywhere and add its **Make Crosspoint** action (the
   plain version, not the "drop down menu" variant - that one's fields are
   fixed dropdowns and won't take variables). Set each field to:
   - Source Channel Name: `$(custom:dante_src_channel)`
   - Source Device Name: `$(custom:dante_src_device)`
   - Destination Channel: `$(custom:dante_dst_channel)`
   - Destination Device: `$(custom:dante_dst_device)`
3. Optionally, create a second button with **Clear Crosspoint**, whose two
   fields (Destination Channel, Destination Device) get the same
   `$(custom:dante_dst_channel)` / `$(custom:dante_dst_device)` treatment.
4. Copy [companion-routes.example.json](companion-routes.example.json) to
   `companion-routes.json` in this app's user data folder (macOS:
   `~/Library/Application Support/MicWizard/`). Fill in your
   Companion host/port and the page/row/column of the button(s) from steps
   2-3. `variablePrefix` must match what you used above (`dante` by default -
   change it in both places together if you want something else).
5. The renderer's routing panel becomes a free-form source/destination form -
   type (or pick from what this app has already discovered) a source
   channel+device and a destination channel+device, hit Route. No per-route
   setup, ever, on either side.

Absence of `companion-routes.json` is the default, expected state - the
routing panel just explains this instead of doing anything.

## Running it

```
npm install
npm run dev
```

This starts the Electron app with the discovery/monitoring pipeline running. On
first launch you'll see "No devices found yet" until something on your LAN
responds - AES67 devices need AES67 mode enabled in Dante Controller (it's off by
default), and Shure receivers need to be on the same /24 subnet as your machine
(see the discovery scan's limitation note in `shure.ts`).

### Testing

```
npm test
```

Runs the automated suite (`node`'s built-in test runner, no extra
dependency) - 51 tests covering the pure logic that's actually testable
without real hardware: level/dB math, SDP parsing, RTP payload decode
(including L24 sign extension and short-frame handling), the Shure
Command Strings buffer framer and message parser, and Companion config
validation. One test (`test/integration.aes67-pipeline.test.mts`) is a
real end-to-end check over loopback UDP multicast rather than a mock -
it hand-crafts a SAP announcement and RTP packets the same way a real
Dante sender would and checks the decoded sample amplitude against a
known input. `npm run typecheck`, `npm run build`, and `npm test` all
run on every push via [ci.yml](.github/workflows/ci.yml).

## Documentation

| Doc | Contents |
|---|---|
| [docs/USER-GUIDE.md](docs/USER-GUIDE.md) | Finding receivers, local monitoring vs Companion routing, troubleshooting |
| [docs/API.md](docs/API.md) | Shure Command Strings, Sennheiser SSC, the AES67 path, the Companion routes config, IPC |
| [docs/DEVELOPING.md](docs/DEVELOPING.md) | Build and tests, the provenance rule, and the design boundaries to keep |
| [docs/data-captures.md](docs/data-captures.md) | What packet capture would help, and how to take one |

## Protocol status

| Vendor / transport | Discovery | Metering | Confidence |
|---|---|---|---|
| Dante/AES67 (any vendor) | mDNS, verified in Dante-BabelBox | AES67 RTP multicast, SAP-announced | Discovery verified against real Dante gear; SAP parsing + RTP/L16 decode + level math verified end-to-end against a synthetic sender (hand-crafted SAP announcement and RTP packets, checked the decoded sample amplitude matched exactly). Still not tested against a real Dante/AES67 hardware sender - synthetic traffic can't catch every real-world quirk (L24, odd frame sizes, jitter, real SDP variations) |
| Shure (ULX-D/QLX-D/Axient Digital) | TCP subnet scan, port 2202 | Command Strings protocol (Shure-published PDFs) | Protocol is documented; **not tested against real receivers** |
| Sennheiser (EW-DX/Digital 6000/9000) | mDNS `_ssc._tcp` | SSC (JSON over TCP) | Speculative - exact metering paths are best-effort guesses, needs a packet capture against real hardware to correct |
| Full Dante API | - | - | Blocked on Audinate Developer Program approval, see above |

If you have real Shure or Sennheiser hardware, or a Dante network with AES67
enabled: see [docs/data-captures.md](docs/data-captures.md) for exactly what
packet capture would help, and how to take one - it's simpler than it sounds,
no special network gear or bridging required.

## Windows SmartScreen & Defender Firewall

macOS builds are **Developer ID-signed and notarised by Apple** — they open
normally, with no Gatekeeper warning and no quarantine step. The Windows
binaries are **not** code-signed, so Windows still warns you the first time.

- **Windows** — SmartScreen shows *"Windows protected your PC"* →
  **More info** → **Run anyway**.
- **Windows Defender Firewall** — first launch pops *"Allow MicWizard to communicate on
  these networks"*. Tick **Private** (and **Domain** on a managed network) — MicWizard
  needs it to discover Shure and Sennheiser receivers and receive AES67 audio for
  headphone cue. Deny it and the receiver list stays empty and metering never starts.
- **Linux** — no signing gate.

Per-artifact steps, self-signing, checksum verification and the Defender Firewall reset
procedure: **[docs/UNSIGNED.md](docs/UNSIGNED.md)**.

## Roadmap / TODO

- [ ] **Validate discovery/metering against real hardware** — Shure and Sennheiser adapters are documented/speculative but untested on real receivers; AES67 decode verified only against a synthetic sender.
- [ ] **Correct the Sennheiser SSC metering paths** — currently best-effort guesses; needs a packet capture against real EW-DX/6000/9000 hardware.
- [ ] **Full Dante API integration** — blocked on Audinate Developer Program approval (NDA/license); unlocks what AES67 can't reach.
- [ ] **Glitch-free monitoring** — move headphone-cue playback from chunk-scheduled buffers to an AudioWorklet ring buffer for broadcast-grade audio.

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->
