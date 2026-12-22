---
title: Architecture of the CMDB Staleness Agent
description: The agent retrieves the stale CI overview, presents each group, records the option that you accept, and offers to automate the option.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-staleness-workflow.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-12-04"
reading_time_minutes: 3
keywords: [CMDB Staleness Agent, stale CI, architecture, AI agent tools]
breadcrumb: [CMDB Staleness Agent, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Architecture of the CMDB Staleness Agent

The agent retrieves the stale CI overview, presents each group, records the option that you accept, and offers to automate the option.

## Stages

1.  The agent retrieves the stale CI overview. The overview contains the total stale CI count and a summary of the actions that the weekly job already processed. The overview also contains up to four groups to review: ready to retire, refresh updated date, attestation needed, and manual review needed.
2.  The agent opens the conversation.
    -   If the job processed no stale CIs, the agent greets you and asks whether to walk through the remediation plans. After you agree, the agent summarizes the stale CIs with one line for each group.
    -   If the job processed stale CIs, the agent summarizes the actions taken and opens the stale CI remediation widget. The agent then asks whether to review the remaining groups or update settings. If you update settings, the agent opens the staleness settings widget and the conversation ends.
3.  For each group, the agent displays the group card and retrieves the remediation options for the group. For the ready to retire group, the agent also explains the difference between retiring and archiving CIs.
4.  The agent asks which option to apply to the group. You can also skip the group.
5.  If you accept an option, the agent marks the CIs that are in review in the group as accepted with that option and displays a confirmation. The agent then asks whether to automate the option for future CIs in the group.
6.  If you answer yes, the agent saves the automation preference. If you answer no, the agent saves nothing.
7.  After the last group, the agent summarizes the groups that you accepted and mentions the next scheduled cycle. The agent then opens the stale CI remediation widget and asks whether to continue with anything else.

Behind these stages, the weekly scheduled job completes the remediation:

-   Assessment: The job assesses CIs against the staleness threshold of each CI class. The job saves each stale CI in a group with a recommended remediation.
-   Resolution: The job applies the option that you accepted for each CI. A refresh updates the last updated date of the CI. Retirement, archive, attestation, and retirement approval requests go to Data Manager. The job skips a CI whose last update is newer than the staleness threshold.
-   Automation: For groups that you set to automate, the job applies the saved option without review.

The staleness settings of each CI class control the thresholds. For the settings, see [Settings that affect grouping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-staleness-workflow.md).

## Tools

The agent calls these tools.

|Tool|Description|
|----|-----------|
|Get Stale CI Overview|Retrieves the total stale CI count, the groups that await review, and a summary of the actions that the weekly job already processed.|
|Get Group Remediation Card|Retrieves the heading, CI count, description, and filtered list link of one group.|
|Get Remediation Options|Retrieves the remediation options for a group and an explanation for groups that have one.|
|Execute Group Remediation Action|Marks the CIs that are in review in a group as accepted with the option that you select.|
|Show Remediation Confirmation|Displays a confirmation message after you accept a group.|
|Set Remediation Automation Preference|Saves whether the weekly job applies the selected option to future stale CIs in the group without review.|
|Open Stale CI Remediation Widget|Opens the stale CI remediation widget in the interactive view.|
|Open Staleness Settings Widget|Opens the staleness settings widget in the interactive view.|

