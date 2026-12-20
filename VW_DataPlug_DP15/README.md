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

Photos under [photos/](photos/), housing removed. The FCC exhibits for T8RDP15
contain no readable board images, so the markings below come off the board.

One green PCB. The radio is a bare chip with a ceramic antenna. No shielded radio
module, no Nordic part.

Markings as read from the photos (board-01, board-02, board-03, box-01 to box-03):

| Part | Marking | Identification |
|---|---|---|
| Large QFP, left of center | `52102A`, Elmos logo | Elmos IC. Marking matches Elmos E521.02, a 5 V DC/DC buck converter. Not the main MCU. |
| Small leadless IC, center | `F4150G6` | ST STM32F415OG, WLCSP90. Main MCU. |
| Small leadless IC, board corner | `CYW20713` | Cypress/Infineon CYW20713, Bluetooth 4.0 + EDR single-chip transceiver and baseband processor. |
| D2PAK-style power package | ST logo, marking illegible | not identified |
| Two-terminal part | `E020` / `.60`, bracket-style logo | not identified |
| Octagonal metal can | none | not identified |
| White ceramic part, board corner | `310221` / `702`, blue logo | chip-antenna position, beside the CYW20713 |
| Two silver rectangular cans | illegible | crystal cans; one beside the STM32, one near the CYW20713 |

![DP15 board, component side](photos/board-03.jpg)
![DP15 board next to the housing](photos/box-01.jpg)

Notes:

- STM32F415OG (ST product page): Cortex-M4+FPU at 168 MHz; hardware AES 128/192/256,
  Triple DES, HASH (MD5, SHA-1), HMAC; RNG. 1 MB flash at `0x08000000`; 128 KB SRAM
  at `0x20000000`, 64 KB CCM at `0x10000000`, 4 KB backup SRAM (ST quotes 192+4 KB
  SRAM total); system bootloader ROM at `0x1FFF0000`; 96-bit unique ID. Sole package:
  WLCSP90, orderable STM32F415OGY6TR. In the die marking, the package letter O prints
  like a zero.
- The CYW20713 is a separate marked chip next to the `310221` part at the board
  corner. The octagonal can is a different, unmarked component. An earlier version of
  this page tied the CYW20713 to the can; that reading was wrong.
- A ring of bare gold pads runs along the board edge. Two rows of heavy solder
  joints along the long edges are the OBD connector side.

## Open items

Blob decryption. `CommParam` semantics. Subscribe `Timeout` semantics. DP_2_1 prefix
width. Suite-ID confirmation. Live `pdu` and `params` probes.

## Where things live

This repo keeps notes and photos only. Detailed specs, wire schemas, reference
client and bulky artifacts stay out of it. Everything above is observation from my
own plug, my own APK pulls and the public FCC filing. Interface facts are published
for interoperability (EFF coders' rights FAQ, EU Directive 2009/24 Art. 5(3)/6),
with no proprietary binaries, code or schema redistributed.
