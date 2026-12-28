# 01 – Infrastructure Overview

## 1. Project Purpose

This project is a hands-on Windows Server 2019 infrastructure lab built to simulate core services commonly found in a small enterprise environment. It brings together centralized identity management, endpoint policy, name and address services, shared storage, printing, virtualization, and backup.

The environment was deployed using VMware Workstation and a Host-Only virtual network. The lab is intended for learning and portfolio demonstration; it is not presented as a production deployment.

## 2. Lab Environment

| Component | Recorded configuration |
|---|---|
| Virtualization platform | VMware Workstation |
| Virtual network mode | Host-Only |
| IPv4 subnet | `192.168.1.0/24` |
| Domain | `FINAL.LOCAL` |
| Primary server | `PDC` – `192.168.1.2/24` |
| Additional domain controller | `ADC` – `192.168.1.3` |
| Client | Domain-joined Windows client; exact address not recorded |
| Server operating system | Windows Server 2019 |

The original lab brief listed `192.168.1.1` as the default gateway. Its device identity and whether it was actually configured on the Host-Only network have not been confirmed. It is therefore not represented as a router in the topology.

## 3. Systems and Responsibilities

| System | Main responsibilities |
|---|---|
| PDC | Primary domain controller; AD DS, DNS, DHCP scope, IIS, and Hyper-V host |
| ADC | Additional domain controller; DNS, DHCP failover partner, Hyper-V Replica target, and backup destination |
| Domain client | Joined to `FINAL.LOCAL`; used to consume and validate domain services |

The exact distribution of every role and service should be checked against Server Manager on the original VMs if a role-level inventory is required.

## 4. Network Design

All recorded lab systems were connected to the same VMware Host-Only network, using the `192.168.1.0/24` subnet.

Host-Only networking provides connectivity between the host and attached virtual machines, and between virtual machines on that virtual network. It does not provide Internet access by itself. Any external connectivity would require an additional configured path, which is outside the confirmed design recorded here.

See [the network topology diagram](../Architecture/network-topology.mmd).

## 5. Services Implemented

- **Identity:** Active Directory Domain Services, domain users and groups, Organizational Units, and an additional domain controller.
- **Policy and security:** Group Policy settings for password/account lockout, remote access/support, and selected Windows restrictions.
- **Network services:** DNS records and Round Robin; DHCP scope, exclusions, lease duration, and failover partner.
- **Web:** IIS installation and default website configuration.
- **File and print:** Departmental and public shares, access restrictions, file screening, quota, and printer restrictions.
- **Virtualization and recovery:** Hyper-V virtual machine, Hyper-V Replica configuration, and scheduled server backup.

Detailed configuration notes are maintained in the numbered documents in this folder.

## 6. Documentation Accuracy

This repository distinguishes between:
- **Recorded configuration:** details captured from the completed lab requirements and user-confirmed implementation.
- **To verify:** implementation metadata or test outcomes that were not captured and should not be guessed.

The project does not claim successful failover, replication recovery, or restore testing unless evidence is added.

## 7. Remaining Inventory Items

If the original VMs are available, the following can be added later without requiring a large screenshot collection:

- Exact VM names, Windows Server editions/builds, and resource allocations.
- Exact Host-Only adapter name and host virtual-adapter address.
- Confirmed status and ownership of `192.168.1.1`, if applicable.
- Client hostname and DHCP lease.
- Exported role and feature inventory.

---

**Project:** Windows Server 2019 – Enterprise Infrastructure Lab  
**Related documents:** [Active Directory](02-active-directory.md) · [Group Policy and Security](03-group-policy-and-security.md) · [DNS and DHCP](04-dns-and-dhcp.md) · [File Services and Printing](05-file-services-and-printing.md) · [Hyper-V and Backup](06-hyper-v-and-backup.md)
