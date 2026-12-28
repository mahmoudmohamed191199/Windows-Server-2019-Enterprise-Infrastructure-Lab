# 05 – File Services and Printing

## Departmental shares
Shared folders were created for Dev and HR. The intended access behavior was:
- Relevant department users can create and edit files.
- Users cannot delete files.
- Audio, video, and executable files are blocked from being added to the departmental folders.

## Public share
A public shared folder was mapped as a network drive for domain users:
- Domain users can edit files.
- A maximum 2 GB quota was configured for users.

## Printer
A printer was added for domain users with the following restrictions:
- Black-and-white printing only.
- Availability window: 9:00 AM to 4:30 PM.

## To verify / add later
Document the share paths, drive letter, quota type (per-user or folder quota), file-screening method, printer name, and the exact share/NTFS permissions.
