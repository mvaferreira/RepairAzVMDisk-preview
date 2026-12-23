# RepairAzVMDisk (preview)

[Download the v0.10.1 preview](https://github.com/mvaferreira/RepairAzVMDisk-preview/releases/tag/v0.10.1).
Use a snapshot or test copy of the affected Windows OS disk on an elevated rescue VM:

```powershell
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RepairComponentStore -AutoRepairSource
```

The script runs offline DISM repair first. If CBS reports missing source files,
the script maps the unrepaired payload versions to updates and stages exact matches
from Microsoft-signed packages in the `WinSxS` component layout. Catalog sourcing
requires network access and enough scratch space for the updates.

To give DISM a matching serviced image or mounted Windows folder to try first,
combine it with automatic sourcing:

```powershell
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RepairComponentStore -AutoRepairSource -RepairSource 'D:\Mounted\Windows'
```

Not every payload is available in an update package. This preview was verified
on a disposable Server 2016 image using a matching source; a fresh scan found
zero corruption and the repaired file matched its original hash. Catalog-only
recovery was not verified end to end. Standalone `-RepairSource` and
`-RepairSystemFile` usage is unchanged.

[Stable release](https://github.com/mvaferreira/RepairAzVMDisk/releases/latest)
