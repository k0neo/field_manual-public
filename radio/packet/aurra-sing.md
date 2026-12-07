# Aurra Sing — Bidirectional APRS iGate

## Deployment Status

Production commissioning verified 2026-12-06.

This document describes a dedicated, unattended
VHF APRS iGate using the AURSINC VHF APRS RF Node
and Dire Wolf under Linux.

The reference deployment passed independent RF
reception, bidirectional APRS messaging,
persistent audio calibration, and autonomous
system reboot acceptance.

Private infrastructure details have been omitted
or generalized for public publication.

## Hardware and Software

| Component | Reference deployment |
|---|---|
| Computer | Lenovo ThinkCentre M710q |
| Processor | Intel Core i3-6100T |
| Operating system | Linux Mint 22.3 |
| Radio | AURSINC VHF APRS RF Node |
| RF module | SR110V |
| Nominal RF power | 1 W |
| Frequency | 144.390 MHz |
| Channel bandwidth | 25 kHz setting |
| Modem | 1200-baud AFSK |
| Antenna | Outdoor 2 m/70 cm J-pole |
| Dire Wolf | 1.8.1 |
| Hamlib | 4.6.5 |
| GPSD | 3.25 |
| Chrony | 4.5 |
| nftables | 1.0.9 |
| WirePlumber | 0.4.17 |
| PipeWire | 1.0.5 |

The RF output power and modulation deviation were
not independently measured.

Use the appropriate APRS frequency and comply with
applicable amateur radio regulations in your region.

## Architecture

    VHF antenna
         |
    AURSINC RF node
         |
    USB audio and hardware PTT
         |
    Dire Wolf
         |
    APRS-IS

Additional local services provide:

- Restricted AGW and KISS application interfaces.
- Network GPSD connectivity.
- GPS-derived network time synchronization.
- Automatic GPSD upstream connection recovery.
- Persistent audio calibration.
- Unattended systemd operation.

The reference installation is a bidirectional
iGate, not a digipeater.

## USB Operating Modes

The commissioned AURSINC device exposes different
interfaces depending on USB-C connector orientation.

| Mode | USB interface | Vendor:Product |
|---|---|---|
| Programming | CH340 serial | 1a86:7523 |
| Operation | C-Media audio and HID | 0d8c:0012 |

With the supplied cable, the programming orientation
places the cable's 6A marking toward the radio label.

Reversing the connector exposes the audio and
hardware PTT interfaces.

Verify this behavior on your own hardware.
Other cables and hardware revisions may differ.

Stop Dire Wolf before disconnecting or reorienting
the USB connector.

## Radio Programming

The verified serial interface uses:

    Baud rate: 9600
    Data bits: 8
    Parity: None
    Stop bits: 1
    Flow control: None
    Command termination: CRLF

Connection command:

    AT+DMOCONNECT

Expected response:

    +DMOCONNECT:0

North American APRS channel configuration:

    AT+DMOSETGROUP=1,144.3900,144.3900,00,1,00,0

Expected response:

    +DMOSETGROUP:0

This command selects the 25 kHz bandwidth setting,
144.390 MHz transmit and receive frequencies,
squelch setting 1, and disabled CTCSS.

The final command parameter has not been
independently characterized.

Command acceptance does not constitute independent
frequency readback.

Programming was performed using Perl and
Device::SerialPort.

The applicable distribution package is:

    libdevice-serialport-perl

Manufacturer reference resources:

https://github.com/jumbo5566/cm108direwolfWinLinuxVHFigate

## Persistent Audio Device Identification

Avoid relying on a numerical ALSA card index,
which can change following reboot.

The reference deployment assigns the persistent
ALSA card identifier AURSINC through udev.

Example rule structure:

```udev
SUBSYSTEM=="sound", ACTION=="add", DEVPATH=="<DEVICE_PATH_PATTERN>", KERNEL=="card[0-9]*", ATTRS{idVendor}=="0d8c", ATTRS{idProduct}=="0012", ATTR{id}="AURSINC"
```

Replace DEVICE_PATH_PATTERN with the verified
device path pattern for your installation.

The physical USB topology must be established
locally before applying the rule.

Useful diagnostic commands:

```bash
/usr/bin/aplay -l
/usr/bin/arecord -l
/usr/local/bin/cm108
```

The service account must have appropriate access
to the USB audio and CM108 HID interfaces.

The reference deployment uses CM108 GPIO 3 for PTT.

## Audio Calibration

Reference ALSA device:

    plughw:AURSINC,0

| Control | Raw value | Percentage | Gain |
|---|---:|---:|---:|
| Speaker playback | 14/37 | 38% | -23 dB |
| Microphone capture | 18/35 | 51% | +6 dB |

Additional settings:

    Speaker playback: Enabled
    Microphone capture: Enabled
    Microphone playback: Muted
    Automatic gain control: Disabled

Inspect the mixer:

```bash
/usr/bin/amixer -c AURSINC scontents
```

Save the calibrated mixer state:

```bash
sudo /usr/sbin/alsactl store AURSINC
```

Restore the saved state:

```bash
sudo /usr/sbin/alsactl restore AURSINC
```

These settings were validated through successful
over-the-air packet reception and transmission.

They are reference values, not a substitute for
calibrating another radio or audio interface.

## Desktop Audio Isolation

WirePlumber was observed to change the dedicated
radio capture gain following reboot.

The radio interface was excluded from desktop
audio management using a WirePlumber 0.4 rule.

Example configuration:

```lua
local rule = {
    matches = {{
        { "device.vendor.id", "equals", "0x0d8c" },
        { "device.product.id", "equals", "0x0012" },
        { "device.bus-path", "equals", "<DEVICE_BUS_PATH>" },
    }},
    apply_properties = { ["device.disabled"] = true },
}
table.insert(alsa_monitor.rules, rule)
```

Reference configuration directory:

    /etc/wireplumber/main.lua.d/

Replace DEVICE_BUS_PATH with the locally verified
audio device property.

The rule intentionally excludes only the
designated radio interface.

WirePlumber 0.5 and later use a different
configuration architecture. Review compatibility
before applying this example to newer versions.

## Dire Wolf Build Provenance

| Component | Revision |
|---|---|
| Dire Wolf | 1.8.1 |
| Dire Wolf source commit | a231971a652bfb574a4bae9a5d875fbce53d2267 |
| Hamlib | 4.6.5 |
| Hamlib abbreviated revision | 8a6bd5 |

The installed Dire Wolf executable includes GPSD,
Hamlib, and CM108 hardware PTT support.

The reference installation depends on a locally
installed Hamlib shared library:

    /usr/local/lib/libhamlib.so.4

When preserving locally compiled executables,
identify and preserve their runtime dependencies.

Inspect library dependencies:

```bash
/usr/bin/ldd /usr/local/bin/direwolf
```

Upstream projects:

- https://github.com/wb2osz/direwolf
- https://github.com/Hamlib/Hamlib

## Dire Wolf Configuration

The following is a generalized excerpt of the
verified production configuration.

```text
ADEVICE plughw:AURSINC,0

CHANNEL 0
MYCALL <YOUR_CALLSIGN_SSID>
MODEM 1200
PTT CM108

AGWPORT 8000
KISSPORT 8001

IGTXLIMIT 6 10

IGSERVER noam.aprs2.net
IGLOGIN <YOUR_CALLSIGN_SSID> <YOUR_PASSCODE>

IGTXVIA 0

PBEACON sendto=IG delay=1 every=15 lat=<LATITUDE> long=<LONGITUDE> symbol="I&" comment="Bidirectional APRS iGate"

PBEACON sendto=0 delay=2 every=30 lat=<LATITUDE> long=<LONGITUDE> symbol="I&" comment="Bidirectional APRS iGate"
```

Replace every placeholder before using the
configuration.

Protect the completed configuration with
appropriate ownership and permissions.

The reference configuration uses permissions 0600.

Never publish authentication credentials.

## APRS Operating Policy

| Parameter | Reference configuration |
|---|---|
| RF-to-Internet gating | Enabled |
| Internet-to-RF gating | Enabled, restricted |
| Internet beacon interval | 15 minutes |
| RF beacon interval | 30 minutes |
| APRS symbol | I& |
| Outgoing digipeater path | None |
| Digipeating | Disabled |
| Internet-to-RF rate limits | 6 per minute, 10 per five minutes |

The installed Dire Wolf implementation applies
recently heard station criteria to Internet-to-RF
message forwarding.

The reference deployment uses direct RF delivery
without a digipeater path.

Acceptance testing verified successful forwarding
to a recently heard direct RF station and rejection
of messages addressed to stations outside the
applicable 180-minute, zero-hop criterion.

Unrestricted Internet-to-RF forwarding is not
provided.

## Headless Systemd Operation

The reference installation uses an
unprivileged account with audio group
membership.

Generalized service example:

```ini
[Unit]
Description=Dire Wolf APRS iGate
Wants=alsa-restore.service network-online.target
After=sound.target alsa-restore.service network-online.target
StartLimitIntervalSec=0

[Service]
Type=simple
User=<SERVICE_USER>
SupplementaryGroups=audio
WorkingDirectory=<SERVICE_HOME>
ExecStart=/usr/local/bin/direwolf -c <CONFIG_PATH> -t 0
Restart=on-failure
RestartSec=10s
StandardOutput=journal
StandardError=journal
NoNewPrivileges=true
UMask=0027

[Install]
WantedBy=multi-user.target
```

Replace the account and path placeholders.

The reference installation also uses separate
systemd overrides for hardware and firewall
dependencies.

### Hardware Dependency

The hardware override uses Requires and After
dependencies on the designated USB audio device.

The device unit name must be derived from the
actual persistent device path.

The following service directive restores the
calibrated audio settings before startup:

```ini
[Service]
ExecStartPre=+/usr/sbin/alsactl restore AURSINC
```

### Firewall Dependency

```ini
[Unit]
Requires=nftables.service
After=nftables.service
```

### Network Readiness

Network readiness ordering eliminated an initial
DNS lookup failure observed during an earlier
reboot test.

The applicable network wait-online service must
be correctly configured.

Network-online ordering does not guarantee
continued DNS or Internet availability.

Dire Wolf's native reconnection behavior remains
necessary.

## Network Security

AGW and KISS interfaces are restricted to local
applications using nftables.

Example dedicated firewall table:

```nftables
table inet aprs_guard
flush table inet aprs_guard
table inet aprs_guard {
    chain input {
        type filter hook input priority filter;
        policy accept;
        iifname != "lo" tcp dport { 8000, 8001 } counter drop
    }
}
```

This rule protects the two designated TCP ports.
It is not a complete host firewall.

Integrate the rule with your existing firewall
configuration rather than replacing unrelated
rules or flushing the complete ruleset.

The reference installation also prevents the
packaged nftables service's stop operation from
flushing unrelated firewall tables.

The applicable override is:

```ini
[Service]
ExecStop=
```

Review the installed service definition before
applying this override.

Local AGW and KISS connectivity was verified.

Connections from another LAN host were dropped,
and the firewall counters confirmed the drops.

Firewall persistence was verified after reboot.

## GPSD Network Relay

The reference installation uses a remote GPSD
server attached to a dedicated GPS receiver.

Generalized configuration:

```bash
START_DAEMON="true"
GPSD_OPTIONS="-n"
DEVICES="gpsd://<GPS_SERVER>:2947"
USBAUTO="false"
OPTIONS=""
```

Configuration file:

    /etc/default/gpsd

The empty OPTIONS variable satisfies the
installed GPSD service definition.

GPSD startup is ordered after network-online.target.

The GPSD service and socket are enabled at boot.

The fixed APRS station position was obtained
from a valid GPS fix and configured statically.

## Automatic GPSD Recovery

An initial GPSD connection failure may leave
the daemon running without an active upstream
GPS source.

The reference installation uses a periodic
connection health check to address this condition.

Recovery logic:

1. Determine whether the local GPSD service is active.
2. Identify its current process ID.
3. Check for an established TCP connection from
   that process to the designated upstream server.
4. If the connection exists, take no action.
5. If the connection is absent, test upstream
   server reachability.
6. If the upstream server is reachable, restart
   GPSD and verify the restored connection.
7. If the upstream server is unreachable, defer
   recovery until the next scheduled check.

An intentionally stopped GPSD service is not
automatically restarted by this utility.

The health check runs through a systemd oneshot
service and timer.

Reference timer configuration:

```ini
[Unit]
Description=Periodic GPSD upstream connection health check

[Timer]
OnBootSec=60s
OnUnitActiveSec=60s
AccuracySec=5s
Unit=gpsd-relay-health.service

[Install]
WantedBy=timers.target
```

Controlled connection interruption and missing-device
tests passed during commissioning.

An established but stalled GPS data stream is
not detected by the reference implementation.

The complete site-specific recovery utility is
not included in this public edition.

## GPS-Derived Time Synchronization

The upstream GPS server provides a GPS/PPS-derived
stratum-1 NTP reference.

The iGate operates as a stratum-2 NTP client.

Example Chrony configuration addition:

```text
server <GPS_NTP_SERVER> iburst prefer
```

Public NTP sources are retained as alternatives.

The GPS reference server does not advertise an
unsynchronized local fallback clock.

GPS receiver timing offsets must be calibrated
for the actual receiver and installation.

Do not assume that another receiver requires
the same NMEA timing correction.

Chrony-reported synchronization offsets are not
independent measurements of absolute UTC accuracy.

## Operational Diagnostics

### Verify production services

```bash
/usr/bin/systemctl --failed --no-pager

/usr/bin/systemctl is-active \
    direwolf.service \
    gpsd.service \
    gpsd.socket \
    chrony.service \
    nftables.service
```

### Verify Dire Wolf reliability

```bash
/usr/bin/systemctl show direwolf.service \
    -p MainPID -p NRestarts -p ActiveState
```

### Verify GPS-derived time

```bash
/usr/bin/chronyc tracking
/usr/bin/chronyc sources -v
```

### Verify network interfaces

```bash
sudo /usr/bin/ss -tnp state established \
    '( dport = :2947 or dport = :14580 )'

sudo /usr/sbin/nft list table inet aprs_guard
```

### Inspect radio audio

```bash
/usr/bin/amixer -c AURSINC scontents
```

### Inspect Dire Wolf operation

```bash
sudo /usr/bin/journalctl \
    -u direwolf.service -n 100 --no-pager
```

Review diagnostic output for private station
information before publishing it.

## Operational Acceptance

Commissioning date: 2026-12-06.

| Test | Result |
|---|---|
| Independent RF packet reception | PASS |
| Independent outbound RF decoding | PASS |
| KISS transmit submission | PASS |
| RF-to-APRS-IS position delivery | PASS |
| APRS-IS-to-RF messaging | PASS |
| RF-to-APRS-IS messaging | PASS |
| Third-party packet encapsulation | PASS |
| Restricted message forwarding | PASS |
| Scheduled Internet beaconing | PASS |
| Scheduled RF beaconing | PASS |
| Persistent audio calibration | PASS |
| GPSD upstream recovery | PASS |
| GPS-derived time synchronization | PASS |
| Local interface connectivity | PASS |
| Remote interface rejection | PASS |
| Autonomous reboot | PASS |
| Configuration integrity | PASS |

RF-to-Internet delivery was independently verified
through APRS.fi.

Internet-to-RF messaging was independently verified
through APRSdroid.

Outbound RF transmissions were decoded by
independent amateur radio receivers.

Final reboot acceptance completed with:

- Zero failed systemd units.
- Zero unexpected Dire Wolf restarts.
- Successful APRS-IS authentication.
- Successful scheduled Internet beaconing.
- Scheduled RF beacon transmission logged by Dire Wolf.
- Persistent calibrated mixer settings.
- Operational GPSD and Chrony services.

These results apply to the original reference
deployment, not to an independent installation
of the generalized examples in this document.

## Backup and Recovery

Preserve the working configuration, systemd units,
udev rules, mixer state, firewall configuration,
GPSD recovery utility, locally compiled executables,
runtime libraries, and source provenance.

The reference deployment was backed up using
compressed archives and SHA-256 checksum manifests.

Verification included:

- Compression integrity testing.
- Isolated archive extraction.
- Individual file checksum comparison.
- File permission verification.
- Independent off-host storage.
- AES-256 encryption of the credential-bearing archive.
- Decryption and original checksum comparison.

All listed backup verification tests passed.

Keep credentials and private station information
out of public repositories.

Specific archive locations and private recovery
inventories are intentionally omitted.

These procedures do not constitute a complete
disaster-recovery manual.

## Known Limitations

- Maximum RF coverage has not been characterized.
- Actual RF output power and deviation remain unmeasured.
- Automatic APRS message acknowledgments remain unverified.
- Prolonged GPS and Internet outages remain incompletely tested.
- GPSD recovery does not detect stalled established data streams.
- Arbitrary USB hotplug recovery remains unverified.
- Independent decoding of the specific final-reboot RF beacon was not recorded.
- Remote AGW and KISS rejection was tested before the final reboot; rule persistence was verified afterward.
- Restoration and operational acceptance on replacement hardware remain untested.

## Related Documentation

- [Dire Wolf and YAAC VHF APRS](direwolf-yaac.md)
- [Engineering and Troubleshooting SOP](../../procedures/engineering-sop.md)

## Revision History

2026-12-06 - Initial curated public deployment record.
