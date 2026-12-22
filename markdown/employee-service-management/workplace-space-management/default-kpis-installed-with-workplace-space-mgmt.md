---
title: Default KPIs installed with Workplace Space Management
description: Review the key performance indicators \(KPIs\) that Workplace Space Management installs and displays on the Space Planning details panel by default.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-space-management/default-kpis-installed-with-workplace-space-mgmt.html
release: brazil
product: Workplace Space Management
classification: workplace-space-management
topic_type: reference
last_updated: "2026-10-22"
reading_time_minutes: 2
keywords: [default KPIs, KPI configuration, space count, assignment ratio]
breadcrumb: [Reference, Workplace Space Management, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Default KPIs installed with Workplace Space Management

Review the key performance indicators \(KPIs\) that Workplace Space Management installs and displays on the Space Planning details panel by default.

The following KPI Configuration records are active after you install Workplace Space Management. They appear on the details panel of Space Planning in Workplace Central in the order shown. The calculations apply to the floor or the spaces that a user selects on the map.

You can activate or deactivate any of these records, including the default ones, and you can add your own. For more information, see [KPI configuration for Space Planning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/configurable-kpis-space-planning.md).

|Order|KPI|Type|Computation field|What it shows|
|-----|---|----|-----------------|-------------|
|10|Space count|COUNT|Not applicable|Number of spaces on the floor or in the selection.|
|20|Total effective capacity|SUM|`total_capacity`|Actual usable seating capacity: the sum of each space's capacity multiplied by its capacity ratio.|
|30|Profiles assigned|None|Not applicable|Number of workplace profiles assigned to the floor or the selected spaces. A user who is assigned to multiple spaces counts as multiple profiles. The tooltip also lists location profiles and neighborhood profiles separately.|
|40|Unassigned spaces|None|Not applicable|Number of spaces that aren't assigned to any user.|
|50|Assignment ratio|None|Not applicable|Ratio of assigned profiles to total effective capacity. For example, 1.2 means 1.2 profiles for each seat.|
|60|Usable area size \(sq. ft.\)|SUM|`usable_size_sq_feet`|Total usable area of the floor or the selected spaces.|
|70|Gross area total \(sq. ft.\)|SUM|`gross_size_sq_feet`|Total gross area of the floor or the selected spaces.|

The KPIs with the type **None** are calculated by script includes that are installed with the application, so they don't use a Computation field. For information about the fields on a KPI Configuration record, see [Create a view-by configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/create-view-by-config.md) and [KPI Configuration form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/kpi-configuration-form.md).

**Parent Topic:**[Workplace Space Management references](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/workplace-space-mgmt-references.md)

**Related topics**  


[Allocation types and their impact]()

[Components installed with Workplace Space Management]()

[User roles for Space Planning in Workplace Space Management Workplace Space Management]()

[Properties installed with Workplace Space Management]()

[View by Configuration form]()

[KPI Configuration form]()

