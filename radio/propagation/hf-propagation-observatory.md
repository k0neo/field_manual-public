# HF Propagation Observatory

## Purpose

An empirical HF propagation observation system
using PSKReporter, authenticated transport,
Perl ingestion, SQLite, and ZFS archival storage.

The reference deployment was commissioned on
2026-12-07.

The observatory complements predictive tools
such as VOACAP.

## Architecture

The reference architecture separates three
operational responsibilities:

- Production acquisition on Linux.
- Authoritative ingestion and storage on FreeBSD.
- Software development and isolated testing.

A separate infrastructure server preserves
independent backups.

This arrangement permits acquisition software
to be maintained independently of scientific
data storage.

SQLite database writes occur locally on the
authoritative server rather than over NFS.

## Observation Source

PSKReporter provides empirical amateur-radio
reception observations and receiver information.

Project website:

https://pskreporter.info/

Developer documentation:

https://pskreporter.info/pskdev.html

The reference collector requests a three-hour
observation window every ten minutes.

Overlapping observation windows require
duplicate handling at ingestion.

Consult current upstream documentation before
deploying an automated collector.

The acquisition component does not require
local radio hardware.

## Acquisition Pipeline

The Linux acquisition component uses Bash,
curl, xmllint, SHA-256, and filesystem locks.

The acquisition sequence is:

1. Obtain the acquisition lock.
2. Evaluate the persistent request interval.
3. Record the acquisition attempt.
4. Download the XML response.
5. Validate response size and XML structure.
6. Calculate the payload checksum.
7. Atomically insert the validated file into
   a persistent delivery queue.
8. Record successful queue insertion.

The collector distinguishes attempted
acquisition from successful acquisition.

Failed HTTP requests do not advance the
successful acquisition timestamp.

Malformed responses are rejected or
quarantined as appropriate.

## Delivery Pipeline

Delivery is independent of acquisition.

Each payload is transmitted over authenticated
SSH with its checksum, timestamp, and size.

The authoritative receiver validates the
payload before ingestion.

The sender removes queued data only after
receiving the expected checksum acknowledgment.

Temporary delivery failures therefore preserve
previously collected observations.

The acquisition and delivery processes use
separate locks.

## Authoritative Storage

The FreeBSD server uses Perl for ingestion,
SQLite for structured observations, and ZFS
for filesystem storage.

The database separates:

- Acquisition provenance.
- Individual reception observations.
- Receiver population snapshots.
- Reception-to-acquisition relationships.
- Station configuration metadata.

Original XML responses are preserved with
their SHA-256 checksums.

Transactional ingestion and duplicate handling
protect the scientific record from repeated
delivery and overlapping observation windows.

## Scheduling

The reference Linux deployment uses separate
systemd oneshot services and timers.

Acquisition runs ten minutes after completion
of the previous scheduled execution.

Delivery runs approximately once per minute
when the preceding execution is complete.

Both timers start automatically following
a reboot.

An independent persistent acquisition rate
limiter prevents premature requests.

## Regression Testing

Isolated testing substitutes a simulated HTTP
client for the production network client.

The reference tests established:

- Successful XML acquisition and queue insertion.
- Acquisition rate limiting.
- Invalid XML rejection and quarantine.
- Concurrent acquisition exclusion.
- HTTP failure handling after a partial download.
- Preservation of previously queued files.
- Preservation of the successful acquisition timestamp.
- Correct release of acquisition locks.

The simulated failure tests did not require
requests to the upstream service.

## Production Acceptance

The reference deployment demonstrated:

| Acceptance criterion | Result |
|---|---|
| Live XML acquisition | PASS |
| Authenticated delivery | PASS |
| Transactional ingestion | PASS |
| Receiver snapshot ingestion | PASS |
| Payload acknowledgment | PASS |
| Unattended acquisition | PASS |
| Unattended delivery | PASS |
| Persistent rate limiting | PASS |
| Autonomous reboot recovery | PASS |
| Post-reboot acquisition and delivery | PASS |
| Database integrity | PASS |
| Foreign key integrity | PASS |
| Independent backup verification | PASS |

The first unattended dataset was approximately
1.3 MB and was acknowledged within 40 seconds
of queue insertion.

The system operated alongside an existing
production APRS iGate.

## Scientific Interpretation

Receiver snapshots describe the receiver
population reported by the source service.

They do not independently establish that a
transmitted signal propagated successfully
between two stations.

Repeated receiver snapshots are not equivalent
to counts of unique receiver stations.

The reference commissioning verified live
receiver snapshot ingestion and historical
reception-report ingestion.

New live reception-report acceptance remains
pending.

Station configuration metadata must also be
maintained before observations are used for
controlled comparative antenna studies.

## Backup Strategy

Use SQLite's online backup mechanism to
preserve a consistent database copy while
production ingestion continues.

Derive the raw archive inventory from the
completed database backup rather than the
changing production database.

Verify every referenced XML checksum.

Preserve ingestion and acquisition configuration
separately from the scientific data.

Encrypt archives containing private SSH keys
before transferring them to independent storage.

ZFS snapshots provide additional local
recovery points but are not substitutes
for independent backups.

The reference backup contained seven
acquisition datasets and 39916 receiver
snapshot records.

Database and archive verification passed.

## Limitations

Recurring backup scheduling, retention
policies, complete restoration testing,
and scientific visualization remain future
work.

This document is a verified architectural
and commissioning record, not a complete
standalone installation or recovery procedure.

Private infrastructure identities, exact
network addresses, credential locations,
and backup locations are deliberately omitted.

## Related Documentation

- [VOACAP and PythonProp](voacap-pythonprop.md)
- [Engineering and Troubleshooting SOP](../../procedures/engineering-sop.md)
- [Aurra Sing APRS iGate](../packet/aurra-sing.md)

## Revision History

2026-12-07 - Initial curated production
architecture and commissioning record.
