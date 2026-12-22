---
title: Add a space type configuration
description: Configure space types, such as workspaces, desks, and rooms, to help space planners group, allocate, and analyze spaces in Workplace Central.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-core/add-space-type-configuration-wsd.html
release: brazil
product: Workplace Core
classification: workplace-core
topic_type: task
last_updated: "2026-11-15"
reading_time_minutes: 5
keywords: [space type, space planning]
breadcrumb: [Manage, Workplace Core, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add a space type configuration

Configure space types, such as workspaces, desks, and rooms, to help space planners group, allocate, and analyze spaces in Workplace Central.

## Before you begin

Role required: sn\_wsd\_core.admin or sn\_wsd\_core.workplace\_manager

To use space types in Space Planning and Space Optimization, Workplace Central and Workplace Core must be installed, and your workplace locations must be configured. To use additional space management features, such as marking a space type as usable, Workplace Space Management must be installed.

## About this task

The space types that you add are available when you create a space or a type mapping. They are also used in Workplace Central to group spaces, color-code the floor map, label stack plans, and report utilization by space type. For more information, see [.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-central/space-planning.md).

## Procedure

1.  Navigate to **All** &gt; **Workplace Core** &gt; **Administration** &gt; **Space type configuration**.

    The Space Types page opens.

2.  Select **New**.

3.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Descriptive name of the space type.|
    |Code|Code for the space type. The code can also be a name.|
    |Table|Table of the space type. The field is automatically set to **Space \[sn\_wsd\_core\_space\]**. If the space type is a room, select **Room \[sn\_wsd\_core\_room\]**.|
    |Application|Application of the space type. This field is automatically set. For example: Workplace Concierge|
    |Active|Option to activate the space type.|
    |Available for|Option to specify the type of users for whom the space type is available.|

4.  Select **Submit**.


## Result

The space type is configured. You can select this space type while creating a space or a type mapping.

## What to do next

To include spaces of this type in reservations and usable size calculations, see [Configure a space type as usable with Workplace Space Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/assign-a-space-as-usable.md).

**Parent Topic:**[Manage Workplace Core](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-core/manage-wsd-activites.md)

**Related topics**  


[Import your workspaces data from an Excel spreadsheet]()

[Configure a workplace card]()

[Block a workplace location]()

[Configure Workplace entities and entity types]()

[Managing Neighborhoods]()

[Enable favorites option for Workplace Service Portal]()

[Create a workplace performer criteria]()

[Mapping employees to their designated workspaces]()

[Assign the workplace user role to employees]()

[Configuring shifts for your workplace]()

[Managing workplace shifts that you own]()

[Managing workplace reservations for employees]()

[Setting and tracking arrivals at the workplace]()

[Approve employee workplace reservation requests]()

[Managing workplace tasks]()

[Workplace knowledge management]()

[QR code management]()

[Location migration]()

[View workplace service usage analytics with Usage Insights]()

[Space Planning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-central/space-planning.md)

[Space Optimization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/space-optimization.md)

