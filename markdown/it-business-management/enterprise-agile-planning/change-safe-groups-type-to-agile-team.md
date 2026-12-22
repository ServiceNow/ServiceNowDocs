---
title: Add Agile Team type to SAFe groups for EAP migration
description: Add Agile Team in the Type field of existing SAFe groups to so that these teams are visible for your EAP users in the workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/enterprise-agile-planning/change-safe-groups-type-to-agile-team.html
release: brazil
product: Enterprise Agile Planning
classification: enterprise-agile-planning
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Migrate from SAFe, Enterprise Agile Planning, Strategic Planning, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Add Agile Team type to SAFe groups for EAP migration

Add **Agile Team** in the **Type** field of existing SAFe groups to so that these teams are visible for your EAP users in the workspace.

## Before you begin

Role required: sn\_apw\_advanced.eap\_admin

## About this task

\[Omitted video\] Description: Update Team type for SAFe groups.

## Procedure

1.  Navigate to **All** &gt; **Scaled Agile Framework** &gt; **SAFe Teams**.

2.  Open a SAFe team record.

3.  From the Additional actions menu, change the form view to Default view.

4.  If the **Type** field is not visible, configure the form layout of the Default view to include it.

    For information on configuring the form layout, see [Show or hide fields on a form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/configure-form-layout.md).

5.  Add the value of **Agile Team** to the **Type** field.

    \[Omitted image "eap-safe-migrate-group-type.png"\] Alt text: Update SAFe Group Type field to Agile Team.

6.  Repeat steps 3 through 6 for all SAFe teams that are to be migrated to EAP.


