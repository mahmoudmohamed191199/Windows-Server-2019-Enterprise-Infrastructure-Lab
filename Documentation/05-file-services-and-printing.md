# 05 – File Services and Printing

## What I set up

I created shared folders for the Dev and HR departments, along with a public share for domain users. I also configured file screening, a storage quota requirement, and restrictions for a shared printer.

This part of the lab was useful for practising a common file-server task: giving people access to the folders they need without making every share open to everyone.

Some implementation details, such as the final UNC paths and exact ACL entries, were not retained in my notes. I have left those details for verification rather than filling them in with examples that might not match the actual server.

## Departmental shares

I created separate shared folders for **Dev** and **HR**.

The recorded access behavior was:
- Department users can create and edit files in their relevant share.
- Users are restricted from deleting files.
- Audio, video, and executable file types are blocked from the departmental folders.

### Share and NTFS permissions

Windows evaluates access through both SMB share permissions and NTFS permissions. The effective access is limited by the combination of the two.

For a maintainable setup, I would assign permissions to departmental security groups rather than adding individual users one by one. The exact group names and ACL entries should be copied from the Security and Sharing tabs on the original folders.

The delete restriction needs particular care. NTFS permissions such as **Delete** on a file and **Delete subfolders and files** on its parent folder can affect the outcome. I would verify the actual ACL and test it with a standard domain account before claiming that deletion is fully blocked.

## File screening

I configured file screening on the departmental folders for these file categories:

- Audio
- Video
- Executable

This was implemented as an FSRM file-screening task. The exact file groups, screen mode, exceptions, and notification settings were not captured.

An active screen can block a file operation, while a passive screen can log or notify without blocking it. The screen mode should be checked in File Server Resource Manager before describing the behavior as enforced.

## Public share

I created a public shared folder for domain users and mapped it as a network drive.

| Item | Recorded setup |
|---|---|
| Intended users | Domain users |
| Access | Edit files |
| Access method | Mapped network drive |
| Quota | 2 GB per user (recorded requirement; implementation to confirm) |

I still need to confirm the share's UNC path, mapped drive letter, and whether the 2 GB limit was configured as a per-user quota or a folder quota.

## Printer settings

I configured a printer for domain users with the following recorded settings:

| Setting | Recorded configuration |
|---|---|
| Intended users | Domain users |
| Print output | Black and white |
| Availability | 9:00 AM–4:30 PM |

The printer name, share name, driver, and exact method used to enforce monochrome printing were not retained. The availability window should be checked in the printer's Advanced properties or the relevant print-management interface.

## Commands to inspect the server

Run these on the file or print server with suitable permissions.

**List SMB shares**
```powershell
Get-SmbShare
Get-SmbShareAccess -Name "<ShareName>"
```

Replace `<ShareName>` with the actual share name.

**Review NTFS permissions**
```powershell
Get-Acl "D:\Shares\<FolderName>" | Format-List
```

Replace the example path with the real folder path.

**List FSRM file screens and file groups**
```powershell
Get-FsrmFileScreen
Get-FsrmFileGroup
```

**Review quotas**
```powershell
Get-FsrmQuota
```

**List installed printers**
```powershell
Get-Printer
Get-Printer | Format-Table Name, ShareName, Shared, DriverName
```

These commands are for inspection. Their output should be checked before adding exact paths, permissions, quota scope, or printer details to this document.

## Validation checklist

- [ ] Record the Dev and HR share names and UNC paths.
- [ ] Review the SMB share permissions.
- [ ] Review NTFS ACLs and group assignments.
- [ ] Test create and edit access with the correct departmental account.
- [ ] Test deletion behavior with a standard user.
- [ ] Test that a user from another department cannot access restricted content.
- [ ] Confirm the FSRM screen mode and blocked file groups.
- [ ] Test with a harmless sample file; do not use malware or unsafe executables.
- [ ] Record the public share path and mapped drive letter.
- [ ] Confirm whether the 2 GB quota is per-user or folder-based.
- [ ] Confirm printer access, monochrome output, and the availability schedule.

## Administration notes

- Use security groups to keep access management consistent.
- Review share and NTFS permissions together; checking only one can give an incomplete picture.
- Test permissions with a normal domain account, not an administrator account.
- Keep file-screening exceptions limited and documented.
- Include shared data in the backup plan and verify that it can be restored.
- Do not publish real user details or internal business files in screenshots.

## Details still to confirm

- Dev and HR share names and UNC paths.
- Exact SMB and NTFS permissions.
- FSRM screen mode, file groups, and exceptions.
- Public share path and mapped drive letter.
- Scope and type of the 2 GB quota.
- Printer name, share, driver, and monochrome enforcement method.

---

**Environment:** Windows Server 2019 · `FINAL.LOCAL`  
**Related documentation:** [Active Directory](02-active-directory.md) · [Group Policy and Security](03-group-policy-and-security.md) · [Hyper-V and Backup](06-hyper-v-and-backup.md)
