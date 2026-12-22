---
title: Oracle Database and WebLogic Server licensing in soft-partitioned environments
description: The Software Asset Management application supports Oracle Database and WebLogic Server licensing rules in soft-partitioned environments, such as VMware and Nutanix virtualization technology.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/oracle-licensing-soft-partitioned-environments.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Oracle licensing in partitioned environments, Software Asset Management publisher pack for Oracle, Supported software publisher licenses, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Oracle Database and WebLogic Server licensing in soft-partitioned environments

The Software Asset Management application supports Oracle Database and WebLogic Server licensing rules in soft-partitioned environments, such as VMware and Nutanix virtualization technology.

Soft partitioning enables you to segment the operating system \(OS\) of the environment into different OS types and OS versions by using OS resource managers. OS resource managers limit the number of processors that each Oracle database or WebLogic server can run on by creating segments in which CPU resources are allocated to applications within the same OS. For more information about Oracle licensing and soft partitioning, refer to the [Oracle Help Center](https://docs.oracle.com/en/).

When you install or run an Oracle Database or WebLogic Server in soft-partitioned environments, you can license it using either the Named User Plus or Per Processor license metric. In addition, the WebLogic Server licensing support covers the entire WebLogic product family that includes the Standard, Enterprise, and Suite editions. For more information, refer to this knowledge base article [KB2630167](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2630167).

## VMware vSphere

VMware vSphere is a virtualization platform through which you can install and run Oracle databases or WebLogic servers on virtual machines \(VMs\). To run an Oracle database or WebLogic server on a VM, you must license all processors on the underlying physical ESXi host that is running your VM. If your physical ESXi host is running multiple VMs simultaneously, you must still license all processors on the host regardless of how many VMs are running the Database or WebLogic server.

Oracle licensing on VMware vSphere is based on the VMware vMotion capability that is associated with each vSphere version. VMware vMotion is the VMware vSphere technology that enables VMs to migrate from one physical ESXi host to another without service interruptions.

The Oracle publisher pack supports the following Oracle licensing models on VMware vSphere:

|VMware vSphere version|VMware vMotion capability|Licensing model|
|----------------------|-------------------------|---------------|
|VMware vSphere ESXi 5.0 and earlier|VMs can migrate to any physical ESXi host within the same shared storage under the same datacenter.|You must license the processors on all physical ESXi hosts within the same shared storage under the same datacenter.|
|VMware vSphere ESXi 5.1-5.5|VMs can migrate to any physical ESXi host within the same VMware vCenter Server instance.|You must license the processors on all physical ESXi hosts within the same VMware vCenter Server instance.|
|VMware vCenter Server 6.0 and later|VMs can migrate to physical ESXi hosts within any VMware vCenter Server instance across your network. Migration is supported only on physical hosts that run VMware vSphere ESXi 5.1 or later on VMware vCenter Server 6.0 and later instances.|You must license the processors on all physical hosts that run VMware vSphere ESXi 5.1 or later within all VMware vCenter Server 6.0 and later instances across your network.|

**Important:** If you enable the **Use host affinity for reconciling licenses for Oracle databases and WebLogic servers on VMware at the vCenter\(s\) aggregation level** option in your [Software Asset Management properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/sam-properties.md), the Software Asset Management application honors all VM-Host affinity rules when reconciling Oracle licenses within your VMware vCenter Server instances. In this scenario, licensing is based on the sum of all physical ESXi hosts that the VMs can reside on, as specified in your VM-Host affinity rules.

\[Omitted image "mmasset0021812-oracle-vmware-licensing.svg"\] Alt text: Oracle database licensing on VMware vSphere.

For more information about Oracle licensing on VMware, see [Understanding Oracle Certification, Support and Licensing for VMware Environments](https://www.vmware.com/content/dam/digitalmarketing/vmware/en/pdf/whitepaper/solutions/oracle/understanding_oracle_certification_support_licensing_vmware_environments-white-paper.pdf).

## Nutanix Acropolis Hypervisor \(AHV\)

The AHV is a virtualization platform from Nutanix using which you can install and run Oracle databases and WebLogic servers on Nutanix VMs. According to Oracle’s Server Partitioning Policy, only specific technologies, possibly with certain modified configuration constraints, are considered hard partitioning. Nutanix isn’t included in Oracle’s list of approved hard partitioning technologies. Therefore, to run an Oracle Database on a Nutanix VM, you must license all physical cores on the AHV host running the VM with Oracle Database.

Additionally, if the physical host is part of a Nutanix Cluster, you must license all the physical cores in that cluster. The Oracle publisher pack supports licensing at both the cluster level and the host level, provided there’s no Nutanix cluster.

In the following example, the license consumption for deploying a database on Virtual Machine VM1 is calculated at the cluster level. This calculation implies that all physical cores across all hosts in Cluster1 are counted for licensing.

\[Omitted image "mmasset0021813-nutanix-oracle-virtualization.svg"\] Alt text: Example for showing Oracle licensing at cluster level with cluster, AHV, and VMs

**Parent Topic:**[Oracle Database and WebLogic Server licensing in partitioned environments](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/oracle-licensing-partitioned-environments.md)

