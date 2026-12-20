# VW DataPlug DP15 (TX9): reverse-engineering notes

What I have is a VW DataPlug OBD dongle made by Texa. Model DP15, marked TX9, part number
5GV.051.629.E, FCC ID T8RDP15, certified 2017. Its companion app is discontinued, so I
worked the protocol out of the app APKs instead. Two firmware generations exist and the
confusion between them cost me a day. Mine advertises over BLE as `DP_2_0_TOVJT011327`,
which is the DP_2_0 generation, and its app is We Connect Go (`de.volkswagen.vwconnect`).
The older app, `com.volkswagen.VWConnect` 1.7, belongs to a V1 generation: an iBeacon-style
"VOLKSWAGEN KEYFOB" firmware on Nordic nRF51 silicon, totally different stack. The
implementable wire spec is [PROTOCOL.md](PROTOCOL.md) with the schema in
[DP20.proto](DP20.proto); this page is the notes.

## How the DP_2_0 plug talks

BLE advertising is discovery only. The advert carries service UUID
`732db477-bfd6-4694-9378-86c246f35def` plus the device name. All data runs over classic
Bluetooth RFCOMM, SPP UUID `00001101-0000-1000-8000-00805F9B34FB`. Pair first, and note
that the pairing PIN doubles as the session key.

The session opens with a TLS-PSK handshake and there is no login message afterwards. The
identity string is `"PA"`, live-verified; an unknown identity gets TLS alert 115. The key is
the PIN or a stored token. On the test plug the negotiated suite came back ECDHE-PSK,
reported as `0xC037`, so a client offering only plain PSK suites may fail to negotiate.
Messages are bare protobuf, one per TLS record, no length prefix. DP_2_1 dongles prefix
every message with a length instead. A client that assumes the wrong one connects fine and
then reads zero values, which is the exact symptom we saw with a DP_2_1-oriented build.

Wire format: `TDongleReq` and `TDongleRsp` envelopes, transaction id in field 255, payload
in a oneof over fields 1..26 (50 for errors). Transactions time out after 10 s. Element
values inside data objects come as int, bool, float or string.

## Getting more than the stock handful

We Connect Go subscribes to four objects (EngineSpeed, VehicleSpeed, CoolantTemperature,
Dashboardindicators) and polls six more. The dongle database holds 44 dynamic objects, each
with several elements. Levers in order of effort: subscribe to the whole catalog;
enumerate what the connected car supports (fields 11 and 24); send raw UDS or
KWP2000 frames through the PDU bridge (field 18, max five 8-byte requests per transaction,
read-only services only); and ReadMemory (field 25) to read the dongle's own memory, which
the stock app's JNI layer writes straight to a file.

## Firmware

V1: found. `fw_new.hex` sits in the old app's assets; decoded to a Cortex-M image and
disassembled, 4,258 lines. The V1 hardware is Nordic S110. The SDK zip carries the
softdevice and bootloader plus a DFU manifest.

DP_2_0: no plaintext image anywhere, including all three APKs. What ships instead is a
per-release update blob, `assets/mappingtable/app/<date>_SOP-Model_V<N>_Release/configuration_update_blob.dat`
plus a `.sig`. V28 is 21,926 bytes, V36 is 75,595. Both read encrypted (entropy around 7.92 bits/byte) and signature-wrapped. The container is now mapped (577-byte records; the app streams them verbatim and the dongle decrypts and signature-verifies them), and the key hunt came up empty app-side, so the key lives dongle-side. Decrypting those blobs, or dumping
memory off a live plug, are the two open routes to the dongle's own database.

## Hardware

The housing is off in the photos under [photos/](photos/), taken 2021-12-25. The FCC
exhibit PDFs I pulled turned out to be HTML shells, so the marks below come off the
board itself.

One green PCB with no shielded radio module and no Nordic part in sight. The DP_2_0
radio sits on the main board, so the two generations differ in the whole board, not in
a radio swap alone.

Component side, marks as read:

- Main QFP, `52102A / 124U7321A`, small dotted-e logo. Matches no catalog I checked.
  Assume it is the main MCU or SoC.
- QFN beside it, `F415066 / A5008V0 / TWV7432`, round logo. Unmatched. Likely memory
  or companion logic.
- Two silver crystal cans, marks worn off.
- ST-logo power package in a D2PAK-style body, marks worn.
- Two-terminal part `LF020 / 60`, a fuse or protector.
- Octagonal shielded can, no marks.
- White SMD part with a blue logo, `310221 / 702`.

A ring of bare gold pads around the board edge looks like factory test and programming
points. Two rows of heavy solder joints along the long edges are the OBD connector
side.

### Identified parts, 2026-12-20

Cross-checking the marks above against the chip markings themselves and the public
teardown of the same FCC filing (T8RDP15):

- The QFN read as `F415066 / A5008V0 / TWV7432` is an **ST STM32F415OG** in a WLCSP90
  package; the marking reads `F415OG6 / A5008VQ / TWV7432` (the letter O read as a 0).
  168 MHz Cortex-M4 with hardware AES/SHA, 1 MB flash at `0x08000000`, 192+4 KB SRAM
  at `0x20000000`, 64 KB CCM RAM at `0x10000000`, ST factory bootloader ROM at
  `0x1FFF0000`. This is the main MCU, not the "memory or companion" first guessed.
- The octagonal shielded can is the radio: **Cypress/Infineon CYW20713**, dual-mode
  BR/EDR + BLE SoC, marked `CYW20713 / A1KUBG`, feeding the `310221` ceramic antenna.
- The 64-pin QFP `52102A / 424U7321A` beside the power inductor and the OBD pins is
  **not** the main MCU: with no crystal next to it it acts as the power and
  automotive-bus interface (SBC). An earlier reading took the last marking digit as
  1; the board reads 4.

![DP15 board, component side](photos/board-03.jpg)
![DP15 board next to the housing](photos/box-01.jpg)

## Open items

Blob decryption. `CommParam` semantics. Subscribe `Timeout` semantics. DP_2_1 prefix width.
Suite-ID confirmation. Live `pdu` and `params` probes on my own car.

## Where things live

This repo keeps notes and photos only; the detailed specs, wire schemas, reference
client and bulky artifacts stay out of it. Everything above is observation from my own
plug, my own APK pulls and the public FCC filing; interface facts are published for
interoperability in the usual reverse-engineering sense (EFF coders' rights FAQ, EU
Directive 2009/24 Art. 5(3)/6), with no proprietary binaries, code or schema
redistributed.
