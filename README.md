# RepairAzVMDisk (preview)

[Download the v0.10.2 preview](https://github.com/mvaferreira/RepairAzVMDisk-preview/releases/tag/v0.10.2).
Use a snapshot or test copy of the affected Windows OS disk on an elevated rescue VM:

```powershell
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RepairComponentStore -AutoRepairSource
```

The script tries offline DISM and exact Catalog payload extraction first. If
payloads are still missing, it can download matching Microsoft installation
media for eligible x64 Windows Server 2016, 2019, 2022, and 2025 images. It
exports a disposable WIM, applies signed updates to that copy, and stages only
the exact `WinSxS` components CBS requested. The rescue host needs access to
Microsoft and at least 24 GB of free scratch space; larger images may need more.

To try a known-good source first, add `-RepairSource`. A compatible ISO or WIM
can also serve as the base for the disposable donor:

```powershell
.\Repair-AzVMDisk.ps1 -DiskNumber 3 -RepairComponentStore -AutoRepairSource -RepairSource 'D:\Mounted\Windows'
```

An expired update isn't always recoverable: a later cumulative update is usable
only if its serviced donor contains the exact required component versions.
Standalone `-RepairSource` and `-RepairSystemFile` usage is unchanged.

The no-media workflow was verified on a disposable Server 2019 image. It built
and patched its own donor, recovered both an original Windows payload and a
payload from an expired KB, restored both original SHA-256 hashes, and verified
zero corruption with a fresh DISM scan.

[Stable release](https://github.com/mvaferreira/RepairAzVMDisk/releases/latest)
