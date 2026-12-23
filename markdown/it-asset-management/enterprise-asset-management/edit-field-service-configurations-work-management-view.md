---
title: Edit Field Service Management configurations for the Work management view
description: Edit your Field Service Management configurations as needed so that you can access and use the Work management view in the Enterprise Asset Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/it-asset-management/enterprise-asset-management/edit-field-service-configurations-work-management-view.html
release: zurich
product: Enterprise Asset Management
classification: enterprise-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Manage work orders for your enterprise assets, Enterprise Asset Management, IT Asset Management]
---

# Edit Field Service Management configurations for the Work management view

Edit your Field Service Management configurations as needed so that you can access and use the Work management view in the Enterprise Asset Workspace.

## Before you begin

Role required: wm\_admin

## About this task

For more information about Field Service Management configurations, see [Global domain configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/field-service-management/t_ConfigureFieldService.md).

## Procedure

1.  Navigate to **All** &gt; **Field Service** &gt; **Administration** &gt; **Configuration**.

2.  Edit the following configurations on the **Business Process** tab:

<table id="table_j2j_cb2_bwb"><thead><tr><th>

Configuration

</th><th>

Setting

</th><th>

Default setting

</th></tr></thead><tbody><tr><td class="sub-head" colspan="3">

Lifecycle

</td></tr><tr><td>

Process life cycle

</td><td>

Set this configuration to **task-driven \(subtasks are required\)**.

</td><td>

**request-driven \(substasks and optional\)**

</td></tr><tr><td>

Qualification is required for new requests

</td><td>

Enable or turn off this configuration based on your organization's requirements.-   To require work orders to be manually qualified before moving to the next state, enable this option.
-   To automatically qualify any work orders in the Awaiting Qualification state, turn off this configuration.


</td><td>

Enabled

</td></tr><tr><td>

Agent must accept or reject the assigned task

</td><td>

Enable or turn off this configuration based on your organization's requirements.-   To require agents to accept or reject assigned work order tasks, enable this configuration.
-   To make it optional for agents to accept or reject assigned work order tasks, turn off this configuration.


</td><td>

Turned off

</td></tr><tr><td>

Track agent travel time

</td><td>

Turn off this configuration.

</td><td>

Turned off

</td></tr><tr><td>

Enable/Disable Onsite Arrival Check-in for Agents

</td><td>

Set this configuration to **Disable onsite arrival substate**.

</td><td>

**Disable onsite arrival substate**

</td></tr><tr><td>

Work notes are required to close or cancel a request or task

</td><td>

Enable or turn off this configuration based on your organization's requirements.-   To require work notes when closing, completing, or canceling requests and tasks, enable this configuration.
-   To make work notes optional, turn off this configuration.


</td><td>

Turned off

</td></tr><tr><td>

Copy task work notes to request

</td><td>

Turn off this configuration.

</td><td>

Turned off

</td></tr><tr><td>

Apply Work Order template in draft status

</td><td>

Enable this configuration.

</td><td>

Turned off

</td></tr><tr><td class="sub-head" colspan="3">

Catalog and Request Creation

</td></tr><tr><td>

Create or update requests by inbound email

</td><td>

Turn off this configuration.

</td><td>

Turned off

</td></tr><tr><td>

Create requests using catalog and form or form only

</td><td>

Set this configuration to **regular form only**.

</td><td>

**catalog or regular form**

</td></tr><tr><td>

Templates create a dedicated catalog item

</td><td>

Turn off this configuration.

</td><td>

Turned off

</td></tr><tr><td class="sub-head" colspan="3">

Notifications

</td></tr><tr><td>

Table

</td><td>

Set this configuration to one of the following options:-   To set up notifications for request table changes, set this configuration to **Request**.
-   To set up notifications for task table changes, set this configuration to **Task**.


</td><td>

**Request**

</td></tr><tr><td>

Field

</td><td>

Set this configuration to the table field that you want to use to check for changes in your request or task table.

</td><td>

**Active**

</td></tr><tr><td>

Recipients

</td><td>

Set this configuration to the user who receives the table change notifications.

</td><td>

None

</td></tr></tbody>
</table>3.  Edit the following configurations on the **Assignment** tab:

<table id="table_g5q_ld2_bwb"><thead><tr><th>

Configuration

</th><th>

Setting

</th><th>

Default setting

</th></tr></thead><tbody><tr><td class="sub-head" colspan="3">

Assignment Methods

</td></tr><tr><td>

Assignment method for tasks

</td><td>

Set this configuration to **manually**.

</td><td>

**using auto-assignment**

</td></tr><tr><td class="sub-head" colspan="3">

Dispatch Queue and Group Coverage

</td></tr><tr><td>

Use dispatch queue

</td><td>

Enable or turn off this configuration based on your organization's requirements.-   To assign work order tasks manually from the dispatch queue, enable this configuration.
-   To assign work order tasks without using the dispatch queue, turn off this configuration.


</td><td>

Enabled

</td></tr><tr><td>

Assign requests or tasks based on assignment group coverage areas

</td><td>

Turn off this configuration.

</td><td>

Turned off

</td></tr><tr><td>

Assign tasks based on assignment group product models

</td><td>

Turn off this configuration.

</td><td>

Turned off

</td></tr><tr><td>

Assign tasks based on assignment group skills

</td><td>

Enable or turn off this configuration based on your organization's requirements.-   To assign work order tasks only to the dispatch groups and assignment groups that have the skills required to perform those tasks, enable this configuration.
-   To assign work order tasks to any dispatch group or assignment group, regardless of whether the group has the skills required to perform those tasks, turn off this configuration.


</td><td>

Turned off

</td></tr><tr><td class="sub-head" colspan="3">

Scheduling

</td></tr><tr><td>

Use agent or task scheduling

</td><td>

Enable or turn off this configuration based on your organization's requirements.-   To assign and select agents for work order tasks automatically, enable this configuration.
-   To assign and select agents for work order tasks manually, turn off this configuration.


</td><td>

Enabled

</td></tr><tr><td>

Auto-selection of agents will consider time zone for tasks

</td><td>

Turn off this configuration.

</td><td>

Turned off

</td></tr><tr><td>

Enable priority assignment

</td><td>

Turn off this configuration.

</td><td>

Turned off

</td></tr><tr><td class="sub-head" colspan="3">

Additional Factors

</td></tr><tr><td>

Auto-selection of agents will consider location of agents

</td><td>

Turn off this configuration.

</td><td>

Turned off

</td></tr><tr><td>

Auto-selection of agents for tasks requires them to have skills

</td><td>

Set this configuration to **None**.

</td><td>

**All**

</td></tr><tr><td>

Auto-selection will attempt to assign the same agent to all tasks in a request

</td><td>

Turn off this configuration.

</td><td>

Turned off

</td></tr></tbody>
</table>4.  Edit the following configurations on the **Add-ons** tab:

<table id="table_mlw_q22_bwb"><thead><tr><th>

Configuration

</th><th>

Setting

</th><th>

Default setting

</th></tr></thead><tbody><tr><td class="sub-head" colspan="3">

Part Requirements

</td></tr><tr><td>

Part requirements are needed by agents

</td><td>

Enable this configuration.

</td><td>

Turned off

</td></tr><tr><td class="sub-head" colspan="3">

Documentation

</td></tr><tr><td>

Enable a dedicated knowledge base

</td><td>

Turn off this configuration.

</td><td>

Turned off

</td></tr><tr><td>

Enable managed documents

</td><td>

Turn off this configuration.

</td><td>

Turned off

</td></tr><tr><td>

Enable task activities

</td><td>

Turn off this configuration.

</td><td>

Turned off

</td></tr><tr><td class="sub-head" colspan="3">

Associated Task Tables

</td></tr><tr><td>

Edit associated tables

</td><td>

Leave this configuration empty.

</td><td>

None

</td></tr><tr><td class="sub-head" colspan="3">

Maps

</td></tr><tr><td>

Enable maps

</td><td>

Enable or turn off this configuration based on your organization's requirements.-   To display the maps for viewing and managing agents and work order tasks, enable this configuration.
-   To hide the maps for viewing and managing agents and work order tasks, turn off this configuration.


</td><td>

Turned off

</td></tr></tbody>
</table>5.  Select **Save**.


**Related topics**  


[Managing work orders for your enterprise assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/enterprise-asset-management/create-manage-wo-enterprise-assets.md)

