---
title: Register an Infoblox server
description: To integrate with Infoblox, you must create an Infoblox record and associate it with the appropriate credentials to register your Infoblox server with the instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/cloud-configuration-governance/create-infoblox.html
release: brazil
product: Cloud Configuration Governance
classification: cloud-configuration-governance
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [IPAM integration, Cloud Admin Portal, Cloud Provisioning and Governance administration guide, Cloud Provisioning and Governance, ITOM Cloud Accelerate, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Register an Infoblox server

To integrate with Infoblox, you must create an Infoblox record and associate it with the appropriate credentials to register your Infoblox server with the instance.

## Before you begin

-   Role required: sn\_cmp.cloud\_admin
-   Create [Infoblox credentials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/infoblox-creds.md).

## Procedure

1.  In the Cloud Admin Portal, navigate to **Manage** &gt; **Networks &amp; IPAM** &gt; **IPAM Providers** &gt; **Infoblox**.

2.  Click **New**, enter a unique and descriptive **Name**, fill in the form, and then click **Submit**.

    |Field|Description|
    |-----|-----------|
    |URL|Enter the URL of the Infoblox server.|
    |Credential|Select the Infoblox credential.|


