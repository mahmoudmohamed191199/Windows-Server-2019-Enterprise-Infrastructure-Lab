# Windows Server 2019 – Enterprise Infrastructure Lab

## Project Overview

A hands-on Windows Server 2019 infrastructure lab built with VMware Workstation. The environment simulates core services used in a small enterprise: centralized identity and policy management, DNS and DHCP, file and print services, web hosting, virtualization, replication, and backup.

The lab was completed as a practical system-administration project. This repository documents the configuration details currently available and identifies implementation metadata or test results that still need confirmation.

## Environment

| Item | Recorded configuration |
|---|---|
| Domain | `FINAL.LOCAL` |
| Primary Domain Controller | `PDC` |
| PDC address | `192.168.1.2/24` |
| Additional Domain Controller | `ADC` |
| ADC address | `192.168.1.3` |
| Virtualization platform | VMware Workstation |
| Network mode | Host-Only |
| Network | `192.168.1.0/24` |
| Server OS | Windows Server 2019 |

The original lab brief listed `192.168.1.1` as a default gateway, but its device identity and actual use on this Host-Only network have not been verified. It is not represented as a confirmed router.

## Implemented Scope

### Active Directory
- Created the `FINAL.LOCAL` domain.
- Created departmental Organizational Units for HR, Sales, Dev, and IT.
- Created departmental users and groups and assigned users to the relevant groups.
- Promoted `ADC` as an additional Domain Controller.
- Enabled Active Directory Recycle Bin.

### Group Policy and Account Security
- Configured password policy: 60-day maximum password age, 6-character minimum length, complexity enabled, and password history of 3.
- Configured account lockout after 4 invalid attempts, with a 1-hour lockout duration.
- Enabled Remote Desktop through Group Policy.
- Enabled Remote Assistance and assigned the IT group as helpers.
- Restricted access to external storage, Task Manager, and Control Panel.

### DNS and DHCP
- Configured a DHCP scope from `192.168.1.40` to `192.168.1.230`.
- Excluded `192.168.1.80`–`192.168.1.85`.
- Set a 10-day lease duration.
- Configured `ADC` as the DHCP failover partner.
- Configured DNS Round Robin for `www.final.local` using `192.168.1.2` and `192.168.1.3`.

### Web Services
- Installed IIS on `PDC` and a Windows Server Core system, as recorded in the lab requirements.
- Configured a default IIS website.

### File Services and Printing
- Created departmental shared folders for Dev and HR.
- Configured departmental access to create/edit files while restricting deletion.
- Configured file screening for audio, video, and executable file types.
- Created a public shared folder mapped as a network drive for domain users.
- Recorded a 2 GB user quota for the public share; exact quota implementation remains to be verified.
- Configured black-and-white printing and a printer availability window of 9:00 AM–4:30 PM.

### Virtualization and Recovery
- Installed the Hyper-V role on `PDC`.
- Created a Windows Server Core virtual machine on `PDC`.
- Configured Hyper-V Replica from `PDC` to `ADC` for that VM.
- Configured a daily server backup at 11:00 PM, using `ADC` as the destination.

## Repository Structure

```text
.
├── README.md
├── Architecture/
│   └── network-topology.mmd
├── Documentation/
│   ├── 01-infrastructure-overview.md
│   ├── 02-active-directory.md
│   ├── 03-group-policy-and-security.md
│   ├── 04-dns-and-dhcp.md
│   ├── 05-file-services-and-printing.md
│   └── 06-hyper-v-and-backup.md
└── Screenshots/
    └── README.md
```

## Technologies

- Windows Server 2019
- Active Directory Domain Services (AD DS)
- Group Policy Management
- DNS and DHCP
- Internet Information Services (IIS)
- SMB File Services and NTFS permissions
- File Server Resource Manager (FSRM)
- Print Services
- Hyper-V and Hyper-V Replica
- Windows Server Backup
- VMware Workstation

## Documentation

| Document | Coverage |
|---|---|
| [Infrastructure Overview](Documentation/01-infrastructure-overview.md) | Lab topology, systems, network design, and scope |
| [Active Directory](Documentation/02-active-directory.md) | Domain, OUs, users/groups, additional DC, and AD Recycle Bin |
| [Group Policy and Security](Documentation/03-group-policy-and-security.md) | Password policy, lockout, remote access, restrictions, and validation |
| [DNS and DHCP](Documentation/04-dns-and-dhcp.md) | DHCP scope, exclusions, lease, failover partner, DNS Round Robin |
| [File Services and Printing](Documentation/05-file-services-and-printing.md) | Shares, permissions, file screening, quota, and printer restrictions |
| [Hyper-V and Backup](Documentation/06-hyper-v-and-backup.md) | Hyper-V VM, Replica, scheduled backup, and recovery validation |

## Architecture

The [network topology source](Architecture/network-topology.mmd) is provided as Mermaid flowchart syntax and can be viewed in GitHub-supported Markdown previews or a Mermaid editor.

## Validation and Evidence

The documentation includes practical inspection and validation commands such as `gpresult`, `nslookup`, `ipconfig`, PowerShell administration cmdlets, `Get-VMReplication`, and Windows Server Backup inspection commands.

These commands are provided as procedures, not as claims that every test has passed. Successful replication, failover, backup, and restore outcomes should only be stated after checking the original lab and recording the actual result.

A small number of representative screenshots may be added later. The project is intentionally documented primarily through configuration notes and an architecture diagram rather than a large screenshot collection.

## Items to Verify

- Exact GPO names, links, scopes, and security filtering.
- DHCP failover mode, relationship state, and DHCP options.
- DNS zone details and record TTL.
- Exact file-share paths, share/NTFS ACLs, FSRM settings, and quota type.
- Printer name and exact method used to enforce monochrome printing and availability.
- Hyper-V VM resources, Replica settings, and test-failover outcome.
- Backup tool, included volumes/system state, retention, latest job status, and restore-test result.
- Identity of `192.168.1.1`, if it was configured as a gateway.

## Project Status

**Hands-on lab completed.** Documentation has been expanded based on the recorded lab configuration. Items marked for verification are intentionally left open rather than being filled with assumptions.
