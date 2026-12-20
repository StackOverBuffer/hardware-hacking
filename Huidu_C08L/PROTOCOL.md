# Huidu C08L: protocol spec

Everything needed to connect to the card, query it, and push content. Sources: static
analysis of the firmware binaries (BoxSDK, libXmlSDK, libBoxIOServices, BoxUpgrade,
BoxDaemon; all aarch64, stripped, dynsym intact, decompiled with Ghidra 12.2) and live
tests against my own unit, first image push 2026-04-26, full port map 2026-12-17/18.
Byte sequences marked code-verified come from the decompiled handlers; the rest from live
probes and a LAN capture of vendor app traffic.

## Ports

All listen ports are hardcoded in the binaries (0x2537 = 9527, 0x2711 = 10001, 0x2538 =
9528); the config.xml port entries are consumed by no analyzed binary.

| Port | Proto | Server | Role |
|------|-------|--------|------|
| 9527 | TCP | old::HTcpServer (libBoxIOServices, loaded into BoxSDK) | LEDArt app protocol, primary control path |
| 9527 | UDP | old::HSearchService | old discovery and config |
| 10001 | TCP | sdk::HLocalTcpServer + libXmlSDK | SDK 2.0, XML whitelist applies |
| 10001 | UDP | sdk::HLocalUdpServer | SDK discovery + XML datagrams |
| 9528 | TCP | BoxUpgrade | firmware and program upgrade |
| 6666 | TCP | BoxDaemon | process supervision |

The card advertises over Avahi as `Huidu*C08*china*led*controller.lan`.

## Framing and keepalive

Every TCP server frames packets as `[2B len][2B cmd][payload]`, little-endian, len
counts the whole frame including the 4-byte header, max frame 0x2400. The client
heartbeat is `[len=4][0x005F]` and resets the session receive watchdog. The server sends
`[len=4][0x0060]` when send-idle and drops clients that go silent: 20 s on 9527 (send
idle ping after 5 s), and the SocketTimeInfo default of 600 s on 10001, which is the
effective value here because the config tag is absent. Send 0x005F at least every 20 s
on 9527.

## Discovery

UDP 9527 (old search): 6-byte datagram, 16-bit command 0x0001 at offset 4. The reply is
21 bytes, unicast to the sender: prefix `00 00 00 01 02 00`, then 8 bytes of device info
ending in the device ID string. The same socket answers 0x0003 (device info), and
0x0009/0x0064/0x0066 (net and server address reads; 0x66 returns the configured cloud
endpoint).

UDP 10001 (SDK search): datagram whose first 32-bit word is greater than 0x01000004,
command 0x1001 at offset 4, length 6. Reply 0x19 bytes: prefix `05 00 00 01 02 10`, a
4-byte counter, then the device ID, up to 15 characters.

## TCP 9527: LEDArt app protocol

Handshake, code-verified against old::HTcpServer:

| Step | Client | Reply |
|------|--------|-------|
| 0 | `[len=8][0x000B][version u32]` | `08 00 0C 00 09 00 00 01` |
| 1 | `[len>=6][0x0410][hello string]` | `06 00 11 04 00 00` |
| 2 | `[len=4][0x0300]` | `08 00 01 03 01 00 00 00` |
| 3 | `[len=4][0x040A]` | `05 00 0B 04 00` |

Step 0 moves the connection to state 1, step 2 to state 2. The step 1 hello string is the
session identity handed to the XML executor. Step 3 is intercepted in the shared TCP
layer (a DeviceLocker probe), never reaches the service, and its result sets the session
write-enable flag.

Step 2 is a service selector: `[len=4][cmd]` starts a service and the reply is cmd+1 with
a u32 accept flag. Services on this build: 0x000D HUpdateProject push, 0x0021 HNetHwSet,
0x0029 HNetBootLogo, 0x002F HNetLight, 0x0035 HNetTime, 0x003D HNetScreenTest, 0x0053
HNetUpgrade, 0x0068 HNetReboot, 0x0072 HNetKeyDefine, 0x007E HNetSwitchScreen, 0x0084
HNetLocalUpgrade, 0x0135 HNetPppoe, 0x013F HNetWifi, 0x0206 HNetAppExtern, 0x0300
HNetOldSDK (the LEDArt XML session below), 0x0743 HUpdateProject pull.

XML session on service 0x0300:

- Open: `[len=8][0x0200][direction u16]`, direction 0x0000 = client push. Reply cmd
  0x0201.
- Data: `[len][0x0202][direction u16][XML]`. The device accumulates client XML while
  direction == 0 and answers `06 00 03 02` plus the direction word.
- End: `[len=6][0x0204]`, reply `06 00 05 02` plus the direction word. The accumulated
  XML then executes. If the result is non-empty the device opens its own session:
  `[len=8][0x0200][dir 0x0001]`, 0x0202 frames with direction 0x0001 (payload cap
  0x23FA), then 0x0205 end.

XML shape: root `<sdk>` with a `guid` attribute, `<in method="..." module="...">`
children. The executor is old::HInterfaceManager::ProcessTask, a registry separate from
the 10001 SDK manager. Error result codes: 0x2b handler exception, 0x2c unsupported
method, 0x33 write method without write-enable, 0x3a admin-mode restriction. No method
whitelist on this surface. Registered handler modules: HMGeneral, HMLicense,
HMSystemEnv, HMTimeAdjust, HMBootLogo, HMLightPloy, HMScreenOnOff, HMEthernet, HMPppoe,
HMWifi, HMSensor, HMReboot, HMScreen, HMRelay, HMSensorUpgrade, MShowIconInfo,
MUsbDevice, HMModbusInfo, HMReadBackLog.

Methods verified live: GetIFVersion, GetDeviceInfo, GetSwitchTime (all kSuccess), and
TryLock (a no-op compat stub; real locking is the DeviceLocker feature on 9528).
GetDeviceInfo returns model, device ID, name, cpu, fpga and app version, and screen size
with rotation. My unit reports model C08L, cpu RK.px30, fpga 8.6.70.0, app 7.10.78.0,
screen 128x192 rotation 3. The declared screen size is not the runtime truth: the DRM
mode on card0 is 512x384 (bootargs), and the config files disagree with each other
(640x480 in dev_info.xml, 1024x1024 in config/screen_size).

File session for content push: `[0x0017 open / 0x0019 content / 0x001B close]` ask frames
with 0x0018/0x001A/0x001C answers, device-to-app direction for requested media. The
manifest codes 0x0011/0x0012 seen in vendor app captures travel device-to-app only and
sit in a wrapper layer above this switch; not fully decoded.

Image push, verified live 2026-04-26 with a PNG: open the XML session (0x0200, direction
0), send the `<config.boo>` project XML over 0x0202, end (0x0204), serve the device's
file requests with 0x0019 content frames, commit with a 0x0200/0x0201 poll. The device
decodes and displays. Repeating the loop with fresh assets gives near-live playback.
There is no raw frame stream at this protocol layer.

SetSwitchTime, screen on/off schedule:

```xml
<in method="SetSwitchTime">
  <open enable="true"/>
  <ploy enable="true" mode="0">
    <item enable="true" start="08:00" end="18:00"/>
  </ploy>
</in>
```

`<open>` is required. mode 0 takes flat `<item enable start end>` intervals, mode 1 takes
per-weekday `<weekItem week openAllDay>` with nested `<item start end/>`. Times are
HH:MM strings, overlapping intervals are rejected.

RunCmd, remote shell:

```xml
<sdk guid="##GUID">
  <in method="RunCmd">
    <shell key="<md5-key>" cmd="<shell command>"/>
  </in>
</sdk>
```

The key is the MD5 hex digest of the current SSH password (Credentials below). The
executor is old::HMGeneral::RunCmd, which calls SystemCall(cmd). Failure returns a bare
`<out method="RunCmd"/>` with no result attribute. RunCmd is also on the 10001 whitelist.

## TCP 10001: SDK 2.0

Command set, as documented by the official Huidu C# SDK 2.0.10 and confirmed by the
binary dispatcher:

| Cmd | Name | Direction |
|-----|------|-----------|
| 0x2001 | VersionAsk | client to device |
| 0x2002 | VersionReply | device to client |
| 0x2003 | SdkCmd (XML) | client to device |
| 0x2004 | SdkReply | device to client |
| 0x2005 | Heartbeat | client to device |
| 0x2006 | HeartbeatReply | device to client |
| 0x8001..0x8006 | FileStart/FileContent/FileEnd, ask and reply | both |

My unit answered VersionAsk with transport version 0x01000006. Session states: the
initial state accepts 0x000B or 0x2001. After 0x2001 the session admits the 0x2003 XML
family, FPGA serial control (0x2009/0x200B), version query (0x200F), library control
(0x2011/0x2013), and the file family (0x8001, 0x8007). The 0x000B entry leads to state
0x000C, which admits 0x0604, 0x0043 (the BoxPlayer channel) and 0x3003. The 0x0043 path
relays an inner protocol over 0x3001/0x3002 (inner commands include 0x004F play image,
0x0051 stop image, 0x0600 snapshot); it is refused live on this build, precondition
unknown.

Response chunking: a 12-byte header per chunk, `[u16 chunkLen][u16 0x2004][u32
totalLen]`, max payload 0x23F0. Inbound XML over 8000 bytes carries two extra fields in
the 0x2003 frame: `[2B len][0x2003][u32 total][u32 offset][xml]`.

Whitelist: XML dispatch checks an IsDevelopmentDevice flag or a per-module whitelist. On
non-development devices only GetScreenshot2 and RunCmd (HMGeneral) plus TestAPMode and
TestApModeResult (HMEthernet) pass. Everything else answers result="kUnsupportDeviceType",
code 50. Live probes on my unit saw bare `<out method="..."/>` for gated methods instead
of the code-50 result; which path fires is worth retesting. GetScreenshot2 returns a
screenshot with width, height and format attributes and a base64 or file payload.

## UDP 10001: XML datagrams

Command 0x2003 carries the same XML as a single datagram: a 15-byte device ID at offset 6
must match the local ID or the packet is dropped, and the XML starts at offset 0x15. The
reply copies the device ID back behind prefix `05 00 00 01 04 20`, total length xml plus
0x15, capped at 0x2400. GetDeviceDetail is an aggregate method that runs GetBootLogo,
GetLuminancePloy, GetSwitchTime, GetTimeInfo, GetNetworkInfo and GetHardwareInfo in
sequence.

## TCP 9528: upgrade service

BoxUpgrade. Same framing family. Any first frame of 8 bytes or more draws the version
adaptor reply `08 00 0C 00 09 00 00 01`, which is why HTTP probes and random lines get
answered. Then 0x0410 hello (reply `06 00 11 04`), 0x0730 limit-upgrade flag (reply
0x0731 with a 2-byte flag), and 0x0053 to start an upgrade session (reply 0x0054).

Upgrade session commands:

| cmd | Role |
|-----|------|
| 0x0017/0x0018 | open: NUL filename at frame+4; answer status 0 ok, 2 no space, 3 locker not passed; device receives into Box.tar.gz.huidu_bak |
| 0x0019/0x001A | content append |
| 0x001B/0x001C | close: drop the .huidu_bak suffix, sync |
| 0x0055/0x0056 | upgrade commands, sub = first payload u16: 0 get upgrade result, 1 get limit version, 2 decompress and run the pushed script (name at frame+6), 3 set the decompress command override |
| 0x0057/0x0058 | upgrade-out ack |
| 0x005F | client heartbeat; the server pings 04 00 60 00 every 5 s and disconnects after 5 misses |

The TCP push path skips the MD5 dedup and version floor that guard the USB flow; the
gates here are the client version word vs 0x01000005 (older clients detour through a
data-convert step) and the device locker.

DeviceLocker: 0x040A asks the enabled state (reply 0x040B + 1 byte), 0x040C carries a NUL
password string (reply 0x040D + result byte), and file open is refused with status 3
while the locker is enabled and not passed. It is enabled when the main version is at
least 6.4.9.16 and /root/Box/config/device_locker is non-empty; the default is absent, so
unlocked. The super password is MD5_hex(base64(deviceID) || "HDDevideKey"), computable
offline from the ID alone, and both UDP discovery sockets hand that ID out.

HDPLAYER package format:

```
0x00  8     "HDPLAYER"
0x08  16    MD5 of (xml_size_le || xml || payload)
0x18  4     xml_size, LE u32
0x1C  N     FirmwareInfo XML: Type, Version, DeviceType, Decompress, Script
0x1C+N      payload, zip or tar.gz
```

USB flow: BoxUpgrade watches netlink uevents and mounts the stick at /mnt/usb_storage,
while BoxSDK's own mount appears at /root/usb_dev. The trigger file is
/root/usb_dev/HDPlayerUsbExport/BoxPlayer.bin, then BoxPlayer1.bin, BoxPlayer2.bin, and
so on. The package Script runs as root after decompress, chmod and dos2unix.

## TCP 6666: supervision

BoxDaemon reads supervised processes from /root/Box/SystemConfig/process_info.xml and
restarts them via their RunShell entries when heartbeats stop. The protocol is text over
TCP with no length framing: registration `Registered#<ProcessName>$<PthreadInfo>`,
heartbeat `<ProcessName>#<PthreadInfo>`, sent to 127.0.0.1:6666. Restart follows about 5
missed ticks of ~3 s each. Not a content interface; custom daemons register here to
survive crashes.

## Credentials and vendor plumbing

- SSH (dropbear on 22, users root and hduser): passwords derive from the device ID.
  CalcSSHPassword seeds with `HD_<deviceID>`, runs an MD5/CRC32 loop to 11 characters
  with all four character classes. The field defaults (blank, `huidu`) do not match. The
  device ID is printed on a QR sticker and handed out by both UDP discovery sockets.
- A hardcoded DebugPassword `79753896` works when `/root/rootDebug` exists on the card.
- RunCmd key = MD5(SSH password); rotating the password rotates the key.
- libBoxIOServices ships an ngrok binary and spawns
  `/root/Box/ngrok/ngrok -log=stdout -config=/root/Box/ngrok/ngrok.cfg start ssh &`,
  tunnel ngrok1.huidu.cn:4443, remote port 29001 mapped to local tcp 23. Nothing listens
  on 23 in this build, so the vendor remote-shell plumbing is inert.
- The configured cloud endpoint is https://www.led-cloud.cn:443 (WebServer tag in the SDK
  config, served to apps over UDP 9527 cmd 0x66). Outbound HTTP and MQTT reporting runs
  through curl inside libBoxIOServices. The SDKTcpServer outbound client class is stubbed
  on this build (ParseUrl and RecvPacket are empty).

## Unverified

- The 0x0011/0x0012 manifest payload semantics (wrapper layer, device-to-app direction).
- The exact reply bytes for gated 10001 methods; the dispatcher predicts code 50, live
  probes saw bare `<out>`.
- The UDP 9527 search request beyond length 6 and command 0x0001 at offset 4.
- The 0x0043 BoxPlayer entry runtime precondition (refused live, static path recovered).
- Whether the SDKTcpServer class is live on other Huidu models (stubbed on this one).