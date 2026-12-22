---
title: Assign a team member to a household
description: Assign a team member to a household by selecting an employee. You can then select the employee’s role or responsibility in the Customer Service Management \(CSM\) application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/assign-team-member-to-household.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 2
breadcrumb: [Configuring households, Customer data, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Assign a team member to a household

Assign a team member to a household by selecting an employee. You can then select the employee’s role or responsibility in the Customer Service Management \(CSM\) application.

## Before you begin

Role required: One of the following roles:

-   sn\_crm\_foundation\_admin
-   sn\_crm\_foundation\_data\_manager
-   sn\_crm\_household\_relationship\_data\_manager
-   sn\_crm\_consumer\_relationship\_data\_manager
-   sn\_customerservice\_manager
-   admin

## About this task

If you're the administrator or a customer service manager, you can assign a team member to a household from the Household Team related list.

**Note:** The Household Team Member table isn’t registered with customer access management by default, so responsibility access configurations for its responsibilities have no effect until you register the table. For more information, see [Register a custom relationship table with CSM framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/register-custom-relationship-table-cam.md). Household Member Relationship records give access through the Authorized Representative responsibility, not through responsibility access configurations. The Relationship Manager responsibility has built-in access that doesn’t come from these configurations.

## Procedure

1.  Navigate to **All** &gt; **Customer Service** &gt; **Customer** &gt; **Households**.

2.  Select a household.

3.  From the Household Team related list, select **New**.

4.  On the form, fill in the fields.

<table id="table_jb3_qpg_q5"><thead><tr><th>

Field

</th><th>

Definition

</th></tr></thead><tbody><tr><td>

Household

</td><td>

Household that the user is assigned to.

</td></tr><tr><td>

User

</td><td>

Employee selected to fulfill the role or responsibility.

</td></tr><tr><td>

Type

</td><td>

Defines the label for the relationship with the selected user. You can select the type from the list of related party configurations. **Note:** Starting with the Zurich release, the **Type** field is added to the Household Team Member form. For more information on how to populate the **Type** field for existing data, see [Populate the Type field in relationship tables using the fix script](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown).

</td></tr><tr><td>

Responsibility

</td><td>

Role or responsibility selected for this user.

</td></tr><tr><td>

Order

</td><td>

Specifies the sequence in which records are displayed, organized according to business preferences.

</td></tr></tbody>
</table>5.  Select **Submit**.


