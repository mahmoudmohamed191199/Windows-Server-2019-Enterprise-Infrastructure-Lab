# Windows Server 2019 – Enterprise Infrastructure Lab

A practical Windows Server 2019 lab I built in VMware Workstation to bring together the core services used to manage a small business network. The project covers Active Directory, Group Policy, DNS, DHCP, file and print services, IIS, Hyper-V, replication, and backup.

I used this lab to practise configuring services, connecting them into one domain environment, and documenting the decisions and checks an administrator would make when maintaining them.

## At a glance

| Component | Configuration |
|---|---|
| Server OS | Windows Server 2019 |
| Virtualization | VMware Workstation |
| Network | Host-Only – `192.168.1.0/24` |
| Domain | `FINAL.LOCAL` |
| Primary Domain Controller | `PDC` – `192.168.1.2/24` |
| Additional Domain Controller | `ADC` – `192.168.1.3` |
| Client | Windows client joined to the domain |

The lab uses a Host-Only network, so the virtual machines can communicate with each other and the host. Internet access is not provided by this network by default. The original lab brief mentioned `192.168.1.1` as a gateway, but I have not confirmed which device, if any, used that address.

## What I built

### Active Directory and Group Policy
- Created the `FINAL.LOCAL` domain and organized users into HR, Sales, Dev, and IT OUs.
- Created departmental user accounts and security groups, then assigned users to the relevant groups.
- Added `ADC` as a second Domain Controller and enabled Active Directory Recycle Bin.
- Used Group Policy to configure password and account-lockout settings, enable Remote Desktop and Remote Assistance, and restrict selected Windows features.

### DNS and DHCP
- Created a DHCP scope from `192.168.1.40` to `192.168.1.230`, excluding `192.168.1.80`–`192.168.1.85`, with a 10-day lease.
- Configured `ADC` as the DHCP failover partner.
- Added two A records for `www.final.local` (`192.168.1.2` and `192.168.1.3`) to practise DNS Round Robin.

### File and print services
- Set up separate shared folders for Dev and HR, with departmental access controls.
- Configured file screening for audio, video, and executable file types.
- Created a public share for domain users and recorded a 2 GB quota requirement.
- Configured printer access for domain users, including black-and-white output and an availability window of 9:00 AM–4:30 PM.

### IIS, Hyper-V, and recovery
- Installed IIS on `PDC` and a Windows Server Core system, and configured a default website.
- Installed the Hyper-V role on `PDC` and created a Windows Server Core virtual machine.
- Configured Hyper-V Replica with `ADC` as the replica target.
- Set up a daily server backup scheduled for 11:00 PM, using `ADC` as the destination.

## Architecture

The diagram below shows the main systems and how the services are arranged.

[View the network topology](Architecture/network-topology.mmd)

## Documentation

| File | What it covers |
|---|---|
| [Infrastructure overview](Documentation/01-infrastructure-overview.md) | Lab design, servers, network, and project scope |
| [Active Directory](Documentation/02-active-directory.md) | Domain structure, OUs, users, groups, and the second DC |
| [Group Policy and security](Documentation/03-group-policy-and-security.md) | Password policy, lockout, remote access, and restrictions |
| [DNS and DHCP](Documentation/04-dns-and-dhcp.md) | Scope configuration, failover partner, DNS records, and checks |
| [File services and printing](Documentation/05-file-services-and-printing.md) | Shares, permissions, file screening, quotas, and printer settings |
| [Hyper-V and backup](Documentation/06-hyper-v-and-backup.md) | VM configuration, Replica, backup schedule, and recovery checks |

## Validation status

The lab configuration is in place, and the documentation includes commands and checklists for reviewing the services. Some implementation details and test results still need to be checked against the running VMs—for example, AD replication health, DHCP failover state, exact file permissions, Hyper-V Replica health, and a successful restore test.

I have kept those items clearly marked instead of claiming that a failover or recovery test passed without checking it. The configuration notes describe what I set up; the validation sections describe what still needs evidence.

## Technologies used

Windows Server 2019 · AD DS · Group Policy · DNS · DHCP · IIS · SMB · NTFS permissions · FSRM · Print Services · Hyper-V · Hyper-V Replica · Windows Server Backup · VMware Workstation
