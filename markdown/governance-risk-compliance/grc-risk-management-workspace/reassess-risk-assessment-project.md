---
title: Reassess a risk assessment project
description: Reassess a risk assessment project to assess any completed risk assessment project. It verifies that risks are reviewed and updated to reflect new insights or changing conditions, maintaining alignment with organizational goals.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-risk-management-workspace/reassess-risk-assessment-project.html
release: brazil
product: GRC: Risk Management Workspace
classification: grc-risk-management-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Risk assessment project, Use Risk Workspace, Risk Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Reassess a risk assessment project

Reassess a risk assessment project to assess any completed risk assessment project. It verifies that risks are reviewed and updated to reflect new insights or changing conditions, maintaining alignment with organizational goals.

## Before you begin

Role required: sn\_grc.business\_user, sn\_risk\_workspace.IT\_risk\_manager, and sn\_risk\_workspace.operational\_risk\_manager

**Note:** You must manually add the sn\_risk\_advanced.risk\_asmt\_project\_reader and sn\_risk\_advanced.ara\_assessor roles to sn\_grc.business\_user to perform assessments on the risk assessment project.

## Procedure

1.  Navigate to **All** &gt; **Risk** &gt; **Risk Workspace**.

2.  Select the list \[Omitted image "list-icon-riskworkspace.png"\] Alt text: List icon. icon.

3.  From the list, navigate to **Risk assessment projects**, and select **Completed**.

4.  Open the Risk assessment project that you want to reassess.

5.  Select **Reassess**.

    A Reassess project dialog box appears.If any assessable entity in the project already has another active risk assessment project in progress, you can't reassess the project, and the following message appears: `You can't reassess this project because an assessment is already in progress for this project.`

6.  Select the reason for reassessment and provide additional context in the Reassess project dialog box.

7.  Select **Confirm**.

    The risk assessment project is created and moves to the Scope Risk stage, with the details in the Define stage pre-filled from the previous assessment.

8.  To change the risk assessment project details, select **Redefine**.


## What to do next

[Assess Risk Projects in Stacked View](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/perform-assessment-on-risk-assessment-project.md)

**Parent Topic:**[Risk assessment project](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/risk-assessment-project.md)

