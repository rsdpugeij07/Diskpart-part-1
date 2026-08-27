# Diskpart-part-1

## Description

DiskPart is a Windows command-line utility used to manage disks, partitions, volumes, and storage devices. It allows users to view, create, delete, format, and configure partitions and drives. DiskPart is commonly used for advanced disk-management tasks and should be used carefully because some commands can permanently erase data.

## Common DiskPart Commands

* `list disk` — Displays all available disks.
* `select disk` — Selects a specific disk for management.
* `list partition` — Displays partitions on the selected disk.
* `select partition` — Selects a specific partition.
* `create partition primary` — Creates a new primary partition.
* `delete partition` — Deletes the selected partition.
* `format fs=ntfs quick` — Quickly formats a partition using the NTFS file system.
* `assign` — Assigns a drive letter to a selected volume.
* `clean` — Removes partition information from the selected disk.

## Basic DiskPart Process

1. Open Command Prompt or Windows Terminal as an administrator.
2. Type `diskpart` and press Enter.
3. Use `list disk` to identify the available disks.
4. Select the required disk with `select disk [number]`.
5. Use additional commands to create, delete, format, or manage partitions.

**Warning:** DiskPart commands can permanently erase data. Always confirm that the correct disk is selected before using destructive commands such as `clean` or `delete`.
