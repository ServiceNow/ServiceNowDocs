---
title: Partitions and data access for demands
description: Demands support EWD in two complementary ways: partitioning, which controls who can see a demand, and demand experiences, which control what a demand looks like to users who can see it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/strategic-planning/ewd-for-demands-dw.html
release: australia
product: Strategic Planning
classification: strategic-planning
topic_type: concept
last_updated: "2026-11-27"
reading_time_minutes: 5
breadcrumb: [Explore, Next Experience for Demand Management in Strategic Planning, Strategic Planning, Strategic Portfolio Management]
---

# Partitions and data access for demands

Demands support EWD in two complementary ways: partitioning, which controls who can see a demand, and demand experiences, which control what a demand looks like to users who can see it.

For the full EWD concept, including partitions for other SPM tables, see [Exploring SPM Enterprise-Wide Deployment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/explore-ewd.md).

Partitions and demand experiences are two independent, complementary layers, and the boundary between them is deliberate: partitions control who can see a demand and its dashboards; demand experiences control what a demand looks like and how it's navigated once you can see it. Partitions don't determine the record view, form fields, related lists, modules, or record tabs. Those are all controlled by the demand experience field.

## Partitions overview

A partition is a vertical data separation unit. It controls which users can access specific records in the tables that support partitioning. Administrators typically create partitions for functions such as IT Operations, HR, or Finance, so that each function sees only its own records.

Each partition uses a partition criteria field, such as **Department**. When a record is created, the application reads the value in that field and stamps the record with the matching partition. You do not assign partitions manually. Related records inherit the partition from their parent record.

Partitions apply to projects, portfolios, demands, and programs. They are enforced in both Portfolio Planning Workspace and Strategic Planning Workspace. Users with the **EWD admin** or **EWD PMO** role can see all partitions.

## Partitioning demands

The Demand table \(`dmn_demand`\) is one of the tables EWD supports for partitioning. Partitioning also applies to demand-related tables, such as demand tasks, cost plans, and resource assignments. For more information, see [Supported tables for partition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/supported-tables-for-partition-ewd.md).

An administrator defines a partition criteria field on the Demand table, such as **Department**, and creates a partition for each value, such as **IT Operations** or **Finance**. When a demand is created, it is automatically stamped with the partition that matches its criteria field. A user then sees only the demands in the partitions their role grants access to. This applies to lists, search results, and dashboards.

An administrator can also configure a unique default dashboard for each partition. In the dashboard view, a user sees the dashboard configured for the selected partition. If no dashboard is configured for that partition, the default Demands Dashboard appears instead. Users can't switch to a different dashboard from this view. For more information, see [Map a dashboard to a partition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/map-dashboard-to-partition-ewd.md).

## Current view

The **Current view** drop-down list appears above the navigation in Next Experience for Demand Management. It lists **All Demands** and each partition that you can access. The list shows only the partitions assigned to you. Users with the **EWD admin** or **EWD PMO** role see all partitions. You cannot see the names of partitions you do not have access to.

Use the list to change what you see:

-   **All Demands** shows the demands from all partitions that you can access.
-   A partition name shows only the demands in that partition. The dashboard and list views update to show only that partition's data.

When you select a partition, the dashboard displays the default dashboard that an administrator configured for that partition. If no default dashboard is configured for the partition, the standard dashboard appears.

**Note:** Partition filtering does not apply to every widget. Indicator-based widgets that calculate scores from a separate table can show data from all partitions, regardless of the selected view.

\[Omitted image "all-demands-home-page.png"\] Alt text: Demands open in the Dashboard with tabs and widgets.

## Demand experiences

A demand experience controls the fields, modules, and layout a demand shows for a given governance process, such as Marketing or IT. See [Demand experiences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/strategic-planning/demand-experiences-dw.md) for how a demand experience is structured, including form view when more than one view rule applies, and [Create a demand experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/strategic-planning/create-a-demand-experience-dw.md) for how to create one.

The following demand-record behaviors depend on a demand's experience:

-   Modules available for the demand experience
-   Form layout for the demand experience
-   Dynamic fields for a demand experience that has a dynamic category with configured dynamic attributes

When a demand experience includes dynamic fields, the demand record displays an **Additional Information** tab that shows those fields. The Enterprise-Wide Deployment application \(`sn_spm_ewd`\) must be installed for the **Additional Information** tab to appear.

## Demand data visibility

When EWD and demand experiences are both configured, a demand user sees:

-   Only demands that belong to their assigned partitions in list views, search results, and dashboards, with no indication that demands in other partitions exist.
-   A **Current view** drop-down list above the navigation, which lists **All Demands** and the partitions the user is assigned to. Selecting a partition filters the dashboard and list views to that partition.
-   Only the modules on a demand that are enabled for that demand's experience.
-   An **Additional Information** tab on the demand record, only when the demand's experience has a dynamic category with configured dynamic attributes.

**Related topics**  


[Demand experiences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/strategic-planning/demand-experiences-dw.md)

[Create a demand experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/strategic-planning/create-a-demand-experience-dw.md)

[Create a demand](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/strategic-planning/create-demand-from-dw.md)

[SPM Enterprise-Wide Deployment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/ewd-landing-page.md)

