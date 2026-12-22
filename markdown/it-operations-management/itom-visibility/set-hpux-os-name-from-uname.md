---
title: Set the HP-UX operating system value from uname
description: Use a system property to control whether discovered HP-UX servers report the operating system name returned by uname rather than the value set by the Unix classifier.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/itom-visibility/set-hpux-os-name-from-uname.html
release: brazil
product: ITOM Visibility
classification: itom-visibility
topic_type: task
last_updated: "2026-11-18"
reading_time_minutes: 1
keywords: [HP-UX Server pattern, Operating System field, discovery system properties, HP-UX discovery]
breadcrumb: [HP-UX, Operating systems discovery, Data collected by ITOM Visibility, ITOM Visibility reference, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Set the HP-UX operating system value from uname

Use a system property to control whether discovered HP-UX servers report the operating system name returned by uname rather than the value set by the Unix classifier.

## Before you begin

-   Verify that you have at least version 6.36.0 of Visibility Content.
-   If you have Software Asset Management, review its normalization rules for HP-UX and any custom reports, filters, or rules that match the Operating System value **HP/UX**. Enabling the property replaces the operating system software install record for the server on the next discovery.

Role required: admin

## About this task

By default, Discovery sets the Operating System field of HP-UX servers to **HP/UX**, the value set by the Unix classifier. The **glide.discovery.hpux.use\_uname\_os\_name** system property controls whether the HP-UX Server pattern replaces that value with the operating system name returned by uname, which is **HP-UX**. By default, the property is set to false and the Operating System value is set to **HP/UX**.

## Procedure

1.  Select **All**.

2.  In the navigation filter, enter `sys_properties.list` and press Enter.

3.  In the **Name** column, search for `glide.discovery.hpux.use_uname_os_name`.

4.  Select the **glide.discovery.hpux.use\_uname\_os\_name** property.

5.  In the **Value** field, enter `true`.

    To revert to the HP/UX value, enter `false`.

6.  Select **Update**.


## What to do next

Run Discovery again or wait for the scheduled run to apply the change.

**Parent Topic:**[HP-UX discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/itom-visibility/r_DataCollDiscoHPUXComputers.md)

**Related topics**  


[HP-UX discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/itom-visibility/r_DataCollDiscoHPUXComputers.md)

