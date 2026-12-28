# 06 – Hyper-V and Backup

## 1. Overview

This document records the virtualization and backup tasks implemented in the Windows Server 2019 lab. The work covered the Hyper-V role, a Server Core virtual machine, Hyper-V Replica configuration, and a scheduled server backup.

Configuration details that were not retained—such as replica frequency, backup contents, retention, and restore-test results—are listed as items to verify.

## 2. Hyper-V Host and Virtual Machine

The recorded implementation is:

| Component | Recorded configuration |
|---|---|
| Hyper-V host | `PDC` |
| Hyper-V role | Installed |
| Virtual machine | Windows Server Core VM |
| Replica source | `PDC` |
| Replica target | `ADC` |

A Windows Server Core virtual machine was created on the Hyper-V host. The exact VM name, guest OS build, virtual switch, virtual processor count, memory allocation, and virtual disk configuration were not captured.

### Administrative considerations

- Confirm the VM's generation, startup memory, processor allocation, and virtual disk location.
- Confirm the virtual switch type and which lab network it connects to.
- Ensure the host has sufficient CPU, memory, and storage capacity.
- Keep the VM configuration and virtual disks within the backup plan where required.

## 3. Hyper-V Replica

Hyper-V Replica was configured for the hosted virtual machine, with `PDC` recorded as the source and `ADC` as the replica target.

Hyper-V Replica asynchronously copies VM changes to a replica host. It is a replication capability for recovery scenarios; it is not a replacement for independent backups and does not by itself prove that a recovery point is usable.

### Details to verify

- Replica server configuration and authentication method.
- Certificate-based or Kerberos authentication.
- Replica frequency.
- Initial replication completion and current replication health.
- Recovery history configuration.
- Whether planned failover or test failover was performed.
- Whether the replica VM was successfully started and its services checked during a test.

Do not claim a successful failover or disaster-recovery test unless it was actually performed and its result recorded.

## 4. Scheduled Server Backup

A daily server backup was configured with the following recorded schedule and destination:

| Setting | Recorded configuration |
|---|---|
| Source | Main server (`PDC`) |
| Destination | Additional domain controller (`ADC`) |
| Schedule | Daily at 11:00 PM |
| Backup type | Described in the lab notes as a full server backup |

The exact backup utility, selected volumes, system-state inclusion, destination path, retention behavior, and job result were not captured.

### Backup design considerations

- Confirm that the destination has adequate free capacity.
- Confirm that the destination is accessible and available when the scheduled job runs.
- Review backup logs and event records for completion or errors.
- Protect backup data with appropriate access controls.
- Maintain a separate recovery copy where possible; a backup stored only within the same lab environment may share risks with that environment.

## 5. Validation and Inspection

The following commands can help inspect the configuration. Run them with appropriate administrative privileges.

### Inspect Hyper-V virtual machines

```powershell
Get-VM
Get-VM | Format-Table Name, State, Generation, Version
```

### Inspect Hyper-V Replica configuration

```powershell
Get-VMReplication
Get-VMReplication | Format-List *
```

### Inspect Hyper-V host settings

```powershell
Get-VMHost
Get-VMSwitch
```

### Inspect Windows Server Backup status

If the Windows Server Backup feature and PowerShell module are installed:

```powershell
Get-WBJob
Get-WBSummary
```

Command availability and returned information depend on the installed feature and the backup configuration. Use the Windows Server Backup console and event logs as additional sources of evidence.

## 6. Recovery Testing

A configured backup or replica is not sufficient evidence of recoverability. A controlled test should be performed where practical.

Suggested safe validation process:

1. Identify a non-production test VM or a suitable test dataset.
2. Confirm the latest backup or replica recovery point.
3. Perform a test recovery in an isolated environment or use the supported test-failover workflow.
4. Confirm the recovered VM or files are usable.
5. Record the test date, recovery point, steps, result, and any issues.
6. Clean up test resources after confirming the original production/lab workload remains unaffected.

Do not initiate an unplanned failover or restore over the original VM or backup data.

## 7. Validation Checklist

- [ ] Confirm the Hyper-V role is installed on `PDC`.
- [ ] Record the Server Core VM name and configuration.
- [ ] Record the virtual switch and network attachment.
- [ ] Confirm the replica relationship points from `PDC` to `ADC`.
- [ ] Record authentication method and replication frequency.
- [ ] Check the current replication health and last replication time.
- [ ] Confirm the daily backup schedule is set for 11:00 PM.
- [ ] Record the backup tool, destination path, and selected backup items.
- [ ] Review the latest backup job result and relevant event logs.
- [ ] Perform and document a controlled restore or test-failover if possible.

## 8. Key Operational Distinctions

- **Replication** maintains a copy of VM changes on another host; it can also replicate unwanted changes or corruption.
- **Backup** preserves recovery points according to the configured backup policy.
- **Failover** changes the workload to run from a replica; it should be planned and tested.
- **Restore testing** confirms that backup data can actually be recovered.

These capabilities complement each other but are not interchangeable.

## 9. Outstanding Details

- VM name, generation, resources, virtual switch, and disk layout.
- Hyper-V Replica authentication method, frequency, health, and recovery history.
- Whether initial replication completed and whether a test/planned failover succeeded.
- Backup utility, selected volumes/system state, destination path, retention, and latest job status.
- Whether a restore test was completed successfully.

---

**Environment:** Windows Server 2019 · Hyper-V · `PDC` to `ADC`  
**Related documents:** [Infrastructure Overview](01-infrastructure-overview.md) · [File Services and Printing](05-file-services-and-printing.md)
