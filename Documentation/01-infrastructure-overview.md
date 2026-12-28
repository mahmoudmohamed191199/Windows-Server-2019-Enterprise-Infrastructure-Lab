# 01 – Infrastructure Overview

## Project goal

I built this Windows Server 2019 lab to practise setting up and managing the services that support a small domain-based business network. Rather than treating each Windows Server role as a separate exercise, I connected the services in one environment so I could work with the relationships between identity, policy, DNS, DHCP, file access, virtualization, and recovery.

The lab runs in VMware Workstation on a Host-Only virtual network. It is a learning and portfolio project, not a production deployment.

## Lab environment

| Component | Configuration |
|---|---|
| Virtualization platform | VMware Workstation |
| Network mode | Host-Only |
| IPv4 network | `192.168.1.0/24` |
| Domain | `FINAL.LOCAL` |
| Primary Domain Controller | `PDC` – `192.168.1.2/24` |
| Additional Domain Controller | `ADC` – `192.168.1.3` |
| Client | Windows client joined to the domain |
| Server operating system | Windows Server 2019 |

The original lab brief included `192.168.1.1` as a default gateway. I have not confirmed the device behind that address or whether it was configured on the Host-Only network, so it is not shown as a router in the topology.

## Servers and roles

| System | Role in the lab |
|---|---|
| `PDC` | Primary Domain Controller; AD DS, DNS, DHCP scope, IIS, and Hyper-V host |
| `ADC` | Additional Domain Controller; DNS, DHCP failover partner, Hyper-V Replica target, and backup destination |
| Domain client | Joined to `FINAL.LOCAL`; used to access and check domain services |

This table shows the intended role layout. The exact installed-role inventory can be confirmed from Server Manager on each VM.

## Network layout

The PDC, ADC, and domain client are connected to the same VMware Host-Only network.

Host-Only networking allows communication between the host and the attached virtual machines, as well as between VMs on that network. It does not provide Internet access by itself. An additional NAT or bridged connection would be needed for external connectivity, but that is not part of the confirmed lab design.

[Open the network topology diagram](../Architecture/network-topology.mmd)

## Services covered

- **Identity management:** AD DS domain, departmental OUs, user accounts, security groups, and a second Domain Controller.
- **Policy and security:** password policy, account lockout, Remote Desktop, Remote Assistance, and selected Windows restrictions through Group Policy.
- **Network services:** DNS records and Round Robin, plus a DHCP scope, exclusions, lease duration, and failover partner.
- **Web hosting:** IIS installation and a default website.
- **File and print services:** departmental and public shares, access restrictions, file screening, quota configuration, and printer restrictions.
- **Virtualization and recovery:** Hyper-V virtual machine, Hyper-V Replica configuration, and scheduled server backup.

The numbered documents explain each area in more detail.

## How to read the documentation

I have separated the project notes into two types of information:

- **Configured:** settings and tasks included in the lab implementation.
- **Needs verification:** details or test results that were not captured and should be checked on the VMs before being reported as confirmed.

For example, configuring a replication relationship is not the same as proving that replication is healthy. The same applies to DHCP failover and backup recovery. I have kept those distinctions in the relevant documents.

## Details that can be added after another lab review

- VM specifications, Windows Server editions/builds, and resource allocations.
- VMware virtual network adapter name and host-side address.
- Client hostname and current DHCP lease.
- Exact role inventory for each server.
- Confirmation of the device or setting associated with `192.168.1.1`.

---

**Project:** Windows Server 2019 – Enterprise Infrastructure Lab  
**Related documents:** [Active Directory](02-active-directory.md) · [Group Policy and Security](03-group-policy-and-security.md) · [DNS and DHCP](04-dns-and-dhcp.md) · [File Services and Printing](05-file-services-and-printing.md) · [Hyper-V and Backup](06-hyper-v-and-backup.md)
