---
title: Storage discovery examples
description: Discovery creates configuration items \(CIs\) and CI relationships for physical and logical storage components. Storage can be attached directly to servers or through fibre channel switched fabric.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/itom-visibility/storage-discovery-examples.html
release: brazil
product: ITOM Visibility
classification: itom-visibility
topic_type: reference
last_updated: "2026-12-03"
reading_time_minutes: 3
breadcrumb: [Storage discovery, Data collected by ITOM Visibility, ITOM Visibility reference, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Storage discovery examples

Discovery creates configuration items \(CIs\) and CI relationships for physical and logical storage components. Storage can be attached directly to servers or through fibre channel switched fabric.

## Server to storage mapping

Discovery relates a server to the storage that supplies it. How it does this depends on where the storage is.

-   **Storage on the server**

    Discovery creates CIs for the server's disks, partitions, file systems, host bus adapters \(HBAs\), and fibre channel ports. The server contains its disks, partitions, and file systems, and owns its HBAs and ports. Discovery also relates each file system to the physical disk that holds its data, following any partitions and logical volumes in between.

-   **SAN storage**

    For a fibre channel disk, Discovery looks for the matching export on the storage array. It matches the export by using the disk's LUN and the WWPNs of the server's port and the array's port. For an iSCSI disk, it uses the LUN and the target and initiator iSCSI qualified names \(IQNs\). When Discovery finds the export, it relates the storage volume to the server's disk with the Exports to::Imports from relationship. The volume is the parent. Discovery can only make this match if the storage array was already discovered, so that its exports are in the CMDB.

-   **NAS storage**

    Discovery relates a NAS file system on the server to the file share that provides it on the storage server. The NAS file system is the parent in the Allocated from::Allocated to relationship. To find the file share, the NAS file system needs an IP address and a path.

    Discovery takes the IP address from the mount path when the path uses one. Otherwise, it matches the hostname in the path against the DNS names recorded for discovered storage servers. It doesn't query DNS. Discovery then looks for a file share on that storage server with the same share name or path. The storage server and its file shares must already be discovered.

    With the Windows - Storage pattern, Discovery relates only drives that are mapped by IP address.


## Direct attached storage

In this example of direct attached storage \(DAS\), a SCSI drive with two partitions, `/dev/sda1` and `/dev/sda2`, is attached to a Linux host. The `/dev/sda1` partition is bootable and supports the system software. The `/dev/sda2` partition contains a logical volume configured as a storage pool and mounted to the Linux root file system by Logical Volume Management \(LVM\). The storage pool uses only 1.5GB of the partition, leaving 13GB of storage available for additional logical volumes.

\[Omitted image "LinuxDASExampleDiagram.png"\] Alt text: Direct attached storage DAS example

<table id="table_t5y_fgq_mz"><thead><tr><th>

Configuration item

</th><th>

Description

</th><th>

Tables

</th><th>

Key reference and Relationships

</th></tr></thead><tbody><tr><td rowspan="2">

/dev/sda

</td><td rowspan="2">

SCSI physical storage device

</td><td rowspan="2">

-   \[cmdb\_ci\_disk\]
-   \[cmdb\_ci\_storage\_device\]
-   \[cmdb\_rel\_ci\]

</td><td>

\[cmdb\_rel\_ci\]-   **Provides**: /dev/sda
-   **Provided by:**/dev/sda1

</td></tr><tr><td>

\[cmdb\_rel\_ci\]-   **Provides**: /dev/sda
-   **Provided by:**/dev/mapper/lvm-root-333-0

</td></tr><tr><td rowspan="2">

/dev/sda1

</td><td rowspan="2">

Partition 1 on the SCSI storage device

</td><td rowspan="2">

-   \[cmdb\_ci\_disk\_partition\]
-   \[cmdb\_ci\_storage\_volume\]
-   \[cmdb\_ci\_file\_system\]
-   \[cmdb\_rel\_ci\]

</td><td>

\[cmdb\_ci\_file\_system\]-   **Mount point**: /boot
-   **File system**: Ext4

</td></tr><tr><td>

\[cmdb\_rel\_ci\]-   **Provides**: /dev/sda
-   **Provided by:**/dev/sda1

</td></tr><tr><td>

/dev/sda2

</td><td>

Partition 2 on the SCSI storage device

</td><td>

-   \[cmdb\_ci\_disk\_partition\]
-   \[cmdb\_ci\_lvm\_pool\_member\]

</td><td>

\[cmdb\_ci\_lvm\_pool\_member\]-   **Pool**: /dev/mapper/lvm-root-333-0
-   **Storage**: /dev/sda2

</td></tr><tr><td rowspan="3">

/dev/mapper/lvm-root-333-0

</td><td rowspan="3">

Linux logical volume, mapped with LVM to a physical disk storage partition.

</td><td rowspan="3">

-   \[cmdb\_ci\_storage\_device\]
-   \[cmdb\_ci\_storage\_volume\]
-   \[cmdb\_ci\_file\_system\]
-   \[cmdb\_ci\_storage\_pool\]
-   \[cmdb\_ci\_storage\_pool\_member\]
-   \[cmdb\_ci\_lvm\_pool\]
-   \[cmdb\_ci\_lvm\_pool\_member\]\[cmdb\_rel\_ci\]

</td><td>

\[cmdb\_ci\_file\_system\]-   **Mount point**: /
-   **File system**: Ext4

</td></tr><tr><td>

\[cmdb\_rel\_ci\]-   **Provides**: /dev/sda
-   **Provided by:**/dev/mapper/lvm-root-333-0

</td></tr><tr><td>

\[cmdb\_ci\_lvm\_pool\_member\]-   **Pool**: /dev/mapper/lvm-root-333-0
-   **Storage**: /dev/sda2

</td></tr></tbody>
</table>## Multipath fibre channel storage

In this example of a fibre channel storage area network \(SAN\), two physical storage devices, `mpatha` and `mpathb`, are attached to a Linux host through fibre switches. The fibre switches provide failover capabilities. The `mpatha` drive contains two partitions, `mpatha1` and `mpatha2`. The first partition is mounted directly to `/boot` on the Linux host. Three logical volumes are mapped to the `mpatha2` partition and to the physical device `mpathb`. The logical volumes are mounted as Ext4 file systems in folders on the Linux root structure. This example shows the CIs that Discovery manages for each component and the mounting points for the logical volumes on the Linux host.

\[Omitted image "MultipathFibreSANDiagram.png"\] Alt text: Multipath fibre channel storage example

## Switched fibre fabric details

Discovery creates CIs for the logical sub-components in NAS and SAN environments, such as fibre channel disks and pool components. Discovery also creates CIs for host bus adapters \(HBA\) and physical block storage. In multipath environments, Discovery creates CI relationships within the switched fibre fabrics that connects the Linux host to the physical storage devices. In this diagram, the fibre fabrics have redundant paths that the SAN environment can use for failover if connections fail.

\[Omitted image "MultipathFibreFabricDiagram.png"\] Alt text: Fibre fabric redundant paths

**Parent Topic:**[Storage discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/itom-visibility/c_Storage.md)

