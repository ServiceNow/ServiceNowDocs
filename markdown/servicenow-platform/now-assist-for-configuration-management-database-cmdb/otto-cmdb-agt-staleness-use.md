---
title: Remediate stale CIs with Otto
description: Review groups of stale CIs and apply a remediation option to each group with the CMDB Staleness Agent in the ServiceNow Otto panel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-staleness-use.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 2
keywords: [CMDB Staleness Agent, stale CI, CI remediation, Otto]
breadcrumb: [CMDB Staleness Agent, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Remediate stale CIs with Otto

Review groups of stale CIs and apply a remediation option to each group with the CMDB Staleness Agent in the ServiceNow Otto panel.

## Before you begin

The CMDB Staleness Agent must be active. For steps, see [Activate an AI agent or agentic workflow in AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activate-agent-workflow.md).

Role required: sn\_cmdb\_admin, sn\_cmdb\_editor, and now\_assist\_panel\_user

## About this task

The agent presents each group of stale CIs in the ServiceNow Otto panel. The weekly scheduled job applies an option only after you accept it for the group.

## Procedure

1.  Open CMDB success advisor and select **View insights** for Data Foundations.

    The Data Foundations advisor dashboard opens.

2.  On the **Stale CIs** card, select **Remediate with Otto**.

    If the action isn't available, the card displays a different action:

    -   If the agent is inactive and you have the sn\_cmdb\_admin role, the card displays **Review policies**.
    -   If you don't have the sn\_cmdb\_admin role, the card displays **Learn more**.
    -   If the ServiceNow Otto panel isn't activated or doesn't use premium chat, or you lack the now\_assist\_panel\_user role, the action is disabled and indicates the reason.
    The ServiceNow Otto panel opens a new conversation with the CMDB Staleness Agent.

3.  Respond to the first message from the agent.

    -   If the agent asks whether to walk through the stale CI remediation plans, confirm that you want to continue.
    -   If the agent summarizes the actions already taken, select whether to review the remaining groups or update settings.
4.  Review the card that the agent displays for the group.

5.  Select a remediation option for the group, or skip the group.

    The options depend on the group:

    -   Ready to retire: retire, or retire and archive.
    -   Refresh updated date: refresh.
    -   Attestation needed: create an attestation task.
    -   Manual review needed: create a retirement task.
    If you select an option, the agent displays a confirmation.

6.  Answer the question about automating the option for the group.

    If you answer yes, later runs apply the same option to new CIs in the group without review. If you answer no, new CIs in the group stay in review.

7.  Repeat steps 4 through 6 for each remaining group.


## Result

The agent summarizes the groups that you accepted and opens the stale CI remediation widget. The **CMDB Staleness Remediation DF Advisor Job** applies the accepted options when it runs.

## Utterances

The agent definition includes these sample prompts:

-   `Fix my stale CIs`
-   `Review my stale CIs`
-   `Remediate stale CIs`
-   `Clean up stale records in my CMDB`

