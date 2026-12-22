---
title: Specify virtual machine managers for IBM licenses
description: Specify the virtual machine managers \(VMMs\), such as VMware vCenter Servers and IBM Hardware Management Consoles \(HMCs\), for which you are tracking IBM licenses. You can track licenses for IBM software that is discovered within these specified VMMs only.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/specify-vm-managers-anglepoint-integration.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: task
last_updated: "2026-11-25"
reading_time_minutes: 1
keywords: [specify virtual machine managers, track IBM licenses, IBM license tracking, vCenter Server IBM licenses, Hardware Management Console IBM licenses, IBM Licensing VM Manager, vCPU sampling, IBM license compliance]
breadcrumb: [CVA integrations, Software Asset Management publisher pack for IBM, Supported software publisher licenses, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Specify virtual machine managers for IBM licenses

Specify the virtual machine managers \(VMMs\), such as VMware vCenter Servers and IBM Hardware Management Consoles \(HMCs\), for which you are tracking IBM licenses. You can track licenses for IBM software that is discovered within these specified VMMs only.

## Before you begin

The Use ServiceNow Software Asset Management and Discovery for IBM license compliance \(**com.snc.samp.ibm.use\_samp\_ibm\_licensing**\) property must be set to **true**. Otherwise, vCPU sampling doesn't run for the VMMs that you specify.

Role required: sam\_admin or sam\_user

## About this task

**Note:** Nutanix and public cloud environments do not require this step.

## Procedure

1.  From your ServiceNow instance, navigate to **Workspaces** &gt; **Software Asset Workspace**.

    The Software Asset Workspace launches in a new tab.

2.  Open the License operations view.

3.  From the left navigation menu of the License operations view, navigate to **IBM ASP Integration** &gt; **Devices to scan**.

4.  Select **New**.

5.  On the IBM Licensing VM Manager form, fill in the fields.

<table id="table_wp2_ztg_svb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

VM Manager

</td><td>

VMM for which you are tracking IBM licenses.

</td></tr><tr><td>

Type

</td><td>

Type of VMM. Select one of the following options:-   vCenter
-   ESX Server
-   HMC
-   All AIX Servers


</td></tr></tbody>
</table>6.  Select **Submit**.


## What to do next

vCPU sampling for the VMM starts with the next run of the **SAM - Populate vCores** scheduled job, which runs every 30 minutes. For more information, see [vCPU sampling for IBM sub-capacity licensing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/ibm-vcpu-sampling.md).

**Parent Topic:**[Client Value Acceleration \(CVA\) integrations for IBM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/ibm-asp-integration.md)

