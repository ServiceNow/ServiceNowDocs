---
title: Assign a team member to an account
description: Assign a team member to an account by selecting an employee and their role or responsibility in the Customer Service Management \(CSM\) application. When a team member has the Account Manager responsibility, they can view account details and perform actions on behalf of the account.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/t\_AssignTeamMemberToAccount.html
release: brazil
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 2
breadcrumb: [Configure account teams, Create customer relationships, Configure accounts and contacts, Customer data, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Assign a team member to an account

Assign a team member to an account by selecting an employee and their role or responsibility in the Customer Service Management \(CSM\) application. When a team member has the Account Manager responsibility, they can view account details and perform actions on behalf of the account.

## Before you begin

Role required: One of the following roles:

-   sn\_crm\_foundation\_admin
-   sn\_crm\_foundation\_data\_manager
-   sn\_crm\_account\_relationship\_data\_manager
-   sn\_customerservice\_manager

**Note:**

-   Install the CRM Contributor User \(com.snc.csm\_contributor\_user\) plugin, which has been moved to App Store beginning with Australia release.
-   Starting with v2.6, the CSM Contributor User \(com.snc.csm\_contributor\_user\) plugin has been renamed to CRM Contributor User \(com.snc.csm\_contributor\_user\).

## About this task

Administrators can assign a team member to an account using the Account Team Members related list on the Responsibility Definition form. Similarly, customer service managers can assign team members to an account using the Account Team Members related list on the account or partner record.

## Procedure

1.  Navigate to **All** &gt; **Customer Service** &gt; **Customer** &gt; **Accounts** or **Partners**.

2.  Select an account.

3.  From the Account Team Members related list, select **New**.

    The account team member must have the sn\_customerservice.relationship\_agent role. If the CRM Contributor User plugin \(com.snc.csm\_contributor\_user\) is installed, the sn\_customerservice.relationship\_contributor role also works.

4.  On the form, fill in the fields.

<table id="table_jb3_qpg_q5"><thead><tr><th>

Field

</th><th>

Definition

</th></tr></thead><tbody><tr><td>

Account

</td><td>

Account that the user is assigned to. If you're assigning a user from an account or partner record, this field is automatically filled in. If not, you can select an account from the Accounts list.

</td></tr><tr><td>

User

</td><td>

Employee selected to fulfill the role or responsibility.**Note:** Starting with the Vancouver release, the External Organization Staff \[sn\_csm\_service\_organization\_external\_staff\] can be added as Account Relationship Managers through Account Team Members \(Account Staff Relationships\).

</td></tr><tr><td>

Type

</td><td>

Defines the label for the relationship with the selected user. You can select the type from the list of related party configurations.**Note:** Starting with the Yokohama release, the **Type** field is added to the Account Team Member form. For more information on how to populate the **Type** field for existing data, see [Populate the Type field in relationship tables using the fix script](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown).

</td></tr><tr><td>

Responsibility

</td><td>

Role or responsibility selected for this employee.

</td></tr><tr><td>

Order

</td><td>

Specifies the sequence in which records are displayed, organized according to business preferences.

</td></tr><tr><td>

Active

</td><td>

Indicates whether this team membership is currently in effect. **Note:** The default value is set to **True**.

If the active flag is **True**, access is granted through the relationship. However, if the active flag is **False**, no access is granted through the relationship. The **Start date** and **End date** fields don't change this field; set it yourself.

</td></tr><tr><td>

Start date

</td><td>

Date when the relationship is set to active.

</td></tr><tr><td>

End date

</td><td>

Date when the relationship ends or is closed.**Note:** If both dates are set, the end date must be later than the start date.

</td></tr></tbody>
</table>5.  Select **Submit**.


