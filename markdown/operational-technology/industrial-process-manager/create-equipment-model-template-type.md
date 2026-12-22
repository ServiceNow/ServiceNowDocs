---
title: Create equipment model level types
description: Create granular level types within each equipment model template level that you created. The granular level types that you create within that level describe the type of production processes within it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/industrial-process-manager/create-equipment-model-template-type.html
release: brazil
product: Industrial Process Manager
classification: industrial-process-manager
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Defining equipment model templates, Configure the Industrial Process Manager, Industrial Process Manager, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create equipment model level types

Create granular level types within each equipment model template level that you created. The granular level types that you create within that level describe the type of production processes within it.

## Before you begin

Role required: admin

## About this task

You can create types that represent the different types of locations, areas, or functions within a level. For example, in the ISA 95 template, the Work Center level has the following level types:

-   Production Cell
-   Production Unit
-   Production Zone
-   Storage Zone

## Procedure

1.  Navigate to **All** &gt; **Industrial Workspace Admin** &gt; **Industrial Process Manager** &gt; **Equipment Model Template**.

2.  Select an equipment model template.

3.  In the Template Levels related list, select an equipment model template level.

4.  In the Template Types related list, select **New**.

5.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Level type name|Name of the level type that you're assigning to the selected equipment model template level. For example, you assign Production Cell to create a Production Cell type for a Work Center level.|
    |Level name|Name of the selected equipment model template level.|
    |Application|Selected application scope. Global appears if this scope is the global application scope.|
    |Template|Name of the selected equipment model template.|

6.  Select **Submit**.


**Parent Topic:**[Defining equipment model templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-process-manager/defining-equipment-model-templates.md)

