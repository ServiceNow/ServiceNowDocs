---
title: Channel Management extension point in Workforce Optimization for ITSM
description: Use extension points to call scripts to configure the list sort order in Channel Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/workforce-optimization-for-it-service-management/extension-points-channels-sort-order-wfo-itsm.html
release: brazil
product: Workforce Optimization for IT Service Management
classification: workforce-optimization-for-it-service-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Setting up Channels, Channels, Workforce Optimization for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Channel Management extension point in Workforce Optimization for ITSM

Use extension points to call scripts to configure the list sort order in Channel Management.

**Important:** Starting with the Brazil release, Workforce Optimization for ITSM is being prepared for future deprecation. It will be hidden and no longer installed on new instances but will continue to be supported. For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support Knowledge Base.

To see a list of extension points that you can use for Workforce Optimization for ITSM, navigate to **System Extension Points** &gt; **Scripted Extension Points**. Use scripted extension points to integrate customizations without altering the core components in the application code. When customizing a base application, you implement the scripted extension points by creating the custom script includes and registering them against the scripted extension points. For detailed information on implementing extension points, see [Using scripted extension points in server-side scripts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/web-services/scripted-extension-points.md).

<table id="table_lm4_cr2_wwb"><thead><tr><th>

Extension script

</th><th>

Description

</th></tr></thead><tbody><tr><td>

**sn\_channel\_mgmt.ChannelMgmtExtensionPoint**

</td><td>

Add or modify the columns and sort directions in the `vardata` section to configure the sorting mechanism for the All Agents and All Queues lists in Channel Management. As an example, The Presence State column with **ASC** as a sort direction in the extension script displays the Presence State records in an ascending order in the All Agents list.

**Note:** You can create multiple implementations; however, the implementation with the lowest order number is executed.

</td></tr><tr><td>

**sn\_channel\_mgmt.AgentListColumns**

</td><td>

Add or update the `getColumns` to modify the current implementation to configure the columns for the All agents list in Channel Management.

</td></tr><tr><td>

**sn\_channel\_mgmt.QueueListColumns**

</td><td>

Add or update the `getColumns` to configure the columns in the All queues list for Channel Management.

</td></tr></tbody>
</table>**Parent Topic:**[Setting up Channels in Workforce Optimization for ITSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/workforce-optimization-for-it-service-management/setup-channels-configurable-workforce-optimization-itsm.md)

