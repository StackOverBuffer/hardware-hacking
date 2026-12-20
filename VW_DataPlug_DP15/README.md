# VW DataPlug DP15 (TX9): reverse-engineering notes

Device: VW DataPlug OBD dongle made by Texa. Model DP15, marked TX9, part number
5GV.051.629.E, FCC ID T8RDP15. The companion app is discontinued. The protocol comes
from the app APKs. Two firmware generations exist:

- DP_2_0, this unit: BLE name `DP_2_0_TOVJT011327`, app We Connect Go
  (`de.volkswagen.vwconnect`).
- V1, older generation: app `com.volkswagen.VWConnect` 1.7, iBeacon-style
  "VOLKSWAGEN KEYFOB" firmware on Nordic nRF51 silicon.

The wire spec is [PROTOCOL.md](PROTOCOL.md), the schema is [DP20.proto](DP20.proto).
This page holds the hardware notes and open items.

## Transport and session (DP_2_0)

- Discovery: BLE adverts carry service UUID `732db477-bfd6-4694-9378-86c246f35def`
  and the device name. Discovery only.
- Data: classic Bluetooth RFCOMM, SPP UUID `00001101-0000-1000-8000-00805F9B34FB`.
  Bond first.
- Security: TLS-PSK handshake. The handshake is the login; no message follows it.
  Identity string `PA` (live-verified). An unknown identity gets TLS alert 115. The
  key is the pairing PIN or a stored token. The test plug negotiated ECDHE-PSK,
  reported as `0xC037`; a client that offers only plain PSK suites can fail to
  negotiate.
- Framing: one bare protobuf message per TLS record, no length prefix. DP_2_1 dongles
  prefix every message with a length. A client that assumes the wrong framing
  connects and then reads zero values.
- Envelopes: `TDongleReq` and `TDongleRsp`. Field 255 carries the transaction id.
  The payload sits in a oneof: request fields 1 through 26, response fields 1
  through 25, plus 50 for errors. Transactions time out after 10 s. Element values
  arrive as int, bool, float or string.

## Data access

We Connect Go subscribes to four objects (EngineSpeed, VehicleSpeed,
CoolantTemperature, Dashboardindicators) and polls six more. The app database holds
44 dynamic objects. Routes, in order of effort:

1. Subscribe to the whole catalog.
2. Enumerate what the connected car supports (envelope fields 11 and 24).
3. Send raw UDS or KWP2000 frames through the PDU bridge (field 18; at most five
   8-byte requests per transaction; read-only services only).
4. ReadMemory (field 25) addresses the dongle's own memory. The stock JNI method
   writes the response to a file and has no production caller. Live behaviour is in
   [PROTOCOL.md](PROTOCOL.md).

## Firmware

V1: firmware found. `fw_new.hex` sits in the old app's assets and decodes to a
Cortex-M image. The V1 hardware runs the Nordic S110 softdevice; the SDK zip carries
softdevice, bootloader and a DFU manifest.

DP_2_0: no plaintext image in any of the three APKs. Each release ships as an update
blob, `assets/mappingtable/app/<date>_SOP-Model_V<N>_Release/configuration_update_blob.dat`,
plus a `.sig`. V28 is 21,926 bytes, V36 is 75,595. Both read encrypted (entropy
around 7.92 bits/byte) and signature-wrapped. The container is mapped: 577-byte
records; the app streams them verbatim and the dongle decrypts and signature-verifies
them. No key material exists in any app version, so the key lives dongle-side.
Decrypting the blobs or dumping memory off a live plug are the two open routes to the
dongle's own database.

## Hardware

Markings read from the board photos under [photos/](photos/). The FCC exhibits for
T8RDP15 contain no readable board images.

| Marking | Identification |
|---|---|
| `F4150G6` | ST STM32F415OG, WLCSP90. Main MCU: 168 MHz Cortex-M4, 1 MB flash, 128 KB SRAM + 64 KB CCM + 4 KB backup SRAM, hardware AES, Triple DES, HASH, HMAC, RNG. |
| `CYW20713` | Cypress/Infineon CYW20713. Bluetooth 4.0 + EDR transceiver and baseband processor. The `310221 / 702` ceramic antenna sits beside it. |
| `52102A` | Elmos. Matches the E521.02, a 5 V DC/DC buck converter. |

![DP15 board, component side](photos/board-03.jpg)
![DP15 board next to the housing](photos/box-01.jpg)

## Open items

Blob decryption. `CommParam` semantics. Subscribe `Timeout` semantics. DP_2_1 prefix
width. Suite-ID confirmation. Live `pdu` and `params` probes.

## Where things live

This repo holds the notes, photos and the detailed wire spec: PROTOCOL.md and
DP20.proto. Everything here is observation from my own plug, my own APK pulls and
the public FCC filing. The repo carries no private data and no files copied as-is
from the vendor's apps or firmware: no binaries, no APK assets, no blobs. Interface
facts are published for interoperability (EFF coders' rights FAQ, EU Directive
2009/24 Art. 5(3)/6).
