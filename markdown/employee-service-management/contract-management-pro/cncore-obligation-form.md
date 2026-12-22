---
title: Obligation form
description: The obligation form provides the details to create or modify an obligation record in Obligation Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/contract-management-pro/cncore-obligation-form.html
release: australia
product: Contract Management Pro
classification: contract-management-pro
topic_type: reference
last_updated: "2026-11-19"
reading_time_minutes: 5
keywords: [Recurring obligation task, Recurring schedule]
breadcrumb: [Reference, Contract Management Pro, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Obligation form

The obligation form provides the details to create or modify an obligation record in Obligation Management.

<table id="table_jb1_f2v_rcc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

An auto-generated unique number for the obligation record.

</td></tr><tr><td>

Contract

</td><td>

Unique number of the contract repository record.

</td></tr><tr><td>

Name

</td><td>

Name of the obligation.

</td></tr><tr><td>

Category

</td><td>

Category of the obligation. The available values are:-   Operational or service delivery
-   Legal
-   Commercial
-   Compliance
-   Governance

</td></tr><tr><td>

Subcategory

</td><td>

Subcategory of the obligation.The available values depend on the selected category.

</td></tr><tr><td>

Active

</td><td>

Option to activate the obligation.If a recurring schedule has been defined for obligation tasks, activating the obligation creates obligation tasks based on the defined schedule.

</td></tr><tr><td>

Approver group

</td><td>

Group whose members have appropriate permissions to approve or reject an obligation task.

</td></tr><tr><td>

Approver

</td><td>

Member of the approver group assigned to approve the obligation tasks.

</td></tr><tr><td>

Task assigned to

</td><td>

User to whom the obligation tasks will be assigned by default. This value can be overridden by assigning a user after the obligation task is created. A notification email is sent to the assigned user.

</td></tr><tr><td>

Start date

</td><td>

Date from which the obligation is in effect.

</td></tr><tr><td>

End date

</td><td>

Date on which the obligation ends.

</td></tr><tr><td>

Instructions

</td><td>

Actions that must be performed as part of the obligation.

</td></tr><tr><td>

Description

</td><td>

Extract from the contract that describes the obligation.

</td></tr><tr><td>

Schedule type

</td><td>

Schedule type of the obligation tasks.-   **Adhoc**

Obligation must be fulfilled one time or at irregular intervals. You must create obligation tasks manually.

-   **Recurring**

Obligation must be fulfilled regularly at a defined interval. Obligation tasks are automatically created based on the interval specified in the **Repeats** field and according to the value in the **Task creation lead time \(days\)** field.


</td></tr><tr><td>

Repeats

</td><td>

This field appears only when **Recurring** is selected from the **Schedule** field.

 **Note:** For monthly or yearly repeats, the first obligation task is due on the selected date and recurring obligation tasks are due on the same day of the month or year as the initial value. For example, if you select 2024-08-10 as the **Due date** value, the first obligation task will be due on the 10th of August 2024 and the subsequent tasks will be due on the 10th day of the month in the specified interval or on that date every year. If you select the 31st day of a month as the **Due date** value, the obligation tasks for months with less than 31 days will be due on the last day of that month.

 The available values are:

-   **Daily** - Obligation tasks are created daily and are due every day between the start date and end date of the obligation record.
-   **Weekly** - Obligation tasks are created every week. The value in the **Repeats** field that appears when this value is selected determines the days of the week when the obligation tasks should be fulfilled.
-   **Monthly** - Obligation tasks are created one time a month and are due on the day of the month specified in the **Due date** field that appears when this value is selected.
-   **Every three months** - Obligation tasks are created every three months and are due on the day of the month specified in the **Due date** field that appears when this value is selected.
-   **Every six months** - Obligation tasks are created one time every six months and are due on the day of the month specified in the **Due date** field that appears when this value is selected.
-   **Yearly** - Obligation tasks are created one time a year, with the first obligation task due on the selected date and recurring obligation tasks due on the same date every year.

</td></tr><tr><td>

Task creation lead time \(days\)

</td><td>

This field appears only when **Recurring** is selected from the **Schedule** field. It determines the number of days before the task’s due date when the obligation tasks should be automatically created.

</td></tr></tbody>
</table>**Parent Topic:**[Contract Management Pro reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-ref.md)

**Related topics**  


[Components installed with Contract Management Pro]()

[Components installed with Contract Workspace]()

[Components installed with Analytics Pack for Contract Management Pro]()

[Contract request State and Contract document status in Contract Management Pro]()

[Amendment and renewal interaction messages]()

[Signatory roles]()

[Clause Variation form]()

[Contract Configuration form]()

[Properties installed to configure expiry notifications]()

[Properties installed to configure contracts integrations]()

[Expiring Contracts Condition form fields]()

[Action assignment form]()

[UFX Add on Event mapping form]()

[Obligation Management notifications]()

[Contract Analysis Playbook form]()

[Contract analysis playbook tool messages]()

[Contract request ticket page actions]()

[Default availability of out-of-the-box record producers]()

[Contract Management Pro glossary]()

[Contract Management solutions]()

