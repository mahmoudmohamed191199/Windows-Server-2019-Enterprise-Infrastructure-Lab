# Windows Server 2019 – Enterprise Infrastructure Lab

## Project overview
A hands-on Windows Server infrastructure lab built with VMware Workstation. The project simulates a small enterprise environment and covers centralized identity and access management, network services, file services, virtualization, and backup.

> **Documentation note:** This repository records the lab requirements and the implementation details currently confirmed. Any value marked **To verify** should be checked against the original VM configuration before being treated as a final configuration fact.

## Environment

| Item | Configuration |
|---|---|
| Domain | `FINAL.LOCAL` |
| Primary Domain Controller | `PDC` |
| PDC address | `192.168.1.2/24` |
| Additional Domain Controller | `ADC` |
| ADC address | `192.168.1.3` |
| Network type | VMware Workstation Host-Only |
| Network | `192.168.1.0/24` |
| Default gateway in lab brief | `192.168.1.1` (**device identity to verify**) |
| Server platform | Windows Server (version used in the lab: 2019) |

## Implemented scope

### Active Directory
- Created the `FINAL.LOCAL` domain on `PDC`.
- Created departmental Organizational Units: HR, Sales, Dev, and IT.
- Created departmental users and separate groups, then added users to their relevant groups.
- Promoted `ADC` as an additional Domain Controller.
- Enabled Active Directory Recycle Bin.

### Group Policy and account security
- Configured password policy: 60-day maximum password age, minimum length of 6 characters, complexity enabled, and password history of 3.
- Configured account lockout after 4 invalid attempts, with a 1-hour lockout duration.
- Enabled Remote Desktop for domain computers through Group Policy.
- Allowed Remote Assistance and assigned the IT group as helpers.
- Restricted access to external storage, Task Manager, and Control Panel.

### DNS and DHCP
- Configured a DHCP scope from `192.168.1.40` to `192.168.1.230`.
- Excluded `192.168.1.80`–`192.168.1.85`.
- Set a 10-day DHCP lease duration.
- Configured DHCP failover on the additional server.
- Configured DNS Round Robin for `www.final.local` using `192.168.1.2` and `192.168.1.3`.

### Web services
- Installed IIS on `PDC` and Windows Server Core.
- Configured the default IIS page.

### File services and permissions
- Created departmental shared folders for Dev and HR.
- Allowed the relevant users to create and edit files, while preventing deletion.
- Configured file screening to prevent audio, video, and executable files from being added to those folders.
- Created a public mapped network drive for domain users with edit access.
- Applied a maximum 2 GB quota for users on the public share.

### Printing
- Added a printer for domain users.
- Configured black-and-white printing.
- Restricted printer availability to 9:00 AM–4:30 PM.

### Virtualization and recovery
- Installed the Hyper-V role on `PDC`.
- Created a Server Core virtual machine on `PDC`.
- Configured Hyper-V Replica from `PDC` to `ADC` for that VM.
- Configured a daily full server backup at 11:00 PM, with `ADC` as the backup destination.

## Repository structure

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
- Group Policy
- DNS and DHCP
- Internet Information Services (IIS)
- File shares and file screening
- Hyper-V and Hyper-V Replica
- Windows Server Backup
- VMware Workstation

## Evidence and validation
The project is documented primarily through configuration notes and an infrastructure diagram. A small number of screenshots can be added later if needed; screenshots are not required for every task.

## Important details to verify
- The device using `192.168.1.1` as the default gateway (if any) on the Host-Only network.
- Exact Windows Server editions/builds and VM resource allocations.
- Exact DHCP failover mode and partner configuration.
- Exact file-share paths, share permissions, and NTFS permissions.
- Exact backup settings and whether the backup completed successfully.
- Exact IIS installation target(s) and DNS record configuration.

## Project status
**Completed hands-on lab; documentation prepared from the project brief and details confirmed so far.**
