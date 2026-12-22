---
title: vCPU sampling for IBM sub-capacity licensing
description: The IBM License Compliance for Software Asset Management application samples the vCPU data of your virtual machines \(VMs\) and logical partitions \(LPARs\) every 30 minutes. It does this for VMware vSphere, IBM LPAR, Nutanix AHV, and public cloud environments. These samples feed the daily peak and high-water mark calculations for IBM sub-capacity licensing.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/software-asset-management/ibm-vcpu-sampling.html
release: australia
product: Software Asset Management
classification: software-asset-management
topic_type: concept
last_updated: "2026-11-25"
reading_time_minutes: 6
breadcrumb: [CVA integrations, Software Asset Management publisher pack for IBM, Supported software publisher licenses, Software Asset Management, IT Asset Management, Asset Management]
---

# vCPU sampling for IBM sub-capacity licensing

The IBM License Compliance for Software Asset Management application samples the vCPU data of your virtual machines \(VMs\) and logical partitions \(LPARs\) every 30 minutes. It does this for VMware vSphere, IBM LPAR, Nutanix AHV,and public cloud environments. These samples feed the daily peak and high-water mark calculations for IBM sub-capacity licensing.

The **SAM - Populate vCores** scheduled job runs every 30 minutes. It runs only when the Use ServiceNow Software Asset Management and Discovery for IBM license compliance \[com.snc.samp.ibm.use\_samp\_ibm\_licensing\] property is set to true. Each run splits the work into one task per environment type and runs the tasks in parallel. An environment type is skipped if it has nothing to sample.

-   VMware vCenter Servers, ESX servers, IBM Hardware Management Consoles \(HMCs\), and AIX servers: The job samples only the VMs and LPARs that belong to a virtual machine manager \(VMM\) that you added under **Devices to scan**. For the steps to add a VMM, see [Specify virtual machine managers for IBM licenses](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/specify-vm-managers-anglepoint-integration.md).
-   Nutanix AHV: You don't add a VMM. The job automatically samples the VMs that run IBM software.
-   Public cloud \(Amazon Web Services, Microsoft Azure, and Google Cloud Platform \(GCP\)\): You don't add a VMM. The job automatically samples the VMs that run IBM software.

Each sample records the vCPU count and placement of the VM or LPAR at that point in time. It also flags whether any value changed since the previous sample. All foursampling tables use table rotation to manage their size:

-   VMware Virtual Machine vCore \[ibm\_vm\_vcore\]
-   HMC Virtual Machine vCore \[ibm\_vm\_hmc\_vcore\]
-   Nutanix vCore \[ibm\_nutanix\_vcore\]
-   Public Cloud vCore \[ibm\_public\_cloud\_vcore\]

## Sampling for VMware vCenter Servers and ESX servers

For VMware environments, the scheduled job reads the VMs, ESX servers, clusters, and datacenters from the Configuration Management Database \(CMDB\). It writes one record per active VM to the VMware Virtual Machine vCore \[ibm\_vm\_vcore\] table. Each record includes:

-   The number of vCPUs in the VM
-   The number of CPUs and CPU cores in the host
-   The VM state
-   References to the ESX server, cluster, and datacenter

Because this data comes from the CMDB, sampling is only as current as your vCenter discovery data. Event-based vCenter discovery keeps the CMDB up to date when VMs are reconfigured, created, removed, or migrated, and when hosts, clusters, or datacenters change.

## Sampling for IBM HMCs and AIX servers

For IBM LPAR infrastructures, the scheduled job triggers probes and writes the results to the HMC Virtual Machine vCore \[ibm\_vm\_hmc\_vcore\] table:

-   The **IBM VM vCore HMC** probe runs on each HMC that you added. It retrieves the AIX servers that the HMC manages.
-   If you added the **All AIX Servers** type, the **IBM VM vCore AIX** probe runs on each active AIX server that has an IP address. It collects processor details such as virtual processors, entitled capacity, and active CPUs in the shared pool. It also records whether the LPAR is dedicated or shared, and capped or uncapped.
-   For an AIX server without an IP address, only the data available from the HMC is recorded, such as serial numbers and state.

The probes run on the MID Server that is associated with the target's IP address through an SSH credential affinity. If no MID Server is found, the probe doesn't run for that target.

## Sampling for Nutanix AHV

For Nutanix AHV environments, the scheduled job reads the Nutanix VM instances, hosts, and clusters from the CMDB. It writes one record to the Nutanix vCore \[ibm\_nutanix\_vcore\] table for each VM whose computer has an active IBM software installation. Each record includes:

-   The number of vCPUs in the VM
-   The number of CPUs and CPU cores in the host
-   The VM state
-   References to the computer, Nutanix host, and Nutanix cluster

The job finds each VM's computer, host, and cluster through these CMDB relationships:

-   Instantiates \(computer to Nutanix VM instance\)
-   Registered on \(VM to Nutanix host\)
-   Member of \(host to Nutanix cluster\)

## Sampling for public cloud environments

For Amazon Web Services \(AWS\), Microsoft Azure, and Google Cloud Platform \(GCP\) \(GCP\), the scheduled job writes one record to the Public Cloud vCore \[ibm\_public\_cloud\_vcore\] table for each cloud VM that runs active IBM software. Each record includes:

-   The number of vCPUs in the VM
-   The VM state
-   References to the computer, VM instance, and cloud datacenter

## Requirements and recommendations

-   The Discovery plugin and the IBM License Compliance for Software Asset Management application must be installed.
-   The com.snc.samp.ibm.use\_samp\_ibm\_licensing property must be set to true.
-   For VMware environments, configure the vCenter event collector on your MID Server so that event-based vCenter discovery keeps the CMDB current.
-   For IBM LPAR infrastructures:
    -   Run HMC discovery regularly so that the CI topology stays current.
    -   Make sure that each HMC and AIX server has an SSH credential affinity to a MID Server.
-   For Nutanix AHV environments:
    -   Install the CMDB CI Class Models application.
    -   Run Nutanix discovery regularly so that VMs, hosts, clusters, and their relationships stay current.
-   For public cloud environments, configure the cloud services that keep the CMDB current, such as AWS Config, Microsoft Azure Alert, or Google Cloud Logging.

## Troubleshooting empty or incomplete sampling tables

If sub-capacity usage is missing or incorrect on the **Daily aggregated peak usage** or **Daily high water mark usage** page, check whether the sampling tables are populated.

If a sampling table has no records, or is missing records for some VMs or LPARs, first check that:

-   The com.snc.samp.ibm.use\_samp\_ibm\_licensing property is set to true.
-   The **SAM - Populate vCores** scheduled job is active and has run recently.

Then check the items for your environment:

-   VMware and IBM LPAR: The VMM appears under **Devices to scan** with the correct type, and the job has run since you added the VMM.
-   VMware: vCenter discovery has populated the VMs, ESX servers, and their relationships in the CMDB, and the vCenter event collector is configured.
-   IBM LPAR:
    -   HMC discovery has run recently.
    -   If records exist but processor details are missing, verify that the AIX server has an IP address and an SSH credential affinity to a MID Server.
    -   Check the system log for "No Mid Server found" errors.
-   Nutanix AHV:
    -   The CMDB CI Class Models application is installed.
    -   The Nutanix VM has an Instantiates relationship to the computer that has the IBM installation.
    -   The VM has a Registered on relationship to its Nutanix host.
-   Public cloud: The IBM installation is active, the computer is related to a VM instance that is hosted in an AWS, Microsoft Azure, or GCP datacenter, and reconciliation has run at least once since the VM was discovered.

**Parent Topic:**[Client Value Acceleration \(CVA\) integrations for IBM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/ibm-asp-integration.md)

**Related topics**  


[View the daily aggregated peak usage of your IBM software products](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/view-daily-aggregated-peak-usage-ibm-products.md)

[View devices with the highest daily usage of your IBM software products](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/view-daily-high-water-mark-usage-ibm-products.md)

