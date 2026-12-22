---
title: Database views in FSM mobile questionnaires
description: Learn how Field Service Management uses database views to combine data from multiple tables and display it on mobile questionnaire cards.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/work-order-management/mobile-question-dbview.html
release: brazil
product: Work Order Management
classification: work-order-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Set up Smart Assessment questionnaires, Questionnaires, Work order tasks, Set up work orders and tasks, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Database views in FSM mobile questionnaires

Learn how Field Service Management uses database views to combine data from multiple tables and display it on mobile questionnaire cards.

The Now Mobile Agent app uses database views to populate data on Field Service Management mobile cards. Database views combine fields from multiple tables into a single view, making it possible to display related data from different sources in one place.

Field Service Management includes two default database views for mobile questionnaires: one for surveys and one for Smart Assessment. These are separate because survey data and Smart Assessment data are stored in different underlying tables, but the underlying concept is the same for both.

## How database views work

A database view joins two or more tables based on a matching column condition, similar to merging tables in a spreadsheet application. When a mobile card loads, the view will be queried at runtime and returns only the records where the condition is met. Records that don't satisfy the condition are excluded.

Each table entry in the view contains the following fields:

-   **Order**

    Determines the sequence in which tables are joined. When only two tables are present, order has minimal impact, but when three or more tables are joined, order controls the chain of joins and must be set correctly.

-   **Variable Prefix**

    A short alias for the table, used to reference that table's columns in the WHERE clause. For example, a prefix of `asm` means that `asm.sys_id` refers to the `sys_id` column on the `sn_smart_asmt_instance` table.

-   **WHERE Clause**

    The join condition that specifies which columns across tables must match. Only records where this condition is satisfied appear in the view.


The **View Fields** related list controls which fields from the joined tables appear on the mobile card. Joining a table makes its fields available, but only the fields explicitly added to the View Fields list are surfaced on the card.

## Customizing the view

The default database views are preconfigured and don't require modification for standard use. If a customization requires displaying a field that does not exist in the default view, you can extend it by:

1.  Adding the source table as a new entry in the view's table list.
2.  Specifying the join order, variable prefix, and WHERE clause condition.
3.  Adding the desired field to the **View Fields** related list.

For detailed instructions on creating and modifying database views, including supported WHERE clause operators and join types, see [Working with database views for reporting](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/c_DatabaseViews.md).

