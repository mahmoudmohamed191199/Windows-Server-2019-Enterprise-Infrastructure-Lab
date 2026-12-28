# 01 – Infrastructure Overview

## Purpose
This lab was designed to practice the deployment and administration of a small Windows Server domain environment.

## Network
- Virtualization platform: VMware Workstation.
- Network mode: Host-Only.
- Subnet: `192.168.1.0/24`.
- Primary server: `PDC` – `192.168.1.2/24`.
- Additional domain controller: `ADC` – `192.168.1.3`.
- Domain: `FINAL.LOCAL`.

The original lab brief lists `192.168.1.1` as the default gateway. The identity of that address has not yet been confirmed, so this document does not identify it as a router or VMware host adapter.

## Main systems
| System | Role | Address |
|---|---|---|
| PDC | Primary Domain Controller and infrastructure services | `192.168.1.2` |
| ADC | Additional Domain Controller; backup destination and replica target | `192.168.1.3` |
| Client | Domain-joined workstation | DHCP-assigned address (exact address not recorded) |

## Diagram
See [`../Architecture/network-topology.mmd`](../Architecture/network-topology.mmd).

## To verify
Record the exact VM names, operating system editions, CPU/RAM/disk allocations, and the identity of `192.168.1.1` if the original environment is still available.
