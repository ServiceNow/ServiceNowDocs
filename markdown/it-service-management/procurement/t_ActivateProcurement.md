---
title: Activate Procurement
description: You can activate the Procurement plugin that provides core procurement capabilities.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/procurement/t\_ActivateProcurement.html
release: brazil
product: Procurement
classification: procurement
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Procurement, Asset Management common applications, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Activate Procurement

You can activate the Procurement plugin that provides core procurement capabilities.

## Before you begin

Role required: procurement\_admin, procurement\_user

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find the Procurement plugin \(com.snc.procurement\) using the filter criteria and search bar.

    You can search for the plugin by its name or ID. If you cannot find a plugin, you might have to request it from ServiceNow personnel.

3.  Select **Install** to start the installation process.

    **Note:** When domain separation and delegated admin are enabled in an instance, the administrative user must be in the **global** domain. Otherwise, the following error appears: `Application installation is unavailable because another operation is running: Plugin Activation for <plugin name>.`

    You will see a message after installation is completed. For information about the components installed with a plugin, see [Find components installed with an application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/find-components.md).


-   **[Components installed with Procurement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/procurement/r_InstalledWithProcurement.md)**  
Several types of components are installed with Procurement.

**Parent Topic:**[Procurement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/procurement/c_Procurement.md)

**Related topics**  


[Procurement roles]()

[Procurement workflows]()

[Use the Procurement Overview module]()

[Sourcing items in a service catalog request]()

[Procurement purchase order management for assets]()

[Receive assets]()

[Domain separation and Procurement]()

