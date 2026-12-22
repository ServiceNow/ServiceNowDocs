---
title: Assign equipment model site access
description: Assign equipment model site access to non-administrator roles. This configuration is required so that these roles can view or create functional locations, which is essential for proper use of Industrial Connected Workforce \(ICW\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/industrial-connected-workforce/digital-factory-workspace/assign-equipment-model-site-access.html
release: australia
product: Digital Factory Workspace
classification: digital-factory-workspace
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Prerequisites, Configure, Digital Factory Workspace, Industrial Connected Workforce]
category: translation-type:source
---

# Assign equipment model site access

Assign equipment model site access to non-administrator roles. This configuration is required so that these roles can view or create functional locations, which is essential for proper use of Industrial Connected Workforce \(ICW\).

## Before you begin

Role required: sn\_icw.application\_admin

## Procedure

1.  Navigate to **All** &gt; **Equipment Model - ISA** &gt; **Sites**.

2.  From the list, select a site record.

3.  To assign read access, complete the following actions.

    1.  Select the Can Read Equipment Models related list.

    2.  Create a record by selecting **New**.

    3.  In the **Site** field, select the equipment model site record that you need.

    4.  In the **User Criteria** field, select the user criteria to define which users can read or view the selected site's equipment model entities.

    5.  Select **Submit**.

4.  To assign edit access, complete the following actions.

    1.  Select the Can Edit Equipment Models related list.

    2.  Create a record by selecting **New**.

    3.  In the **Site** field, select the equipment model site record that you need.

    4.  In the **User Criteria** field, select the user criteria to define which users can edit the selected site's equipment model entities.

    5.  Select **Submit**.


**Parent Topic:**[Setting up prerequisites for Digital Factory Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/industrial-connected-workforce/digital-factory-workspace/setting-up-prerequisites-digital-factory-workspace.md)

