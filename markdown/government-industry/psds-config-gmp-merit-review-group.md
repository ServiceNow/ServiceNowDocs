---
title: Configure a external \(merit\) review group in Grants Management
description: Configure a merit review group that can then be assigned to a single proposal during the intake/screening phase.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-gmp-merit-review-group.html
release: brazil
topic_type: task
last_updated: "2026-03-31"
reading_time_minutes: 1
breadcrumb: [Assign personas, roles, responsibilities, and groups, Foundation, Grants Management, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure a external \(merit\) review group in Grants Management

Configure a merit review group that can then be assigned to a single proposal during the intake/screening phase.

## About this task

Whenever a Review Group member is added, the users in that group are assigned to evaluate and score merit review tasks during the evaluation stage of the Proposal Playbook. If no specific Review Group is selected, all available Review Groups will appear in the **Conduct Merit Review** activity. Otherwise, only the selected Review Group will be shown. To configure a new group:

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **Resources** &gt; **Groups**, and select **New**.

2.  Enter a group name in the **Name** field.

3.  Select **Save**

4.  In the Group Members tab, select **Edit**.

5.  Add external reviewers as group members, then select **Save**.

    **Note:** Ensure that the group \(sys\_user\_group\) has the pps\_resource role. This can be added in the related list dropdown for the group record, or as a new record in the sys\_user\_group\_contains\_role table.


**Parent Topic:**[Assign user personas, roles, groups, and responsibilities in Grants Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-assign-user-roles-responsibilities.md)

