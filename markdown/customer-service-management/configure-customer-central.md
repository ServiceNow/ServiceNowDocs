---
title: Configure Customer Central
description: Provide customer service agents with all the information about a customer in one central place by configuring the Customer Information and Customer History views for Customer Central.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/customer-service-management/configure-customer-central.html
release: australia
topic_type: task
last_updated: "2026-12-03"
reading_time_minutes: 2
breadcrumb: [Agent tools, Organize agent workspaces, Configure, Customer Service Management]
---

# Configure Customer Central

Provide customer service agents with all the information about a customer in one central place by configuring the Customer Information and Customer History views for Customer Central.

## Before you begin

Role required: admin, or the app-specific sn\_customer\_central\_admin role.

**Note:** Admins can assign either the full admin role for broad access or the app-specific sn\_customer\_central\_admin role to limit access to only the Customer Central application \(`sn_customercentral`\).

## About this task

Customer Central provides customer service agents with all the information about the customer in one central place. It enables them to quickly zoom in on the customer issue and provide efficient and empathetic service to their customers.

Customer Central consists of two views, Customer Information and Customer History. In CSM Configurable Workspace, Customer Central is displayed on the interaction, account, contact, or consumer records.

For more information, see [Customer Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/customer-central.md).

## Procedure

1.  Navigate to **All** &gt; **Customer Service** &gt; **Administration** &gt; **Guided Setup**.

2.  On the Getting Started page of the guided setup, select **Get Started**.

3.  In the Customer Central - Customer Information for CSM Configurable Workspace or Customer Central - Customer History category, view the list of tasks to configure the feature.

<table id="table_pz1_qqv_llb"><thead><tr><th>

Task

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Activate Customer Central

</td><td>

The Customer Central application \(com.sn\_csm\_customer\_central\) is activated with the CSM Configurable Workspace application \(com.snc.uib.csm\_agent\_workspace\). The CSM Configurable Workspace application is activated with the Customer Service plugin \(com.sn\_customerservice\).**Note:** Starting with the Yokohama release, the Customer Central application \(com.sn\_csm\_customer\_central\) has moved to the ServiceNow Store.

</td></tr><tr><td>

[Configure the Customer Information view using CSM Configurable Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/cust-central-configure-info-tab.md)

</td><td>

Configure the display of the Customer Information view using CSM Configurable Workspace. The Customer Central - Customer Information for CSM Configurable Workspace category includes the Activate Customer Central, Customer Central properties, List Configuration, Report Configuration, and Contact Card Configuration tasks.

</td></tr><tr><td>

[Configure the Customer History view](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/configure-customer-activity.md)

</td><td>

Configure the display of the Customer History view. The Customer Central - Customer History category includes the Customer Central properties, Activity Feed, and Activity Contexts tasks.

</td></tr><tr><td>

Configure the Customer History component

</td><td>

Starting with the Yokohama release, the Customer History component displays customer activity information on some record pages in CSM Configurable Workspace.

</td></tr></tbody>
</table>4.  To perform a task, select **Configure**.

    This button opens the page in your instance where the configuration is completed.


