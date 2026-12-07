# Linux Hostname Migration in a Mixed-OS Network

## Purpose

This procedure describes hostname standardization
on Linux workstations and Raspberry Pi systems
within a network using FreeBSD infrastructure
servers.

The reference migration was completed on
2026-12-06.

## Engineering Objectives

- Preserve existing network addresses.
- Preserve application and service availability.
- Maintain backward-compatible DNS resolution.
- Protect existing configuration files.
- Verify monitoring after migration.
- Preserve historical operational records.

## Migration Procedure

### 1. Assess Dependencies

Identify hostname references in:

- DNS records.
- DHCP reservations.
- Local hosts files.
- Monitoring configurations.
- Application and scheduled-job configurations.
- Network filesystem access restrictions.

Distinguish hostname-based dependencies from
address-based dependencies.

Use the network administrator's established
inventory rather than repeating unnecessary
discovery.

### 2. Preserve Existing Configuration

Create recoverable backups of the files that
will be modified.

Compare backup checksums with the originals.

### 3. Update DNS

Establish the new canonical forward DNS record.

Update the corresponding reverse DNS record.

Retain the previous forward record when needed
for application compatibility.

Validate Unbound configuration before reloading:

    unbound-checkconf

Verify forward and reverse resolution.

Remember that DNS caches may temporarily retain
previous records.

### 4. Update DHCP Reservations

For reserved clients, update the hostname
declaration and host-name option as appropriate.

Preserve hardware addresses and reserved
IP addresses.

Validate the DHCP configuration before applying it.

Do not assign permanent DNS records to arbitrary
dynamic addresses.

### 5. Update the Linux Hostname

Preserve the original files:

    /etc/hostname
    /etc/hosts

Update the applicable local hostname entry.

Apply the new hostname:

    hostnamectl set-hostname NEW-HOSTNAME

Perform the related modifications within one
privileged shell to avoid transient local
hostname resolution warnings.

Verify the active hostname, persistent hostname,
network interfaces, and service state.

A reboot was not required in the reference
migration.

### 6. Update Monitoring

Modify applicable Prometheus scrape targets.

Validate the configuration:

    promtool check config CONFIGURATION_FILE

Reload Prometheus using its supported
configuration reload mechanism.

Verify successful acquisition using:

    up{instance="NEW-HOSTNAME:9100"}

Historical time series retain their original
instance labels.

Grafana panel queries must also be compatible
with the operating system's exported metrics.

### 7. Verify Production Operation

Inspect applicable network filesystems,
SSH access, application process identifiers,
GPSD connectivity, time synchronization,
and failed system services.

Where service continuity is required, compare
process identifiers before and after migration.

### 8. Preserve Accepted Configuration

Archive the accepted configuration files.

Verify archive integrity and checksums.

Retain an independent off-host copy.

Configuration archives are not substitutes
for complete system recovery images.

## Reference Deployment Results

| Acceptance criterion | Result |
|---|---|
| Four Linux hostnames migrated | PASS |
| Existing network addresses preserved | PASS |
| Forward and reverse DNS | PASS |
| Legacy DNS compatibility | PASS |
| DHCP reservation migration | PASS |
| Prometheus target acquisition | PASS |
| GPSD and Chrony process continuity | PASS |
| APRS iGate process continuity | PASS |
| Network filesystem continuity | PASS |
| Independent configuration backups | PASS |
| Reboots required | 0 |

Some Grafana panels required further assessment
despite successful Prometheus acquisition.

Dashboard query compatibility was therefore
treated separately from hostname migration.

Configuration restoration on replacement
hardware was not tested.

Private network identities, addresses, and
backup locations have been omitted.

## Related Documentation

- [Engineering and Troubleshooting SOP](engineering-sop.md)

## Revision History

2026-12-06 - Initial curated public procedure.
