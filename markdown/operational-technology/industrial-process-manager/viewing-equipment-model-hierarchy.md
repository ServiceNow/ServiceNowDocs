---
title: View the equipment model hierarchy
description: View a graphical representation of the hierarchical structure of the selected equipment model entity, and its relationships to other entities in the production process.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/industrial-process-manager/viewing-equipment-model-hierarchy.html
release: brazil
product: Industrial Process Manager
classification: industrial-process-manager
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Review and update the equipment model details, Managing equipment models, Use, Industrial Process Manager, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# View the equipment model hierarchy

View a graphical representation of the hierarchical structure of the selected equipment model entity, and its relationships to other entities in the production process.

## Before you begin

Role required: cmdb\_ot\_isa\_editor, cmdb\_ot\_isa\_admin.

## About this task

Users with an assigned cmdb\_ot\_isa\_admin role can view equipment model entities for any site. However, users with assigned cmdb\_ot\_isa\_editor or cmdb\_ot\_isa\_viewer roles can only access those sites that an administrator has granted access to for specific users. To learn more about granting site access, see [Manage equipment model site access for non-administrators](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-process-manager/create-user-criteria-for-equipment-model-entity-site-users.md).

## Procedure

1.  Navigate to **All** &gt; **Industrial Workspace Admin** &gt; **Industrial Process Manager** &gt; **Equipment Model Manager**.

2.  In the **Equipment model view for** field, select the site you want to view equipment model information for.

    You can search for a site by typing in the site name or its short code.

3.  In the selector pane, select the equipment model entity you want to view a graphical representation of its hierarchy and relationship to other entities.

    For example, select the top-level site entity to view a representation of the entire site.

4.  To view the hierarchical structure for the equipment model entity, select **View hierarchy**.


## Result

The following graphical representation appears for the selected equipment model entity. The currently selected equipment model appears as the parent entity in the hierarchy.

**Parent Topic:**[Review and update the equipment model details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-process-manager/equipment-model-workspace.md)

