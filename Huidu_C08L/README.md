# Huidu C08L LED controller: reverse-engineering notes

The Huidu HD-C08L is a 2-in-1 LED screen control card: a Rockchip PX30 board with an
FPGA panel driver, sold for storefront and office signage and driven by a vendor app
against a cloud service. The stock app works but is a black box, and I wanted my own
control path, so I took the firmware apart and rebuilt the interfaces from the binaries
and live probes. The implementable wire spec is [PROTOCOL.md](PROTOCOL.md); this page is
the notes.

## Hardware

Board silkscreen HD-C08L-V1.0, made at JLCPCB (E350325, JL-1). Rockchip PX30, quad
Cortex-A35 (boot log MIDR 0x410fd042), with Samsung eMCP and Rayson DDR3. An
EG4S20CG324 FPGA, which the kernel exposes as /dev/cyclone4, drives 8 HUB75E panel
outputs (75EX headers). Ethernet PHY Motorcomm YT8512Q, WiFi RTL8189FTV on an SMA
antenna, HK4100F relay on gpio-60, three CTRL input JSTs, SENSOR/GPS/TEMP sensor JSTs, a
DEBUG header and a TEST button. The FPGA variant must match the panel driver IC family
(.70 universal, .71 ICN2065, .73 ICN1063, .79 LS99); a wrong variant kills panel output
while every network service stays up. The RTC backup battery is dead: the clock resets to
2012-02-03 on every boot.

## Software stack

Buildroot 2018.02 rootfs, kernel 4.4.194, glibc 2.26. Four processes do the work:

- BoxPlayer: Qt media player. Owns DRM card0 and repaints in a pageflip loop through
  GBM/EGL, pushing frames to the FPGA over /dev/cyclone4. The content model is Screen,
  Program, Area, Item (text, image, video, clock).
- BoxSDK: all network control, serving 9527 and 10001 on TCP and UDP.
- BoxUpgrade: the 9528 upgrade service plus a USB stick watcher.
- BoxDaemon: supervision on 6666, restarting processes whose heartbeats stop.

Video is GStreamer playbin with file:// URIs only; the rtsp branch returns NULL in this
build, so there is no URL ingest. "Live" content means fast repeated program and file
updates, not a frame stream. I verified a PNG push and display over 9527 on 2026-04-26.

## Control surface

Short version, full byte sequences in [PROTOCOL.md](PROTOCOL.md):

- TCP 9527, the LEDArt app protocol, is the primary path: a 4-step handshake, then XML
  sessions. No method whitelist here.
- TCP 10001, SDK 2.0, is whitelist-gated on production devices: only GetScreenshot2,
  RunCmd, TestAPMode and TestApModeResult pass.
- RunCmd is a remote shell over XML, keyed by the MD5 of the SSH password.
- TCP 9528 handles upgrades; its TCP push path bypasses the USB flow's MD5 and version
  gates.
- TCP 6666 is supervision only.

## Security findings

- SSH passwords derive from the device ID, the algorithm ships in the firmware, and the
  ID itself is printed on a sticker and broadcast over UDP discovery.
- A hardcoded debug password opens SSH when /root/rootDebug exists on the card.
- The upgrade locker super password is derivable from the device ID alone.
- The vendor ships ngrok tunnel plumbing (ngrok1.huidu.cn mapped to local telnet); it is
  inert on this build because nothing listens on port 23.

Details and derivations in [PROTOCOL.md](PROTOCOL.md).

## Running custom code

- No python on the device. Present: bash, perl with Socket, ncat, ffmpeg, gdb, strace,
  GStreamer, xmllint, sqlite3. Cross-compile static aarch64 binaries to dodge the glibc
  2.26 mismatch.
- The rootfs is wiped on firmware upgrade. /root/Box/project lives on its own userdata
  partition and survives; put daemons and scripts there.
- Register a daemon with BoxDaemon (process_info.xml) to get crash restarts.
- BoxPlayer owns DRM. Stop the player and suspend BoxDaemon (killall -1/-3) before
  writing fb0 or DRM directly.
- fb0 pitfalls: seek back to offset 0 for every frame (dd-style writes run past the
  framebuffer and fail with ENOSPC), pixels are BGRA, and direct writes show an R to G
  to B channel rotation to compensate for.
- The WiFi MAC randomizes each boot when /root/Box/data/wifimac.txt is missing, which
  shifts DHCP leases and any ID-based gating.

## Buttons and inputs

- The TEST button is event0 (rk29-keypad), KEY_PROG1 = 148, value 1 on press and 0 on
  release, about 210 ms, verified with evtest. The factory input-event-daemon config
  hooks key names to scripts, which is the natural place to hang a publisher. A second
  evdev reader on event0 is fine.
- The three CTRL inputs are 2-pin JST PH connectors, 2.0 mm pitch. Applying 5 V or 12 V
  to the signal pin (the pin away from the LAN port; the LAN-side pin is GND by
  continuity check) flips the matching gpio_ctrl pin, sysfs 61/62/63 with the 62/63
  labels swapped. It is a logic-level input with the threshold below 5 V, and a short to
  GND does nothing, against the vendor spec's "12V level input" wording.
- The consumer path is unresolved: sysfs GPIO export fails with EBUSY because boot-time
  board code claims the pins before any driver probes, and whether event0 emits
  KEY_WAKEUP (143) on a CTRL flip is pending an evtest check. Routes: a debug/gpio
  watch-loop publisher, or freeing the holder with a kernel change.

## What I built on it

Two daemons in bash and perl, both deployed on my unit:

- button-bridge: publishes button state to MQTT (QoS 0) through an input-event-daemon
  hook or GPIO polling, with BoxDaemon heartbeat integration so supervision keeps it
  alive.
- stream-bridge: MQTT-controlled native/stream display mode switcher; the fb0 sink path
  is verified live, kmssink is selectable in config.

## Open items

- The CTRL input consumer path (event0 vs gpio polling).
- A config.boo program generator for text and image pushes without the vendor app.
- The 0x0011/0x0012 manifest semantics.
- SetSwitchTime as a first live write test.
- Retest the gated 10001 reply shape.

## Scope

Notes only in this repo: no firmware, binaries, captures or credential material
redistributed. Everything above is observation from my own card, cross-checked against
the vendor manual and spec sheet where relevant, with interface facts documented for
interoperability in the usual reverse-engineering sense.