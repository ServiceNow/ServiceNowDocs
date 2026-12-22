---
title: Defining your own service level agreements \(SLAs\) using remediation target rules
description: Remediation target rules set the expected time frame for addressing findings, similar to how service level agreements \(SLAs\) set deadlines for fixing vulnerabilities. You can also send notifications to users and groups when target dates are approaching and when they are past due.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/sem-defining-your-own-sla.html
release: brazil
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 9
breadcrumb: [Automating prioritization and triaging, Security Exposure Management workflow, Explore, Unified Security Exposure Management, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Defining your own service level agreements \(SLAs\) using remediation target rules

Remediation target rules set the expected time frame for addressing findings, similar to how service level agreements \(SLAs\) set deadlines for fixing vulnerabilities. You can also send notifications to users and groups when target dates are approaching and when they are past due.

For example, an asset containing PCI \(Payment Card Industry\) data, such as credit card information, may require vulnerabilities to be resolved within 30 days. This requirement aligns with the PCI DSS \(PCI Data Security Standard\). You can create remediation target rules by specifying:

-   **The remediation target**: The deadline by which the vulnerability must be fixed.
-   **The reminder target**: The date when reminders should start.
-   **The reminder and notification recipients**: Who should be notified if the findings exceed the reminder or remediation target dates without being fixed.
-   **The recalculation trigger**: The field or fields that, when changed on a finding, cause the system to recalculate the remediation target \(RT\) date. You can select one or more of the available fields, such as **Risk rating**, **Priority rating**, and **Assignment group**.

Vulnerability analysts and managers can view the remediation target date in the findings form and list views, provided the findings aren't in Deferred, Resolved, or Closed states. Remediation target rules are evaluated during import and re-evaluated if a finding is reopened.When recalculation is on, a change to a configured trigger field also recalculates the date from the time of that change. For more information, see [Recalculate a remediation target date](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/vulnerability-response/sem-recalculate-rt-date.md) and [Examples of recalculating a remediation target date](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/vulnerability-response/sem-recalculate-rt-date-examples.md).

In the findings list view, the remediation target dates are color-coded with dots:

-   **Green**: Findings that haven’t reached their notification date.
-   **Orange**: Findings approaching the remediation target date.
-   **Red**: Findings past the remediation target date.

A summary email is sent for each remediation target rule when one or more findings are either approaching their remediation target date or have passed it.

## Recalculation of remediation target date

As an administrator you can configure how the system recalculates the remediation target date when a selected field on a finding changes. You can configure the following fields to trigger recalculation:

-   Risk rating
-   Priority rating
-   Assignment group

-   Under normal conditions, the system calculates the RT date as:

    **Existing RT date** = **Target from \(date\)** + **Target \(days\)**

-   When a configured trigger field changes, the system can calculate a new RT date using the following formula. The selected recalculation option determines whether this new date replaces the existing RT date.

    **Recalculated RT date** = **Field change time** + **Target \(days\)**

    **Field change time** is the timestamp when the trigger field last changed. Target \(days\) is based on the remediation target rule that matches the finding's updated values.


The following table describes how each recalculation option applies to the RT date for the supported trigger fields.

<table id="table_ogs_hbs_3hc"><thead><tr><th>

Trigger Field

</th><th>

Recalculation option

</th><th>

Description

</th></tr></thead><tbody><tr><td rowspan="3">

Risk rating

</td><td>

Apply new target date

</td><td>

Updates the Remediation Target date to: Field change time + Target \(days\) based on the rule that matches the finding’s updated values.

</td></tr><tr><td>

Apply new target date, or keep existing if earlier

</td><td>

Compares the existing RT date with Field change time + Target \(days\) and applies the earlier date.

</td></tr><tr><td>

Apply new target date only if the Risk rating value increased

</td><td>

If the risk increases: Compares the existing RT date with Field change time + Target \(days\) and applies the earlier date. If the risk decreases: Compares the existing RT date with Field change time + Target \(days\) and applies the later date.

</td></tr><tr><td rowspan="3">

Priority rating

</td><td>

Apply new target date

</td><td>

Updates the Remediation Target date to: Field change time + Target \(days\) based on the rule that matches the finding’s updated values.

</td></tr><tr><td>

Apply new target date, or keep existing if earlier

</td><td>

Compares the existing RT date with Field change time + Target \(days\) and applies the earlier date.

</td></tr><tr><td>

Apply new target date only if the Priority rating value increased

</td><td>

If the priority increases, which means that it becomes more urgent, for example from P3 to P2: Compares the existing RT date with Field change time + Target \(days\) and applies the earlier date.If the priority decreases: Compares the existing RT date with Field change time + Target \(days\) and applies the later date.

</td></tr><tr><td rowspan="2">

Assignment group

</td><td>

Apply new target date

</td><td>

Updates the Remediation Target date to: Field change time + Target \(days\) based on the rule that matches the finding’s updated values.

</td></tr><tr><td>

Apply new target date, or keep existing if earlier

</td><td>

Compares the existing RT date with Field change time + Target \(days\) and applies the earlier date.

</td></tr></tbody>
</table>You can add more than one trigger field to a remediation target rule and select a separate recalculation option for each field. When trigger fields change, the system applies only one recalculation option:

-   If the fields change at different times, the system uses the option of the field that changed most recently.
-   If the fields change at the same time, for example in a single update, the system uses the option of the field with the highest precedence. The order of precedence is **Risk rating** &gt; **Priority rating** &gt; **Assignment group**. In the rule form, this is the lowest order number, so **Risk rating** wins.

For examples, see [Examples of recalculating a remediation target date](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/vulnerability-response/sem-recalculate-rt-date-examples.md).

For configuration steps, see [Recalculate a remediation target date](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/vulnerability-response/sem-recalculate-rt-date.md).

## Deactivating or deleting remediation target rules

-   **Deactivating a rule**: When a rule is deactivated, the current remediation target dates for the findings it was applied to are cleared. If a finding meets the criteria of any active rule, that rule is applied; otherwise, the finding has no target date and its status is set to "No Target."
-   **Deleting a rule**: When a rule is deleted, the remediation target date and related fields on closed, deferred, or resolved findings are preserved. For non-closed findings, these fields are cleared, and any dependent rules are reapplied.

## Remediation target rule scenario

When multiple remediation target rules apply to the same findings, the most restrictive rule is used.

Remediation targets are calculated from the **Target from \(date\)**. The default value remains **Last opened date**. For test results, you can also select date fields such as **First seen**, **Last seen**, and **Last pass**. For more information, see [Remediation target rule fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/vulnerability-response/sem-rt-rules-fields.md).

For example, if a finding meets the conditions for two remediation target rules:

Scenario: Finding last opened on 03/01/2018 at 10:00:00.

-   Rule 1: Last opened on 03/07/2018; remediation target is 15 days since it was last opened; calculated remediation target date is 03/16/2018 10:00:00.
-   Rule 2: Last opened on 03/10/2018; remediation target is 10 days since it was last opened; calculated remediation target date is 03/11/2018 10:00:00.

In this scenario, Rule 2 applies to the finding because it has the more restrictive date \(10 days since the finding was last opened, compared to 15 days\).

**Note:** Remediation targets are calculated from the "Last Opened" date plus the specified number of days \(measured in 24-hour increments\).

## About the Evaluate and notify remediation targets scheduled job

**Evaluate and notify remediation targets** job runs once daily at 4:00:00.

It processes all active rules, starting with those that have the earliest remediation target dates. The job evaluates findings that:

-   Aren't in a Closed, Deferred, or Resolved state.
-   Have no remediation target date.
-   Have a remediation target date later than the date specified in the rule.

If a finding lacks a remediation target date, the job adds one. If a rule results in an earlier date than the one in the record, the job updates the existing target date. It also updates the **Remediation target** and **Remediation status** fields in the findings form.

Once the job runs, any applicable notifications are sent. The job clears the remediation fields on the finding and stops sending notifications.

**Note:** The **sn\_sec\_wf.evaluate\_targetmissed\_records** property controls whether findings already marked as `Target Missed` are included when remediation target rules are evaluated. The property is true by default, so Target Missed findings are evaluated. To exclude them, set the property to false. Excluding Target Missed findings can improve the performance of the evaluation when you have a large number of them.

## Reapplying remediation target rules

When you modify a remediation target rule, use the **Reapply** button on the Remediation target rules list page to rerun the changed rules on all active Open findings, excluding those in the Closed, Deferred, or Resolved states. Depending on the number of findings, this process may take some time.

**Note:**

-   If the **Evaluate and notify remediation targets** job is running, you can’t initiate a reapply process. However, if a reapply process is already running and the scheduled job is triggered, they run in parallel.
-   As a vulnerability admin or analyst, you can obtain the latest remediation target date for selected findings in the Security Exposure Management Workspace. This method is more efficient than running the remediation target rules for all findings in the classic UI, which can be time-consuming.

**Parent Topic:**[Automating prioritization and triaging](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sem-automating-prioritization-triaging.md)

**Related topics**  


[Configuring remediation target rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sem-configure-remediation-target-rules.md)

