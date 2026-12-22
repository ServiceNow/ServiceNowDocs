---
title: Modify the priority rating for a finding or remediation task
description: Change the priority rating for a host vulnerable item, application vulnerable item, container vulnerable item, or remediation task in the Security Exposure Management Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/security-management/sem-modify-priority.html
release: australia
topic_type: task
last_updated: "2026-11-27"
reading_time_minutes: 2
breadcrumb: [Use, Unified Security Exposure Management, Security Operations]
---

# Modify the priority rating for a finding or remediation task

Change the priority rating for a host vulnerable item, application vulnerable item, container vulnerable item, or remediation task in the Security Exposure Management Workspace.

## Before you begin

Role required:

-   sn\_vul.vulnerability\_admin
-   sn\_vul.vulnerability\_analyst
-   sn\_vul\_container.vulnerability\_admin
-   sn\_vul\_container.vulnerability\_analyst

## About this task

You can manually change the priority rating for individual findings and remediation tasks when you need to override the priority assigned by a prioritization rule. The **Modify Priority** action is available on the record pages of host vulnerable items, application vulnerable items, container vulnerable items, and remediation tasks.

The action is available only when the findings table has an active prioritization calculator with at least one active prioritization rule, and only for findings in the **Open**, **Under Investigation**, or **Awaiting Implementation** state.

A manually assigned priority takes precedence over rule-based prioritization, so subsequent rule evaluations don't overwrite it.

**Note:** On the finding record page, the **Priority rating** field is read-only. Only vulnerability admins and vulnerability analysts have access to **Modify Priority**, which you use to change it.

## Procedure

1.  Navigate to **Workspaces** &gt; **Security Exposure Management Workspace** &gt; **List**.

2.  Open the finding or remediation task whose priority rating you want to change.

3.  Select **Modify Priority** from \[Omitted image "more-action-menu.png"\] Alt text: more optionmore option.

4.  In the **New Priority** field, select the new priority.

5.  In the **Justification Notes** field, enter the reason for the change.

6.  Select **Apply**.


## Result

The priority rating updates immediately. The system records the change as a manual update. It also adds a work note with the previous and new priority, the user who made the change, and your justification notes.

If you configured a remediation target rule to recalculate the target date when the priority rating changes, the date updates immediately. The date is recalculated based on that rule.

**Parent Topic:**[Using Unified Security Exposure Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/using-unified-security-exposure-management.md)

**Related topics**  


[Assigning priority ratings to findings using prioritization rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/sem-configure-prioritization-rules.md)

[Bulk edit form fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/sem-bulk-edit-request-exception-form.md)

