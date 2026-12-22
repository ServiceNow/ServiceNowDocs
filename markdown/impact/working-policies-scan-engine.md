---
title: Create policies for Scan Engine
description: Policies let you determine how specific definition findings appear on analytics dashboards; you can ignore them completely or place them in a prioritized view.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/impact/working-policies-scan-engine.html
release: brazil
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 2
breadcrumb: [Customize Scan Engine definitions, Scan Engine properties, Activate Scan Engine and review settings, Guided Setup \(Legacy\), Configuring Impact, Impact]
---

# Create policies for Scan Engine

Policies let you determine how specific definition findings appear on analytics dashboards; you can ignore them completely or place them in a prioritized view.

## Before you begin

Role required: adminsn\_se.scan\_engine\_admin

You can choose to create policies that label these definition findings as:

-   **Acceptable as is**: Findings remain in the **Open Findings** table but are excluded from dashboard metrics, health score calculations, and prioritization views. They aren't automatically closed.
-   **Prioritize**: Findings appear in the **Prioritized findings** module on analytics dashboards.

## About this task

Policies and exceptions treat findings differently. Use the following table to decide whether to create a policy or submit an exception.

|Comparison|Policy|Exception|
|----------|------|---------|
|Created by|A user with the sn\_se.scan\_engine\_admin role creates the policy.|A developer submits the exception, and an approver approves or rejects it.|
|Applies to|A single finding, or every finding that meets a condition set on the definition.|An individual finding, at the finding levels allowed by the exception reason scope.|
|Effect on findings|With **Acceptable as is**, findings stay in the **Open Findings** table but are excluded from dashboards and the health score.|After approval, the finding is excluded from technical debt and no longer blocks form submission.|

## Procedure

1.  Navigate to **All** &gt; **Impact** &gt; **Platform Health** &gt; **Open Findings**.

2.  Select the short description for a finding to open the record to assign a policy.

3.  In the **Related Links** section, select **Create a policy for this finding**.

4.  Set the following fields to configure the policy.

<table id="table_ot3_tqp_zjc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

Auto-generated ID for the policy.

</td></tr><tr><td>

Active

</td><td>

Enable the policy to display in the **Finding Policies** page \(**All** &gt; **Impact** &gt; **Platform Health** &gt; **Finding Policies**\).

</td></tr><tr><td>

Status

</td><td>

Select one of the following: -   None: The policy is defined but not currently affecting findings
-   Acceptable as is: Exclude findings from metrics
-   Prioritize: Highlight the finding in dashboards


</td></tr><tr><td>

Order

</td><td>

Policies are evaluated in order lowest to highest. The first policy that matches a finding is applied; subsequent policies aren't evaluated for that finding. Lower order values have higher priority.

</td></tr><tr><td>

Reason for policy

</td><td>

Description of why the policy was created.

</td></tr><tr><td>

Original Finding

</td><td>

Leave this field blank to create a condition based policy. A condition based policy applies to every finding that meets the condition set on the definition.

</td></tr></tbody>
</table>5.  To create a condition based policy, leave the **Original Finding** field blank.

6.  Set the condition on the definition.

7.  Select **Submit**.

    When a policy is active, findings matching its criteria display its name in their **Policy** field. View all findings affected by a policy through the policy record's **Findings** related list, or navigate to **All** &gt; **Impact** &gt; **Platform Health** &gt; **Finding Policies** to manage all policies.

8.  Rescan to apply the condition based policy to matching findings.


**Parent Topic:**[Customize Scan Engine definitions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/view-modify-scan-engine-properties.md)

