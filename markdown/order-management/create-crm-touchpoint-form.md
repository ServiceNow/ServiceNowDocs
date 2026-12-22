---
title: Create new CRM touchpoint form
description: Field descriptions for the Create New CRM Touchpoint form.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/order-management/create-crm-touchpoint-form.html
release: australia
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Activity Management reference, Sales automation, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create new CRM touchpoint form

Field descriptions for the Create New CRM Touchpoint form.

<table id="table_bnp_nnl_33c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

System-generated unique identifier for the touchpoint record starting with the prefix CRMTPT.

</td></tr><tr><td>

Title

</td><td>

Descriptive name for the touchpoint. For example, Product demo session.

</td></tr><tr><td>

Type

</td><td>

Type of interaction the touchpoint represents. The available options are:-   None \(default\)
-   Discovery
-   Demo
-   Customer business review
-   Qualification
-   Solution review
-   Proposal review
-   Commercials
-   Technical win
-   Account check-in
-   Buying group check-in
-   Executive alignment
-   Renewal discussion
-   Adoption review
-   Business value assessment
-   Partner enablement
-   Sequence outreach
-   Other

</td></tr><tr><td>

Category

</td><td>

Category that classifies the type of touchpoint. The available options are:-   None \(default\)
-   Pre-Sales
-   Sales
-   Post-Sales
-   Partner

</td></tr><tr><td>

Associated entity

</td><td>

The table name of the CRM entity linked to the touchpoint, such as-   Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]
-   Account \[customer\_account\]
-   Lead \[sn\_lead\_mgmt\_core\_lead\]
-   Contact \[customer\_contact\]

</td></tr><tr><td>

Associated record

</td><td>

Record from the selected associated entity that is linked to the touchpoint, such as an opportunity record. The available options are based on the value set in the Associated entity field.

</td></tr><tr><td>

Primary channel

</td><td>

Primary communication channel used for the touchpoint. The available options are:-   None \(default\)
-   Email
-   Call
-   Meeting
-   In-Person
-   Social

</td></tr><tr><td>

State

</td><td>

Current state of the touchpoint. The available options are:-   Open \(default\)
-   In Progress
-   Complete
-   Canceled

</td></tr><tr><td>

Priority

</td><td>

Priority level of the touchpoint. The available options are:-   Low
-   Medium \(default\)
-   High

</td></tr><tr><td>

Account

</td><td>

This field is automatically set to the account of the Associated entity.

</td></tr><tr><td>

Contact

</td><td>

Drop-down list of contacts associated with the Account, available when the Account field is not empty. This field is automatically filtered to show the contacts associated with the Account.

</td></tr><tr><td>

Due date

</td><td>

Date and time by which the touchpoint activity should be completed.

</td></tr><tr><td>

Owner

</td><td>

User responsible for the touchpoint. This field is automatically set to the logged-in user.

</td></tr><tr><td>

Description

</td><td>

Optional additional details about the touchpoint.

</td></tr><tr><td>

Notes \(Private\)

</td><td>

Internal notes visible only to the touchpoint owner and team members with appropriate access.

</td></tr><tr><td colspan="2">

Closure Information

</td></tr><tr><td>

Outcome

</td><td>

Result of the touchpoint, recorded when it’s closed. The available options are: -   None \(default\)
-   Connected
-   Engaged
-   Follow-up Needed
-   Interested
-   Declined
-   Deferred
-   No-Response.

</td></tr><tr><td>

Started at

</td><td>

Date and time the touchpoint started.

 Must be on or before the completed at value when the touchpoint is saved as **Complete**. If this field is empty, it is automatically set to the current date and time when the touchpoint moves to **In Progress** state.

</td></tr><tr><td>

Completed by

</td><td>

User who completed the touchpoint.

 This field is set automatically when the touchpoint is completed.

</td></tr><tr><td>

Completed at

</td><td>

Date and time the touchpoint was completed.

 Must be on or before the current date and time. If this field is empty, it is automatically set to the current date and time when the touchpoint moves to **Complete** state.

</td></tr></tbody>
</table>**Note:**

-   The Account and Contact fields is set to read-only after you save the CRM Touchpoints.
-   The fields in the **Closure Information** section appear after you save the new CRM touchpoint form.

**Parent Topic:**[Activity Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/activity-management-reference.md)

**Related topics**  


[Create a CRM touchpoint](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/create-crm-touchpoint.md)

