---
title: Assigning priority ratings to findings using prioritization rules
description: Prioritization rules help you determine which findings require the most immediate attention. They let you assign a Priority rating to a finding independently of its risk rating.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/sem-configure-prioritization-rules.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 9
keywords: [configure prioritization rules, priority rating]
breadcrumb: [Automating prioritization and triaging, Security Exposure Management workflow, Explore, Unified Security Exposure Management, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Assigning priority ratings to findings using prioritization rules

Prioritization rules help you determine which findings require the most immediate attention. They let you assign a **Priority rating** to a finding independently of its risk rating.

For example, you might have several findings with a Critical risk rating but want remediation teams to address findings affecting Windows servers first. You can create a prioritization rule that assigns a higher **Priority rating** to those findings, directing remediation teams to focus on them without changing their risk scores or risk ratings.

## When to use prioritization rules

Configure prioritization rules when remediation urgency needs to differ from what Risk rating alone indicates. For example:

-   **Coordinate remediation across teams**

    During a major security incident, your security team might need multiple infrastructure teams to address findings on the systems involved. You can assign these findings a P1 priority to bring them into a coordinated remediation effort.

-   **Distinguish findings by remediation ownership**

    Different teams have different remediation workflows and operational capacity. For example, findings affecting shared infrastructure might need to be addressed before findings affecting individual business-unit systems. You can assign different priority ratings based on the affected configuration items to help teams sequence their remediation work.

-   **Manage remediation backlogs**

    When a remediation team has a large backlog, it might need to focus on a particular category of findings first, such as findings affecting internet-facing assets. You can assign these findings higher priorities to help the team organize its remediation queue.


## How prioritization works

Prioritization rules evaluate findings against conditions that you define and assign one of six predefined priority ratings: P1 through P6. Unlike risk ratings, which are based on risk calculations, priority ratings reflect the remediation urgency established by your organization.

You can use attributes such as risk score, risk rating, affected configuration item, or other available fields to define the conditions. The priority rating itself is fixed to P1 through P6, but you determine the conditions under which each rating is assigned.

You can configure multiple conditions for a priority rating. For example:

-   Assign P1 to Critical findings affecting Windows servers.
-   Assign P2 to findings with a risk score greater than 90.
-   Assign P3 to findings with a risk score between 70 and 89.

Prioritization rules are optional. No prioritization calculators or rules are provided by default.

## Prioritization calculators and rules

A prioritization calculator contains the rules that the system uses to assign priority ratings to findings in a particular findings table. Create a separate calculator for each findings table that you want to prioritize:

-   Vulnerable Item
-   Application Vulnerable Item
-   Container Vulnerable Item
-   Test Result

Each calculator applies to only one findings table.

You can create multiple prioritization calculators for the same findings table to maintain different sets of rules for different requirements. However, only one calculator can be active for a findings table at a time. When you activate a calculator, the system automatically deactivates any other active calculator for that table.

Within a calculator, you can create one or more prioritization rules. Each rule specifies the conditions a finding must meet for the system to assign it a particular Priority rating.

You can define rule conditions by using a filter, a filter group, or a script.

When a calculator contains multiple rules, the **Order** field determines the sequence in which the system evaluates them. The system evaluates only active rules in the active calculator. When a finding meets a rule's conditions, the system assigns the Priority rating defined in that rule and doesn't evaluate the remaining rules.

For steps to create a prioritization calculator and add rules to it, see [Create prioritization calculators and rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sem-create-edit-prioritization-rules.md).

## When prioritization rules run

After you configure and activate a prioritization calculator, the system automatically evaluates its active rules in the following situations:

-   **When a finding is ingested**

    The system evaluates the finding against the active prioritization rules.

-   **When the risk score is recalculated**

    The system evaluates the finding again using its updated risk score. This applies whether you recalculate the risk score for an individual finding or in bulk.

-   **When you reapply a prioritization calculator**

    You can select **Reapply** to evaluate existing findings in the associated table against the rules in the calculator. The system creates a job to process the findings, and you can check the job status to see when processing is complete.


Risk rules always run before prioritization rules. This ensures that prioritization rules can use the latest risk score and risk rating when evaluating findings. Remediation target rules can then use the resulting priority rating to determine remediation timelines.

Prioritization rules aren't applied to closed findings.

**Note:** Only one prioritization calculator can be active for a given findings table.

When a prioritization rule changes a finding's priority, the system can also record the change in the finding's work notes. To enable this behavior, set the **sn\_sec\_calculator.risk\_score\_changes\_add\_worknote** system property to true. By default, this property is false. The work note identifies the prioritization calculator, the rule that caused the change, and the new priority rating.

## Manual priority overrides

Although prioritization rules assign priority ratings automatically, you might sometimes need to change a finding's priority based on additional context. For example, an analyst might identify a business impact that isn't reflected in the configured rule conditions.

In these situations, you can manually change the finding's priority rating. A manually assigned priority takes precedence over rule-based prioritization, so subsequent rule evaluations don't overwrite the manual value.

By default, a finding's **Priority rating** is empty until a prioritization rule or a user sets it. You can set the priority rating to **None** to show that you reviewed the finding and chose to give it no priority, instead of leaving it empty or assigning another value.

The **Modify Priority** action is available only when there is an active prioritization calculator with at least one active prioritization rule for the findings table and the finding is in the Open, Under Investigation, or Awaiting Implementation state. For steps, see [Modify the priority rating for a finding or remediation task](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sem-modify-priority.md).

Only users with the appropriate permissions, such as administrators and analysts, can manually change a priority. These users can make the change without an approval. Remediation owners can't change a priority.

You can also change the priority of multiple findings at once using bulk edit. You can select individual findings or update all findings associated with a remediation task. The same state requirements apply to bulk changes. If a selected finding is in a different state, change its state before updating its priority.

The system records manual priority changes in the finding's work notes, including who made the change and any notes entered during the update.

## Priority roll-up

In addition to assigning priority ratings to individual findings, you can roll up those ratings to their associated remediation tasks. This helps remediation teams understand the urgency of a task based on the findings it contains.

During priority roll-up, the remediation task receives the highest priority among its associated findings. For example, if a remediation task contains findings with priorities P2, P4, and P5, the remediation task receives P2.

Priority roll-up is performed by priority rating rollup calculators. The base system includes one for each findings table:

-   **Host Remediation Task Priority Rollup**: Rolls up the priority rating for all host findings in a remediation task.
-   **Application Remediation Task Priority Rollup**: Rolls up the priority rating for all application findings in a remediation task.
-   **Container Remediation Task Priority Rollup**: Rolls up the priority rating for all container findings in a remediation task.
-   **Compliance Remediation Task Priority Rollup**: Rolls up the priority rating for all compliance findings in a remediation task.

**Note:** The priority rating rollup calculators ship **Inactive** by default. An admin must activate the calculator for a table before priority rating values roll up to remediation tasks for that table.

The roll-up runs as a scheduled job every 15 minutes. This is the same scheduled job that processes risk roll-ups, so a change to a priority rating doesn't roll up to the remediation task immediately.

When the rollup calculator's **Target field** is set to **Priority rating**, the **Target table** choices are restricted to the four findings tables that support priority rating, and the **Basic** rollup option is hidden. Configure the rollup using the **Script** or **Advanced** option instead.

For more information, see [Vulnerability Response Rollup Calculators](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sem-vuln-rollup-calculator.md).

## Priority and remediation target rules

After a priority rating is assigned to a finding, you can use it to determine how quickly the finding must be remediated. Remediation target rules support **Priority rating** as a condition, allowing you to define different target dates for findings with different priority ratings.

For example, you might configure a shorter remediation timeline for P1 findings than for P3 or P4 findings. This lets you align remediation timelines with your organization's urgency requirements.

However, changing a finding's priority doesn't automatically recalculate its existing remediation target date. If you want a priority change to trigger recalculation, select **Priority rating** as one of the fields that trigger recalculation in the remediation target rule. When you do, the remediation target date updates as soon as the priority rating changes.

For more information, see [Recalculate a remediation target date](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/vulnerability-response/sem-recalculate-rt-date.md).

**Priority rating** is available in remediation target rules only for findings tables that have a prioritization calculator configured. You can't delete or deactivate a prioritization calculator while an active remediation target rule that recalculates the target date depends on it.

## Priority auditing

Priority changes aren't audited by default. If your organization requires an audit trail for priority field, you can enable auditing for the priority field.

**Parent Topic:**[Automating prioritization and triaging](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sem-automating-prioritization-triaging.md)

**Related topics**  


[Create prioritization calculators and rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sem-create-edit-prioritization-rules.md)

[Prioritizing vulnerabilities and other findings using roll-up calculators](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sem-prioritizing-vulnerabilities-other-findings.md)

[Modify the priority rating for a finding or remediation task](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sem-modify-priority.md)

