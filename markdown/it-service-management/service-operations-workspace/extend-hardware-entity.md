---
title: Extend hardware inventory
description: Extend the hardware inventory to add the CMPivot entity on the CMPivot entity list in the Microsoft Endpoint Configuration Manager.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/service-operations-workspace/extend-hardware-entity.html
release: brazil
product: Service Operations Workspace
classification: service-operations-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configuring CI metrics for MECM, Setting up Investigation Framework using Microsoft Endpoint Configuration Manager for Investigation, Setting up Investigation Framework in Service Operations Workspace, Setting up integrations in Service Operations Workspace for ITSM, Configuring Service Operations Workspace for ITSM, Service Operations Workspace for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Extend hardware inventory

Extend the hardware inventory to add the CMPivot entity on the CMPivot entity list in the Microsoft Endpoint Configuration Manager.

## About this task

**Important:**

Starting with the Brazil release, Microsoft Endpoint Configuration Manager for Investigation is being prepared for future deprecation. It will be hidden and no longer installed on new instances but will continue to be supported. For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support Knowledge Base.

## Before you begin

The Microsoft Endpoint Configuration Manager server must be logged in using the Microsoft Remote Desktop.

Role required: admin

## Procedure

1.  Open the Microsoft Endpoint Configuration Manager.

2.  On the Microsoft Endpoint Configuration Manager, select **Administration**.

3.  On the Administration section, select **Client Settings**.

4.  Double-click the **Default Client Settings** that is displayed on the right pane of the window.

    The Default Settings pop-up window is displayed.

5.  On the Default Settings window, select **Hardware Inventory**.

6.  Select **Set Classes**.

    A Hardware Inventory Classes pop-up window containing the list of Hardware Inventory Classes is displayed.

7.  On the Hardware Inventory Classes window, select the entity and required attributes from the list.

    \[Omitted image "add-hardware-inventory.png"\] Alt text: Add hardware inventory

8.  Select **OK**.


## Result

The added hardware inventory is displayed in the CMPivot entity list to verify the required attributes. For more information on verifying the CMPivot entity and the required attributes, see [Verify a CMPivot entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/verify-cmpivot-entity.md).

**Parent Topic:**[Configuring CI metrics for Microsoft Endpoint Configuration Manager for Investigation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/config-ci-metrics-mecm-adapter.md)

