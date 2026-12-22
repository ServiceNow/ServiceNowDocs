---
title: Resolve de-duplication tasks with AI
description: ServiceNow Otto recommends resolutions for duplication tasks by automating the choices that a user would typically make. ServiceNow Otto makes recommendations for the main CI, attribute relationship, and related item values to merge, and duplicate CI actions to perform. The process enhances accuracy and greatly reduces the time and effort needed to address CI duplication.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/na-cmdb-skill-dupe-task-resolution.html
release: australia
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 5
breadcrumb: [ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Resolve de-duplication tasks with AI

ServiceNow Otto recommends resolutions for duplication tasks by automating the choices that a user would typically make. ServiceNow Otto makes recommendations for the main CI, attribute relationship, and related item values to merge, and duplicate CI actions to perform. The process enhances accuracy and greatly reduces the time and effort needed to address CI duplication.

## Before you begin

The de-duplication task resolution assistant skill used in this process is supported starting with the Australia release.

**Important:** Beginning with the December 2026 release, this generative AI skill is turned OFF by default.

You must activate the skill in **AI Skill Kit**. For instructions, see [Activate a skill in AI Skill Kit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activate-skill.md).

After you upgrade, the skills, agents, and workflows that you haven't modified are inactive. Assets that you modified keep their current state.

Role required: sn\_cmdb\_user and cmdb\_dedup\_admin

## About this task

The skill uses optimal strategies to determine how best to remediate. The skill does not perform remediation actions, but displays the recommended actions and the reasoning behind them. You have the option to modify any suggestion and then perform remediation.

**Important:** After remediating duplicates, be sure to fix the issue in the data source that generated the duplicate CIs and review downstream CIs. If the issue remains, the source will continue to generate duplicates.

This procedure describes how you can manually access the skill. In addition, any agentic workflow can use the skill.

## Procedure

1.  Navigate to **All** &gt; **Configuration** &gt; **Identification/Reconciliation** &gt; **De-duplication Tasks**.

2.  Open the de-duplication task to remediate and on the task form, select **Remediate**.

3.  In the Remediate popup, select **Use the Duplicate CI Remediator \(AI\)** and then select **Next**.

    The Reconcile Duplicate Task page displays the following sections:

    -   **A: Remediation steps that the skill evaluated**

        The skill precisely follows the sequence of manual remediation steps, presents the identical tabs that appear during manual de-duplication, and then goes directly to the final **Review and Confirm** tab.

        **Tip:** When you select one of the tabs, the selected de-duplication step page opens — exactly the page that you work in while performing the step manually as described in [Remediate a de-duplication task \(manual\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/reconcile-dup-task.md).

    -   **B: Summary section: Editable summaries of the proposed remediation steps**

        For any step in this section, select the down-arrow to expand and review the actions that the skill recommends. If you modify a proposed action, the reports in the Review and Confirm section immediately update to show the changes that would happen to CI data.

    -   **C: Review and Confirm section**

        The reports in this section are identical to the reports you see when you remediate manually. The reports display the number of changes and the tabs list the details of changes that would result with the currently proposed remediation actions. The reports are updated whenever you make changes to the proposed actions in the Summary section.

    \[Omitted image "na-cmdb-skill-dupe-task-res-assist.png"\] Alt text: Proposed remediation actions.

4.  In the Summary section, review each recommendation in turn and assess whether to accept the recommended actions or modify them.

    See the example of reviewing the recommended attribute merges.

    **Important:** **Unique to main CI:** Each subsequent step depends on the selected main CI. If you change the main CI, then the Now Assist skill cannot proceed and you must perform remediation manually. None of the remaining steps \(merge attribute values, merge relationships, merge related items, and determine duplicate Cl actions\) have dependencies like main CI selection. You can therefore make changes and still proceed with the Now Assist process.

    The following caution appears if you change the main CI:

    \[Omitted image "na-cmdb-skill-dupe-change-main-ci.png"\] Alt text: Warning that changing the Main CI cancels the AI process.

5.  After you determine that all recommended actions are correct, select **Submit** and then select **Proceed** in the confirmation popup.

    \[Omitted image "na-cmdb-skill-dupe-task-confirm.png"\] Alt text: Proceed with remediation.

    The system performs all remediation actions. The skill updates the Remediate Duplicate Task form with the `Closed Complete` value for **State** and documents all changes in the **Work notes**.


## Example: Review, maybe modify, and confirm recommended attribute merges

This example follows your work to determine whether the recommended attribute merges are the optimal choices. You will use a similar process for each of the other steps in the remediation process. For more information on the manual steps, see [Remediate a de-duplication task \(manual\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/reconcile-dup-task.md).

1.  Expand the **Merge Attribute Values** step to view the reasoning that led to the recommendations.

    \[Omitted image "na-cmdb-mng-dupe-attr-select.png"\] Alt text: Start the process of reviewing the attribute merge recommendations.

2.  To view the merge recommendations, select the **Merge Attribute Values** tab.

    \[Omitted image "na-cmdb-select-merge-attr-tab.png"\] Alt text: View the merge recommendations.

3.  Use your experienced judgment to evaluate whether the recommendations are the best choices and accept or modify the recommended merge values. Proceed to the next step when you have reviewed and possibly modified each recommendation.

4.  Review, assess, and update each step in turn.

    \[Omitted image "na-cmdb-skill-dupe-task-summary.png"\] Alt text: Be sure to verify or update the AI recommendations in the remaining remediation steps.


**Note:** The **Reasoning** text that the skill displays is not updated when you make a change to any recommended step.

## Duplicate CI Actions

After merging duplicate CIs to the main CI, you can do the following with the duplicate CIs.

|Option|Description|
|------|-----------|
|Delete|Delete the duplicate CIs along with referencing records.|
|Set attributes to custom values|Modify identification inclusion rules for this class in CI Class Manager to prevent custom marked duplicate CIs from appearing again as duplicates.|
|Retire and archive|Retire and archive duplicate Cis per their class retirement policies.|

## What to do next

**Important:** After remediating duplicates, be sure to fix the issue in the data source that generated the duplicate CIs and review downstream CIs. If the issue remains, the source will continue to generate duplicates.

**Related topics**  


[ServiceNow Otto panel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/now-assist-panel-overview.md)

[Duplicate CIs remediation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/de-duplication-tasks.md)

[Detecting duplicate CIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/id-detect-dup-ci.md)

[View CMDB Health Dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/c_MonitorCMDBHealth.md)

