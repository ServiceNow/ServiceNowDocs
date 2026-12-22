---
title: Components installed with Advanced Approval Management
description: Several types of components are installed with activation of the Advanced Approval Management plugin \(com.sn\_adv\_appr\_mgmt\), including tables, scheduled jobs, and user roles.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/components-installed-advanced-approval-management-for-sales.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Advanced Approval Management reference, Configure, price, quote, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Components installed with Advanced Approval Management

Several types of components are installed with activation of the Advanced Approval Management plugin \(com.sn\_adv\_appr\_mgmt\), including tables, scheduled jobs, and user roles.

## Roles installed

<table id="table_yvf_2vh_g3c"><thead><tr><th>

Role title \[name\]

</th><th>

Description

</th><th>

Contains roles

</th></tr></thead><tbody><tr><td>

Approval rule admin\[sn\_adv\_appr\_mgmt.approval\_rule\_admin\]

</td><td>

Manages all aspects of approval workflows. Creates, updates, and deletes approval configurations, chains, approval trigger conditions, approval rules, and approval users and groups.

</td><td>

-   sn\_adv\_appr\_mgmt.approval\_rule\_writer
-   sla\_admin

</td></tr><tr><td>

Approval rule writer\[sn\_adv\_appr\_mgmt.approval\_rule\_writer\]

</td><td>

Creates, updates, and views approval configurations, approval chains, approval trigger conditions, approval rules, and approval users and groups. An approval rule writer can't delete approval-related items.

</td><td>

-   sn\_adv\_appr\_mgmt.approval\_rule\_viewer
-   sla\_manager

</td></tr><tr><td>

Approval rule viewer\[sn\_adv\_appr\_mgmt.approval\_rule\_viewer\]

</td><td>

Views approval configurations, approval chains, approval trigger conditions, approval rules, and approval users and groups.

</td><td>

-   sn\_sla\_definition\_read
-   canvas\_user

</td></tr><tr><td>

Approval request approver\[sn\_adv\_appr\_mgmt.approval\_request\_approver\]

</td><td>

Views approval steps and approves approval requests for which they are an approver.

</td><td>

-   sn\_adv\_appr\_mgmt.approval\_request\_viewer
-   approver\_user

</td></tr><tr><td>

Approval request writer\[sn\_adv\_appr\_mgmt.approval\_request\_writer\]

</td><td>

Creates and views approval requests.

</td><td>

-   sn\_adv\_appr\_mgmt.approval\_request\_viewer
-   sn\_adv\_appr\_mgmt.approval\_request\_submitter

</td></tr><tr><td>

Approval request submitter\[sn\_adv\_appr\_mgmt.approval\_request\_submitter\]

</td><td>

Submits only requests for approval. Requesters with this role can submit approval requests but can't change or recall the request, nor view the approval workflow interface.

</td><td>

sn\_adv\_appr\_mgmt.approval\_rule\_viewer

</td></tr><tr><td>

Approval request viewer\[sn\_adv\_appr\_mgmt.approval\_request\_viewer\]

</td><td>

Views approval requests.

</td><td>

sn\_adv\_appr\_mgmt.approval\_rule\_viewer

</td></tr></tbody>
</table>## Scheduled jobs installed

<table id="table_ej2_glz_q3c"><thead><tr><th>

Scheduled job

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Approval Reminder Daily Processor

</td><td>

Sends reminders to approvers to accept or reject an approval request.

</td></tr></tbody>
</table>## Tables installed

<table id="table_cwf_2vh_g3c"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Approval Configuration\[sn\_adv\_appr\_mgmt\_approval\_configuration\]

</td><td>

Details of an approval workflow entity, for example quotes that need approvals.

</td></tr><tr><td>

Approval Trigger Condition\[sn\_adv\_appr\_mgmt\_approval\_trigger\_condition\]

</td><td>

Conditions that trigger one or more approval requests. Conditions map to one or more approval rules.

</td></tr><tr><td>

Approval Rule\[sn\_adv\_appr\_mgmt\_approval\_rule\]

</td><td>

One or more approval rules associated to an approval trigger condition. Rules define steps in an approval process. A rule can have:-   Multiple users or groups
-   Dynamic approvers: Approvers determined at runtime from the approval request, based on approval rules that reference fields in the approval record or custom logic.

</td></tr><tr><td>

Approval Chain\[sn\_adv\_appr\_mgmt\_approval\_chain\]

</td><td>

A group of approval rules that run in a specified order sequentially. A chain can run one or more rules in sequence. Chains can run in parallel or sequentially.

</td></tr><tr><td>

Approval User\[sn\_adv\_appr\_mgmt\_approval\_user\]

</td><td>

A list of users who can approve requests.

</td></tr><tr><td>

Approval Group\[sn\_adv\_appr\_mgmt\_approval\_group\]

</td><td>

A list of groups that can approve requests.

</td></tr><tr><td>

Approval Reminder\[sn\_adv\_appr\_mgmt\_approval\_reminder\]

</td><td>

A list of reminder durations for an approval workflow entity.

</td></tr><tr><td>

Approval Rule Reminder\[sn\_adv\_appr\_mgmt\_approval\_rule\_reminder\]

</td><td>

A list of reminder durations for approval rules.

</td></tr><tr><td>

Approval Request\[sn\_adv\_appr\_mgmt\_approval\_request\]

</td><td>

The approval request records created when an approval request is submitted. Approval request numbers start with the prefix ARQ.

</td></tr><tr><td>

Approval Step\[sn\_adv\_appr\_mgmt\_approval\_step\]

</td><td>

The approval step records created for an approval request. The records contain the relevant approval rules, conditions, and chain details defined for an approval configuration. Approval step numbers start with APST. The Approval Step table extends the Task \[task\] table.

</td></tr><tr><td>

Approval Step Decision\[sn\_adv\_appr\_mgmt\_approval\_step\_decision\]

</td><td>

Records each approver's decision on an approval step.

</td></tr></tbody>
</table>**Parent Topic:**[Advanced Approval Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/advanced-approval-management-reference.md)

