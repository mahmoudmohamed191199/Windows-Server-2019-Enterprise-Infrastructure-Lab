# 05 – File Services and Printing

## 1. Overview

This lab implemented shared storage for departmental collaboration and general domain-user access. Access restrictions, file screening, storage quotas, and printer controls were also configured to practice common Windows Server file and print administration tasks.

The exact share paths, share names, drive letter, and complete permission entries were not retained in the project notes. They are marked for verification rather than being invented.

## 2. Departmental File Shares

Separate shared folders were created for the **Dev** and **HR** departments.

The intended access behavior recorded for these folders was:

- Relevant departmental users can create and edit files.
- Users are prevented from deleting files.
- Audio, video, and executable files are blocked from being added to the departmental folders.

### Access-control design

Windows file access over SMB is evaluated using both share permissions and NTFS permissions. The effective access is the most restrictive combination of the two.

For a maintainable deployment, permissions should be assigned to security groups rather than individually to each user wherever possible. The exact groups and ACL entries used in this lab should be copied from the folder Security and Sharing tabs before documenting them as exact implementation details.

### Preventing deletion

A configuration that allows file creation and modification while preventing deletion needs careful NTFS permission design. Delete rights on the file and delete-child rights on the parent folder can affect the result. The actual ACL should be reviewed and tested with a standard domain account; do not assume that removing one visible permission completely prevents every form of deletion.

## 3. File Screening

File screening was configured on the departmental folders to block the addition of:

- Audio files.
- Video files.
- Executable files.

This is consistent with a File Server Resource Manager (FSRM) file-screening use case. The exact screen type (active or passive), file groups, exception list, and notification settings were not captured.

**Operational distinction:** An active screen can block a prohibited file operation, while a passive screen can log or notify without blocking it. Confirm the actual mode in FSRM before describing the behavior more specifically.

## 4. Public Shared Folder

A public shared folder was created and mapped as a network drive for domain users.

The recorded access and storage behavior is:

| Item | Recorded configuration |
|---|---|
| Audience | Domain users |
| Access | Edit files |
| Mapping | Network drive |
| Quota | 2 GB per user (recorded requirement; exact quota implementation to verify) |

The drive letter, UNC path, quota threshold behavior, and whether the quota was implemented as a per-user quota or a folder quota should be confirmed from the original server.

## 5. Printer Configuration

A printer was added for domain users with the following restrictions:

| Setting | Recorded configuration |
|---|---|
| Intended users | Domain users |
| Print output | Black and white |
| Availability window | 9:00 AM–4:30 PM |

The printer name, print server/share name, driver, and exact mechanism used to enforce black-and-white output were not recorded. The availability schedule should be checked in the printer's Advanced properties or the relevant management interface.

## 6. Useful Administrative Checks

### Inspect SMB shares

Run on the file server in PowerShell:

```powershell
Get-SmbShare
Get-SmbShareAccess -Name "<ShareName>"
```

Replace `<ShareName>` with the actual share name.

### Inspect NTFS permissions

```powershell
Get-Acl "D:\Shares\<FolderName>" | Format-List
```

Replace the example path with the actual folder path.

### Inspect FSRM file screens

On a server with the File Server Resource Manager module:

```powershell
Get-FsrmFileScreen
Get-FsrmFileGroup
```

### Inspect FSRM quotas

```powershell
Get-FsrmQuota
```

### Inspect shared printers

```powershell
Get-Printer
Get-Printer | Format-Table Name, ShareName, Shared, DriverName
```

These are inspection commands. Their output should be captured from the lab before adding exact paths, ACLs, quota modes, or printer details to this document.

## 7. Validation Checklist

- [ ] Confirm the Dev and HR share names and UNC paths.
- [ ] Review share permissions for each departmental share.
- [ ] Review NTFS permissions and group assignments.
- [ ] Test create, edit, and delete behavior using a standard user from the relevant department.
- [ ] Test access using a user from a different department.
- [ ] Confirm the file-screening mode and blocked file groups in FSRM.
- [ ] Test a harmless sample file type that should be blocked; do not use real malware or unsafe executables.
- [ ] Confirm the public share's UNC path and mapped drive letter.
- [ ] Confirm whether the 2 GB quota is per-user or folder-based.
- [ ] Confirm printer access, black-and-white behavior, and the configured availability schedule.

## 8. Security and Operations Notes

- Apply least privilege to both share and NTFS permissions.
- Prefer domain security groups for access assignment.
- Avoid broad write access unless it is required.
- Keep file-screening exceptions limited and documented.
- Ensure important shared data is included in a tested backup plan.
- Do not publish real user names, sensitive file names, internal business documents, or personal data in repository screenshots.

## 9. Outstanding Details

Add these only after checking the original environment:

- Departmental share names and UNC paths.
- Exact share and NTFS ACLs.
- FSRM file-screening mode, file groups, and exceptions.
- Public share path and mapped drive letter.
- Exact 2 GB quota implementation and scope.
- Printer name, share name, driver, and enforcement method for monochrome output.

---

**Environment:** Windows Server 2019 · Active Directory domain `FINAL.LOCAL`  
**Related documents:** [Active Directory](02-active-directory.md) · [Group Policy and Security](03-group-policy-and-security.md) · [Hyper-V and Backup](06-hyper-v-and-backup.md)
