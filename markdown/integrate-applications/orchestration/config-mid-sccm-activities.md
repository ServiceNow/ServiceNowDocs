---
title: Configure the MID Server for SCCM activities
description: To use a MID Server with Microsoft System Center Configuration Management \(SCCM\) activities, configure it to communicate with the SCCM server.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/orchestration/config-mid-sccm-activities.html
release: brazil
product: Orchestration
classification: orchestration
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configuring SCCM, Client software distribution from SCCM, Client Software Distribution, Orchestration applications, Classic Orchestration, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Configure the MID Server for SCCM activities

To use a MID Server with Microsoft System Center Configuration Management \(SCCM\) activities, configure it to communicate with the SCCM server.

## Before you begin

Role required: admin

## Procedure

1.  In the navigation filter, enter **cmdb\_ci\_dns\_name.list**.

2.  Click **New**.

3.  Enter the fully-qualified domain name \(FQDN\) of the SCCM server in the **Name** field.

4.  Right-click in the form header and select **Save**.

5.  In the **IP Address** related list, click **New**.

6.  In the **IP Address** field, enter the IP address of the SCCM server.

7.  In the **Nic** field, select **eth0** or your preferred network interface controller.

8.  Leave the **Netmask** field blank.

9.  Click **Submit**.


**Parent Topic:**[Configuring SCCM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/orchestration/configuring-sccm.md)

**Parent Topic:**[SCCM activity pack](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/orchestration/c_SCCMActivityPack.md)

