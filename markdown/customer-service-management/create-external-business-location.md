---
title: Create an external organization
description: Create an external organization \(formerly external business location\) to enable users and consumers to create accounts, contacts, consumers, and households.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/create-external-business-location.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Create a business organization, Service Model Foundation overview, Data models, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create an external organization

Create an external organization \(formerly external business location\) to enable users and consumers to create accounts, contacts, consumers, and households.

## Before you begin

Role required: admin

## About this task

Both internal and external users can be added as managers for external business locations.

The manager of an external organization can access all the cases for an account, household, or consumer in the location hierarchy, including cases for child business locations. The manager can also:

-   Create staff members for internal and external organization .
-   Assign roles and responsibilities to the staff members.
-   Assign staff members to the location.
-   View and manage cases created in the location hierarchy.
-   Submit a case on behalf of the location.

**Important:** Some table and field labels have been changed across recent releases. For a mapping of former labels to current labels, see [Service Model Foundation renamed Entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/renamed-entities.md).

## Procedure

1.  Navigate to **All** &gt; **Customer Service** &gt; **Business Organizations\)** &gt; **External Organizations**.

2.  In the External Organizations list, select **New**.

3.  On the form, fill in the fields.

    For a description of the field values, see [External Organization form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/ext-business-location-form.md).

4.  Select **Submit**.

    The location is added to the External Organizations list.

    After creating an external organization, add staff members to it. You can then create relationships between staff members and accounts, households, and consumers, and track the list of customers serviced by a business organization.


## What to do next

Create related lists as required:

<table id="table_xyg_yhc_2jc"><thead><tr><th>

Related list

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Members

</td><td>

You can create, update, or delete members details

</td></tr><tr><td>

Child External Organizations

</td><td>

You can create, update, or delete a child external organization details.

</td></tr><tr><td>

Assignment Groups

</td><td>

Assign a assignment group to your organization

</td></tr><tr><td>

Organization Customer Criteria

</td><td>

Search and select a criteria for your organization

</td></tr><tr><td>

Cases Requested by Location

</td><td>

List and details of the cases requested by the location

</td></tr><tr><td>

Cases Assigned to Location

</td><td>

List and details of the cases assigned to your location

</td></tr><tr><td>

Sold Products

</td><td>

View details of sold products, including the Buyer organization member and Parent sold product.

**Note:**

A manager can assign a member by selecting **Assign member** and then choosing the buyer organization member.

</td></tr><tr><td>

Install Base Items

</td><td>

View details of install base items, including the Buyer organization member and Parent sold product.

**Note:** A manager can assign a member by selecting **Assign member** and then choosing the buyer organization member.

</td></tr></tbody>
</table>**Related topics**  


[Create an internal organization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/create-internal-business-location.md)

