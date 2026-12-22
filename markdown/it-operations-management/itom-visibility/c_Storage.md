---
title: Storage discovery
description: Discovery collects information on Direct Attached Storage \(DAS\), Storage Area Networks \(SAN\), and Network Attached Storage \(NAS\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/itom-visibility/c\_Storage.html
release: australia
product: ITOM Visibility
classification: itom-visibility
topic_type: concept
last_updated: "2026-12-03"
reading_time_minutes: 6
breadcrumb: [Data collected by ITOM Visibility, ITOM Visibility reference, ITOM Visibility, IT Operations Management]
---

# Storage discovery

Discovery collects information on Direct Attached Storage \(DAS\), Storage Area Networks \(SAN\), and Network Attached Storage \(NAS\).

Storage can be located on specialized devices, such as Storage Arrays, Fibre Channel Switches, iSCSI disks, or on host operating systems, including Windows, Linux, and Solaris.

Discovery finds and maps dependencies for the following types of storage:

-   Direct-attached storage \(DAS\), network-attached storage \(NAS\), or storage area network \(SAN\).
-   NAS or SAN storage that is discovered via a Storage Management Initiative Specification \(SMI-S\) and Common Information Model \(CIM\).
-   Virtual storage for VMware ESX servers and Linux Kernel-based Virtual Machines \(KVM\). Discovery maps this storage to the underlying physical storage.

For storage devices that don't support SMI-S/CIM and aren't covered by an existing Discovery pattern, you can use Pattern Designer to create a custom infrastructure pattern. The pattern collects device information and populates configuration items \(CIs\) in the CMDB using REST APIs or CLI commands over SSH, depending on the device's supported interfaces.

For more information, see [Create or customize patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/t_CreatePatternPatDef.md). For REST-based discovery, see [Run discovery through an HTTP or HTTPS REST call](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/run-http-discovery.md).

Discovery of storage via a host reconciles data and creates relationships between the host's file systems and associated local storage devices. The local storage devices represent the storage available to the host, whether it's directly attached or provided by Fibre Channel or iSCSI. This reconciliation assumes that the storage server has been discovered first.

**Note:** Tape storage drivers aren't discovered.

Discovery collects and creates CIs in the CMDB for the following information:

-   File systems \(local and NAS\).
-   Disks \(both SAN disks and DAS drives\).
-   Fibre Channel \(FC\) HBAs and ports.
-   Linux Volume Manager \(LVM\) volumes. LVM volume data resides in the Storage Pool \[cmdb\_ci\_storage\_pool\] table.
-   [Veritas Volume Manager](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/r_DataCollDiscoVVMLinux.md) disks, subdisks, disk groups, plexes, and volumes.

**Note:** For details about the discovery of direct attached or multipath block storage provisioned on a Linux host, see [KB0622583](https://support.servicenow.com/kb_view.do?sysparm_article=KB0622583).

## Probes, sensors, and patterns

Discovery uses the following patterns and probes to discover storage.

<table id="table_pp_storage"><thead><tr><th>

Storage

</th><th>

Pattern

</th><th>

Probe

</th></tr></thead><tbody><tr><td>

Storage attached to KVM virtual machines.

</td><td>

None

</td><td>

KVM - Storage Pools

</td></tr><tr><td>

Storage attached to systems running the Linux operating system.

</td><td>

Linux - Storage

</td><td>

Linux - Storage

</td></tr><tr><td>

Storage attached to systems running the Solaris operating system.

</td><td>

Solaris - Storage

</td><td>

Solaris - Storage

</td></tr><tr><td>

Storage attached to systems running Windows.

</td><td>

Windows - Storage

</td><td>

-   Windows - Storage 2008, for Windows 2008:
    -   Windows - Storage 2008 - PS, using PowerShell
    -   Windows - Storage 2008 - WMI, using WMI Runner
-   Windows - Storage 2012, for Windows starting with 2012:
    -   Windows - Storage 2012 - PS, using PowerShell
    -   Windows - Storage 2012 - WMI, using WMI Runner

</td></tr><tr><td>

Information about ESX servers, and relationships from datastores to underlying disks.

</td><td>

None

</td><td>

VMWare - vCenter ESX Hosts Storage

</td></tr><tr><td>

NetApp 7-Mode servers.

</td><td>

NetApp Storage 7-Mode

</td><td>

SMI-S probes and sensors

</td></tr><tr><td>

NetApp Cluster-Mode servers.

</td><td>

-   NetApp Storage Cluster-Mode
-   NetApp Storage Cluster-Mode - HTTP

</td><td>

SMI-S probes and sensors

</td></tr></tbody>
</table>For more information about NetApp storage discovery, see [NetApp Server and Cluster](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/netapp-discovery.md).

**Note:** For information on Probe to Pattern migration see the knowledge article [KB0694477](https://support.servicenow.com/kb_view.do?sysparm_article=KB0694477).

## Requirements

-   **Windows**
    -   Supports the following configurations:
        -   Windows Server 2012, DAS or NAS with Fibre Channel \(FC\) or Internet Small Computer System Interface \(iSCSI\).
        -   Windows Server 2008, DAS or NAS with FC or iSCSI.
    -   Install the `fcinfo.exe` tool on Windows 2008 and 2012 servers that attach to storage via FC.
    -   Install Windows Management Instrumentation \(WMI\).
    -   Enable Powershell on the MID Server host server.
    -   Provide the instance with the necessary credentials to the host server.
    -   Put the MID Server and the target machine in the same domain or add the target machine to the trusted host list on the MID Server machine.
    -   Optionally, install [Windows Remote Management \(WinRM\)](https://msdn.microsoft.com/en-us/library/aa384372%28v=vs.85%29.aspx) on the host server to discover Fibre Channel information. WinRM is on by default for Windows 2012 and Windows 2016 machines, but not for Windows 2008.
-   **Linux**
    -   Supports the following configurations:
        -   Solaris, DAS, NAS, or SAN with iSCSI
        -   CentOS, DAS, NAS, or SAN with FC or iSCSI
        -   Ubuntu Server, DAS, NAS, or SAN with iSCSI
    -   Provide the device with SSH credentials that have root or sudo access.
    -   Provide the MID Server with the necessary credentials to the host server.

## Relationships

Discovery creates the following relationships for storage CIs. The relationships depend on the operating system of the host. For information about how Discovery relates a server to its storage, see Server to storage mapping in Storage discovery examples.

-   **Linux**

    For a Fibre Channel disk or an iSCSI disk, the relationship applies when the file system is on a partition of that disk.

    |Parent Component|Relationship|Child Component|
    |----------------|------------|---------------|
    |Disk \[cmdb\_ci\_disk\]|Provides::Provided by|File System \[cmdb\_ci\_file\_system\]|
    |Disk Partition \[cmdb\_ci\_disk\_partition\]|Provides::Provided by|File System \[cmdb\_ci\_file\_system\]|
    |Storage Device \[cmdb\_ci\_storage\_device\]|Provides::Provided by|File System \[cmdb\_ci\_file\_system\]|
    |Fibre Channel Disk \[cmdb\_ci\_fc\_disk\]|Provides::Provided by|File System \[cmdb\_ci\_file\_system\]|
    |iSCSI Disk \[cmdb\_ci\_iscsi\_disk\]|Provides::Provided by|File System \[cmdb\_ci\_file\_system\]|

-   **Solaris**

    A file system is related to the partition or the ZFS storage pool that provides it.

    |Parent Component|Relationship|Child Component|
    |----------------|------------|---------------|
    |File System \[cmdb\_ci\_file\_system\]|Provided By::Provides|Disk Partition \[cmdb\_ci\_disk\_partition\]|
    |File System \[cmdb\_ci\_file\_system\]|Provided By::Provides|Storage Pool \[cmdb\_ci\_storage\_pool\]|

-   **Windows**

    A file system is related to the disk and the partition that provide it.

    |Parent Component|Relationship|Child Component|
    |----------------|------------|---------------|
    |File System \[cmdb\_ci\_file\_system\]|Provides::Provided by|Disk \[cmdb\_ci\_disk\]|
    |File System \[cmdb\_ci\_file\_system\]|Provides::Provided by|Fibre Channel Disk \[cmdb\_ci\_fc\_disk\]|
    |File System \[cmdb\_ci\_file\_system\]|Provides::Provided by|iSCSI Disk \[cmdb\_ci\_iscsi\_disk\]|
    |File System \[cmdb\_ci\_file\_system\]|Provides::Provided by|Storage Device \[cmdb\_ci\_storage\_device\]|
    |File System \[cmdb\_ci\_file\_system\]|Provided By::Provides|Disk Partition \[cmdb\_ci\_disk\_partition\]|


-   **[Configure discovery of hosts with attached storage](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/configure-discovery-of-hosts-with-attached-storage.md)**  
Discovery can find information about UNIX, Linux, and Windows hosts with attached storage.
-   **[Discovery data collected for storage via a host](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/r_DataCollDiscoStorageViaHost.md)**  
Discovery gathers information about storage units that connect to Linux, Solaris, and Windows hosts via a local I/O port or Host Bus Adapter \(HBA\).
-   **[Storage discovery via SMI-S and CIM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/r_DataCollDiscoStorageviaSMISCIM.md)**  
Discovery can explore storage devices that contain a Storage Management Initiative Specification \(SMI-S\) provider that is a specialized Common Information Model \(CIM\) server.
-   **[Data collected for Veritas Volume Manager on Linux](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/r_DataCollDiscoVVMLinux.md)**  
Discovery collects disk and volume information for Veritas Volume Manager \(VxVM\) on Linux hosts and maps file systems mounted on Veritas volumes to the upstream storage provider.
-   **[NetApp Server and Cluster discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/netapp-discovery.md)**  
Discovery and Service Mapping find NetApp servers and clusters using patterns. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.
-   **[Manage large storage payloads in Linux and Solaris](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/manage-lg-payloads-linux-solaris.md)**  
Large payloads for Linux and Solaris direct attached storage can cause out of memory errors if not configured to serialize the processing of the payload.
-   **[Storage discovery examples](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/storage-discovery-examples.md)**  
Discovery creates configuration items \(CIs\) and CI relationships for physical and logical storage components. Storage can be attached directly to servers or through fibre channel switched fabric.

**Parent Topic:**[Data collected by ITOM Visibility](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/data-collected-by-itom-visibility.md)

