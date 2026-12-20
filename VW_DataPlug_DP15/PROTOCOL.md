# VW DataPlug DP_2_0: protocol spec

Everything needed to connect to the plug and read values out of the car. Sources: live
scans and handshakes on the test DP_2_0 plug (2026-12-17), the stock app We Connect Go
(`de.volkswagen.vwconnect`, versions 1.50.12, 1.69.3 and 2.28.5 read), and the IANA and
RFC registries named inline. Field numbers are the proto2 numbers from the descriptor
embedded in the app; the full schema, all 57 messages, is [DP20.proto](DP20.proto) and
the numbers below are its numbers.

## Discovery

Scan for BLE adverts carrying service UUID `732db477-bfd6-4694-9378-86c246f35def`
(AD type 0x06). The complete local name reads `DP_2_0_<serial>`; the test unit
advertises `DP_2_0_TOVJT011327`. Discovery, and on at least one platform the data
path: the stock Android app tunnels over SPP, while OpenPlug's iOS and macOS
implementation carries the same bare TLS records over the same GATT service through
its characteristics. Treat the GATT characteristics as a possible alternate tunnel;
their names are unverified.

## Transport

Data runs over classic Bluetooth RFCOMM, SPP UUID `00001101-0000-1000-8000-00805F9B34FB`.
Find the channel with an SDP browse (`sdptool browse` on Linux). Bond the dongle
first; the pairing PIN doubles as the session key. Stock app constants: 3 s connect
latch, up to 10 retries, bonded-device lookup by MAC.

## Session security

The socket opens with a TLS-PSK handshake and the handshake is the login; no message
after it logs you in.

- Identity: `PA`, a string. Live-verified 2026-12-17. An unknown or empty identity gets
  TLS alert 115, `unknown_psk_identity` (RFC 4279).
- Key: the PIN string in manual mode, or a stored token in token mode.
- Suites: the test plug negotiated `0xC037` = TLS_ECDHE_PSK_WITH_AES_128_CBC_SHA256
  (IANA TLS cipher suite registry). That is a CBC suite, so a client offering only
  ECDHE-PSK-GCM suites fails to negotiate. Offer 0xC035 through 0xC038 plus the
  0xD001, 0xD002, 0xD003 and 0xD005 family, and plain PSK suites.
- Second session branch: a DP_2_1 unit negotiated TLS 1.2 SRP instead, cipher `0xC01D`
  = TLS_SRP_SHA_WITH_AES_128_CBC_SHA (RFC 5054 group 1536, g=2), no certificates,
  identity `PA` and password the label PIN (OpenPlug, live-verified 2026-11-13).
  OpenPlug also requires encrypt-then-MAC (RFC 7366) and extended-master-secret
  (RFC 7627) to be offered, or records fail. The native `dat::Configuration` holds
  `SRP_PIN`, `SRP_TOKEN`, `PSK_PIN` and `PSK_TOKEN`, so the dongle carries both
  branches; offer PSK and SRP suites together.
- Config in the app stack: client endpoint, stream transport, default preset,
  encrypt-then-MAC. No session resumption.

## Framing

DP_2_0 writes one protobuf envelope per TLS record with no length prefix. DP_2_1
dongles prefix every message with a length instead, a LEB128 varint, and the nested
payload carries a second varint (OpenPlug). Branch on the advert name
(`DP_2_0_` against `DP_2_1_`). A client that assumes the wrong one connects and then
reads zero values. The legacy DTP framing (`[u16 BE payload_len][0x44 0x5E]`, payload
cap 4100) exists in the native code behind a configuration flag that is off in these
builds; do not expect it on the wire.

## Envelope

Messages are `TDongleReq` and `TDongleRsp`. Field 255 carries the transaction id as a
varint and responses echo it. The payload sits in a oneof: request fields 1 through
26, response fields 1 through 25, plus 50 for `TErrorRsp`. Transactions time out
after 10 s.

Worked example, subscribe to VehicleSpeed (object 23) with timeout 1000 on
transaction 1:

```
F8 0F 01 82 01 07 08 00 10 17 18 E8 07
```

Field 255 = 1, then field 16 (`SubscribeObjectReq`) of 7 bytes holding field 1 = 0,
field 2 = 23 and field 3 = 1000.

## Getting values

- Subscribe: field 16, `TSubscribeObjectReq{Reserved=1, UrlCode=2, Timeout=3}`. The
  stock app uses timeout 1000. The dongle pushes subscribed objects unsolicited as
  `TDongleRsp` field 15 (`TGetDataObjectRsp{DataObject=1}`); match on the id sent.
- One-shot read: field 15, `TGetDataObjectReq{UrlCode=1}`, same response shape. While
  the car stands still the stock app also polls objects 4, 7, 8, 20, 1 and 11 with a
  20 s native wait.
- DataObject: `TDataObject{UrlCode=1, DataElement=2 repeated}`; each element is
  `TDataElemenent{code=1, status=2, precision=10, oneof i=3 / b=4 / f=5 / s=6}`.
  Values arrive as int32, bool, float or string. A reader that decodes only the
  float arm misses values.
- Fragmented pushes: `TPDUNotify` (field 19) carries `Fragments=3` as the total count;
  each `TPDU` (field 23) carries `PDUIndex=1`, `CANID=4`, `DataField=5` and
  `FragmentId=6`. Indices are 0-based; dedupe; complete at the total.
- What the car supports: fields 11 and 24,
  `TGetAvailable/SUPPORTEDDiagnosticParametersRsp{UrlCode=1, IsSubscribed=2}`, byte
  blobs of ids.
- Diag status: field 5, `TDiagStatusRsp{DiagnosticStatus=1}`, enum 1..9; 5 means
  configured and connected, the ready state.
- Raw diagnostic frames: field 18, `TPDUReq{Pins=1, Protocol=2, StartingTimeOut=3,
  CommParams=4 repeated {ID=1, Value=2}, TPDURequest=5 repeated {index=1, CP_P2Max=2,
  CP_RepeatReqCountApp=3, ContinueIfFail=4, DataField=5}}`. Pins: 1 no connection
  pins, 2 J1962 6/14. Protocol: 1 ISO UDS on CAN, 2 KWP on CAN, 3 ISO OBD on CAN, 4
  VW 2000 LP on TP2.0, 5 none. At most 5 requests per transaction, each `DataField`
  at most 8 bytes. The ack is field 18 `TPDURsp{Result=1}`; the frames arrive through
  fields 19 and 23. Read-only services only (0x01, 0x19, 0x22, 0x2A). Never send
  0x27, 0x2E, 0x2F, 0x31 or 0x3D to a live car.
- Dongle memory: field 25, `TReadMemoryReq{address=1, size=2}` (uint32) answered by
  `TReadMemoryRsp{Bytes=1}`. The stock client buffers 512 bytes per read (nanopb
  max_size); in live probes the plug returned the requested size (sizes 1 to 513
  tried). The stock Java `readMemoryAsync(address, size, File)` loops
  `lib_readMemoryAsync` in 512-byte address steps and encodes with a varint length
  prefix; it has no production caller in any app version through 2.28.5. Live
  behaviour on the test plug (DP_2_0, 2026-12-20): off-car, every read is refused
  (`TErrorRsp` reason 6, ExecutionFailed); on-car, reads execute and every address
  tried returns zero-filled payloads (0x00000000 through 0x60000000, sizes 1 to
  513). Zero fill at vector-table, bootloader-ROM and live-SRAM addresses rules out
  a raw CPU memory read. Treat field 25 as a factory stub that does not expose plug
  memory; get values from objects.

## Field 25: evidence the zeros are a stub

- `0x60000000` is unmapped on the STM32F415OG. A real dereference would BusFault and
  reset the plug. The plug answers zeros.
- `0x00000000` and `0x08000000` hold the vector tables. `0x1FFF0000` holds the ST
  system bootloader. `0x20000000` holds live SRAM with the running TLS stack. None of
  these can be 512 zero bytes.
- A cipher over real code and pointers produces high-entropy bytes, not the same zeros
  at eight addresses.
- Readout protection blocks external debuggers, not CPU reads.
- Working model: a vehicle-state gate (diagnostic status off-car refuses with reason 6)
  in front of a production zero-fill, or an address allowlist that zeroes everything
  outside one narrow window.

## Object ids (DP_2_0 database v4.2)

| id | name | | id | name |
|---|---|---|---|---|
| 1 | FuelConsumption | | 29 | WarmUpCycles |
| 2 | LPGGasConsumption | | 30 | ThrottlePosition |
| 3 | CNGGasConsumption | | 31 | AcceleratorPedalPosition |
| 4 | Odometer | | 32 | FuelInjection |
| 5 | TotalDayMileage | | 33 | DistanceTraveledDTCClear |
| 6 | CruisingRange | | 34 | CatalystTemperature |
| 7 | FuelLevel | | 35 | ChargeAirCoolerTemperature |
| 8 | Service | | 36 | LambdaFuelMixture |
| 11 | Dashboardindicators | | 37 | LambdaSensor |
| 12 | EngineTorque | | 38 | FuelAirRatioCommanded |
| 13 | ExteriorTemperature | | 39 | EvaporativeSystem |
| 14 | EngineSpeed | | 41 | OilPressure |
| 15 | DrivingTime | | 44 | Harnstoff |
| 16 | CoolantTemperature | | 194 | VW526 |
| 17 | BoostPressure | | 195 | Crafter |
| 18 | BarometricPressure | | 196 | UDSPQ |
| 19 | OilTemperature | | 197 | UDSMQBA0 |
| 20 | BatteryVoltage | | 198 | UDSMQBAB |
| 22 | VehicleIdentificationNumber (static) | | 199 | KWP2000 |
| 23 | VehicleSpeed | | | |
| 24 | EngineLoad | | | |
| 25 | EngineTime | | | |
| 26 | EGR | | | |
| 27 | AlcohoInFuel | | | |
| 28 | IntakeAir | | | |

The plug's own database can be newer than v4.2: the test plug (DP_2_0, 2026-12) also
lists object 65 (TypeOfFuel) among its available parameters, matching the v5.1-era
tables of We Connect Go 2.28.5.

## Element ids for the common objects

| id | name | object |
|---|---|---|
| 131072 | VehicleSpeed | 23 |
| 131073 | FuelRelative | 7 |
| 131074 | FuelLiters | 7 |
| 131076 | Odometer | 4 |
| 131077 | CruisingRange | 6 |
| 131078 | ExteriorTemperature | 13 |
| 131080 | BarometricPressure | 18 |
| 131082 | DrivingTime | 15 |
| 131095 | TotalDayMileage | 5 |
| 131098 | AverageValuePerMileage | 1 |
| 262144 | EngineSpeed | 14 |
| 262145 | CoolantTemperature | 16 |
| 262149 | EngineLoad | 24 |
| 327681 | Main | 20 |
| 393216 | VehicleIdentificationNumber (string) | 22 |
| 458752 | NextChangeDays | 8 |
| 458753 | NextChangeMilage | 8 |
| 458758 | NextServiceMilage | 8 |
| 458759 | NextServiceTime | 8 |
| 458760 | MilageSinceLastService | 8 |
| 458761 | DaysSinceLastService | 8 |
| 65536 | WN_WornBrakeLinings | 11 |
| 65544 | WN_EngineCoolantTemperature | 11 |
| 65547 | WN_Fuel | 11 |
| 65551 | RM_Seatbelt | 11 |

Element codes are `(category << 16) | index`, so 131072 is category 2 index 0 and
393216 is category 6 index 0 (OpenPlug-confirmed). Object 11 spans 65536 through
65567 for every warning lamp. Object 4 also carries odometer variants 8210, 8233 and
8240 through 8244; 8245 through 8247 are DP_2_1 additions. Enumerating fields 11 and
24 returns the set the connected car really has. The DP_2_1 database (v5.1) renames
16 to EngineCoolantTemperature and adds 9, 191 through 193, 8245 through 8247,
1048576 through 1048577, 1310721 and 150994944 through 150994955.

## Diagnostic modes and the PDU bridge

The dongle carries three protocol modes in `TSetProtocolModeReq` (envelope field 7):
ExlapMode = 1, BinaryMode = 2, BinaryMode_serviceApp = 3. No caller sends a mode
change in either generation, Java or native: the enum exists as a schema constant and
mode selection is dongle-internal or meant for other Texa/Cymotive clients.
`switchToServiceMode()` and `hangUpSimulation()` are empty pings (fields 13 and 26);
only the app's test hook calls them, and 2.28.5 drops hangUpSimulation and reuses its
slot 26 for `TDiagConfigReportReq`. The firmware status message carries three version
strings (`Ver_userApp`, `Ver_serviceApp`, `Ver_uLoader`), so the dongle runs a
service app next to the user app and a bootloader.

The name EXLAP is public elsewhere as VW's MIB2 head-unit telemetry protocol
(Extended Link Access Protocol, XML over plain TCP port 25010, VW spec V1.3 mirrors),
with no UDS or indicator content; OpenPlug contains zero occurrences of the name and
never decodes field 7. Inside the app, EXLAP brands VW's extended live-diagnostic
pipeline: a UDSExlapData table collects dashboard-indicator elements. No native
library on either generation contains the string, so the mode selector reuses the
name app-side.

Vehicle protocol selection: the dongle reports platform identifiers 194 through 199
(VW526, Crafter, UDSPQ, UDSMQBA0, UDSMQBAB, KWP2000) through fields 11 and 24. The
stock app maps them to a car-platform enum (KWP2000 to g, UDSMQBAB to b, UDSMQBA0 to
c, Crafter to e, VW526 to f, UDSPQ to d) and normalizes negative codes with +256.
Raw diagnostic commands have no numeric constants in Java: they ride inside
`TPDURequest.DataField`. The native stack never sees a platform or command name
either; it receives numeric UrlCodes and the protocol enum, and the support-v4 `cmd=`
string in the dex is a fragment-manager debug dump, not diagnostics.

Protocol enum offset: the Java enum `PDUProtocol` numbers ISOUDSonCAN through
VW2000LPonTP20 as 0 through 3 while the proto enum numbers them 1 through 4;
NO_PROTOCOLTYPE is 5 on both sides. A client building `TPDUReq` by hand must use the
proto numbers. Verified in code: the C++ enums are 0-based and the native switch adds
1, and a protocol value above 4 is rejected with "Unsupported protocol" and return
-1, so NO_PROTOCOLTYPE (5) cannot be sent from the client.

CommParam pairs are opaque {i32, i32} and the client stack carries no ID constants;
in 2.28.5 the app builds them from a backend-synced PduDatabase, so the ID space is
defined by the VW backend and the dongle. 2.28.5 also adds a chunked diagnostic
receive path (TEncMsg at response field 26, TSubFragment socket reassembly, and a
ChunkManager that groups fragments by a 64-byte key and flushes on key change,
delivered as onChunk), a chunked sendPDU flag, and TDiagConfigReport (request reuses
slot 26; response field 27 carries version, configResult, a 22-byte VIN and two
flags), gated to DP_2_1 dongles. TKeys (two 66-byte fields) and TAntiReplay decode
cleanly but no code branches on them.

Transport eras per public sources, for reading raw responses: KW1281 on K-line, in
use 1990 to 2003; KWP2000 over K-line or VW's TP2.0 CAN transport through the mid
2000s; UDS over CAN (ISO 15765 plus 14229) from the late 2000s. "VW 2000 LP on
TP2.0" has no public spec; the KWP2000-over-TP2.0 reading is reverse-engineered
(icanhack.nl, jazdw.net/tp20).

Live test (2026-12-19, DP_2_0 firmware): the plug answers every hand-built TPDUReq
with `TErrorRsp` reason 2 (ProtobufDecodeFailure) and no ack. The request bytes were
verified byte-identical to what the stock app's native protobuf descriptor emits for
the same message (field numbers, wire types, order, required presence, empty
CommParams), so the refusal is firmware-side: the DP_2_0 plug's TPDUReq decode does
not accept the schema the stock client stack encodes. Until a stock 2.28.5 PDU
session is captured or the firmware is read, treat the bridge as unusable on DP_2_0
and read values through the Subscribe stream.

## Unverified

`CommParam` ID space (backend-defined via PduDatabase; enumerate on-device or sniff a
stock 2.28.5 session). Subscribe `Timeout` semantics beyond the stock value. Inner
protobuf layout of `TPDU.DataField` when a push is fragmented. Which session branch
(PSK or SRP) a given unit takes, and whether the etm/ems requirement holds on DP_2_0.
GATT-tunnel characteristic names for the alternate BLE data path. Purpose of
TKeys/TAntiReplay and the EncMsg decrypt step (no consumer in the client libs).
Where the manual-mode PIN comes from (label, app or pairing dialog).

## Sources

IANA TLS cipher suite registry for 0xC037. RFC 4279 for alert 115. App behaviour from
`de.volkswagen.vwconnect` 1.50.12, 1.69.3 and 2.28.5 (descriptor and datlib traces).
Dongle behaviour from live scans and handshakes on 2026-12-17. Device identity from
FCC filing T8RDP15. EXLAP as MIB2 telemetry protocol: VW spec V1.3 mirrors on
document shares. Third-party cross-reference: OpenPlug (github.com/respi02/openplug,
MIT), a clean-room app for the Skoda DataPlug on the same TEXA hardware,
live-verified 2026-11-13; its SRP and framing findings are cited above. RFC 5054 for
SRP groups, RFC 7366 for encrypt-then-MAC, RFC 7627 for extended master secret.
Diagnostic-mode internals from symbol-level reverse engineering of the native dat
stack on both generations. TEXA DP2.2-488 user manual documents part number
5GV 051 629 E but no internal protocol.
