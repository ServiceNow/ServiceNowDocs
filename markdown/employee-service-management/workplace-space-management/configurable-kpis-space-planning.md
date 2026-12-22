---
title: KPI configuration for Space Planning
description: Key performance indicators \(KPIs\) are the metrics on the Space Planning details panel in Workplace Central. Edit KPIs to control their display and calculation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-space-management/configurable-kpis-space-planning.html
release: brazil
product: Workplace Space Management
classification: workplace-space-management
topic_type: concept
last_updated: "2026-10-22"
reading_time_minutes: 5
keywords: [KPI configuration, Space Planning, space metrics, details panel]
breadcrumb: [Manage, Workplace Space Management, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# KPI configuration for Space Planning

Key performance indicators \(KPIs\) are the metrics on the Space Planning details panel in Workplace Central. Edit KPIs to control their display and calculation.

Each KPI is a record on the KPI Configuration \[sn\_wsd\_spcmgmt\_kpi\_configuration\] table. The Space Planning workspace displays every active record, so you can add, change, hide, or remove a KPI by working with the record.

## Where KPIs appear

KPIs appear on the details panel of the Space Planning workspace. The values change based on what the space planner selects on the map. A KPI can show a value for a whole floor, a single space, or a group of selected spaces.

The **Order** field on each record sets the sequence of the KPIs. A KPI with a lower order value appears before a KPI with a higher value. The **Description** field appears as a tooltip on the KPI.

## How a KPI is calculated

The **Type** field on a KPI Configuration record determines how the value is calculated.

-   Aggregate KPIs apply an operation to a field on the Space \[sn\_wsd\_core\_space\] table. The operations are **SUM**, **AVG**, **COUNT**, and **COUNT DISTINCT**. For **SUM**, **AVG**, and **COUNT DISTINCT**, you also select the field to calculate in the **Computation** field. For example, SUM of a capacity field shows the total capacity of the selected spaces.
-   Calculated KPIs have the **Type** set to **None**.

A KPI shows only numeric values. Non-numeric values aren't displayed as KPIs.

## Default KPIs

Workplace Space Management installs seven active KPIs.

-   space count
-   total effective capacity
-   profiles assigned
-   unassigned spaces
-   assignment ratio
-   usable area size
-   gross area total

For the **Type** and **Computation** fields of each KPI, see [Default KPIs installed with Workplace Space Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/default-kpis-installed-with-workplace-space-mgmt.md) and [Create a KPI Configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/create-kpi-configuration.md).

## What you can do with KPI configurations

-   To add a metric to Space Planning, see [Create a KPI Configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/create-kpi-configuration.md).
-   To change, hide, or remove a KPI, see [Edit, deactivate, or delete a KPI configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/edit-kpi-configuration.md).

Users with the `sn_wsd_spcmgmt.admin` role can create, edit, and delete KPI configuration records.

-   **[Create a view-by configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/create-view-by-config.md)**  
Create a configuration to filter the view of the scenario planner or building overview.
-   **[Create a KPI Configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/create-kpi-configuration.md)**  
Create a key performance indicator \(KPI\) that aggregates values from the Space table for use in the Space Planning module.
-   **[Edit, deactivate, or delete a KPI configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/edit-kpi-configuration.md)**  
Change how a key performance indicator \(KPI\) is calculated or displayed in the Space Planning workspace, hide it, or remove it.

**Parent Topic:**[Managing workplace locations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/Creating-workplace-location-records-using-spce-mgmt.md)

**Related topics**  


[Add a campus]()

[Add a building using Workplace Space Management]()

[Add a floor using Workplace Space Management]()

[Add an area using Workplace Space Management]()

[Add a room using Workplace Space Management]()

[Add a space using Workplace Space Management]()

[Configure a space type as usable with Workplace Space Management]()

[Allocate a cost center, department, or workplace entity]()

[Configure a workspace or desk as flexible or permanent]()

[Update the measurement details of a workplace location]()

[Change the status of a workplace location]()

[Configure a BOMA type]()

[Map a space type with BOMA type]()

[Create a Space Recommender rule]()

[Raise a space assistance request]()

[Reviewing allocation changes]()

