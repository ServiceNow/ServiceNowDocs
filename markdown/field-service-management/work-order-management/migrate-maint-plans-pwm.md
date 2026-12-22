---
title: Migrate maintenance plans to Planned Work Management
description: You can migrate plans from Planned Maintenance to Planned Work Management so that plans can utilize the features in Planned Work Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/work-order-management/migrate-maint-plans-pwm.html
release: brazil
product: Work Order Management
classification: work-order-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure work plans, Planned Work Management, Set up work orders and tasks, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Migrate maintenance plans to Planned Work Management

You can migrate plans from Planned Maintenance to Planned Work Management so that plans can utilize the features in Planned Work Management.

## Before you begin

Role required: admin

Migration is applicable to duration-based maintenance plans, specifically monthly, annually, and weekly migrations.

## Procedure

1.  Navigate to **All** &gt; **Planned Maintenance** &gt; **Maintenance Plans**.

2.  Select a maintenance plan.

3.  Select **Migrate plan**.


## Result

The maintenance plan will be deactivated and a new plan record will be created in Planned Work Management.

## What to do next

To verify that the plan was migrated, navigate to **All** &gt; **Planned Work Management** &gt; **Plans**.

After migrating a work plan, configure a schedule to the work plan. For more information, see [Configure a work schedule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/work-order-management/configure-work-plan.md).

Optionally, you can specify grouping criteria to group work orders. For more information, see [Add grouping criteria](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/work-order-management/add-grouping-criteria.md).

