# 06 – Hyper-V and Backup

## Hyper-V
- Hyper-V role installed on `PDC`.
- A Windows Server Core virtual machine was created on `PDC`.
- Hyper-V Replica was configured from `PDC` to `ADC` for that VM.

## Backup
A daily full server backup was configured:
- Schedule: 11:00 PM.
- Source: main server (`PDC`).
- Destination: additional domain controller (`ADC`).

## To verify / add later
- VM name, virtual switch, virtual disk details, and replica frequency.
- Whether the replica initial replication and planned failover tests completed successfully.
- Backup tool/settings, included volumes/system state, retention behavior, and a successful restore test.
