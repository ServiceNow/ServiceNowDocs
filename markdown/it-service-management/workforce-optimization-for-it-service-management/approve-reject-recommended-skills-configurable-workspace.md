---
title: Approve or reject recommended skills in Workforce Optimization for ITSM
description: Approve predicted skills if the skill is necessary for the agent to complete assigned tasks. If the skill doesn't apply to the agent, you can reject a skill.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/workforce-optimization-for-it-service-management/approve-reject-recommended-skills-configurable-workspace.html
release: brazil
product: Workforce Optimization for IT Service Management
classification: workforce-optimization-for-it-service-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Adding skills to agents' skill set, Skills Management, Workforce Optimization for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Approve or reject recommended skills in Workforce Optimization for ITSM

Approve predicted skills if the skill is necessary for the agent to complete assigned tasks. If the skill doesn't apply to the agent, you can reject a skill.

## Before you begin

**Important:** Starting with the Brazil release, Workforce Optimization for ITSM is being prepared for future deprecation. It will be hidden and no longer installed on new instances but will continue to be supported. For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support Knowledge Base.

Role required: skill\_manager

## About this task

The Predictive Intelligence application for skills displays the recommended skills on each agent's profile. The application uses sample incidents that the agent has worked on to recommend skills for an agent.

## Procedure

1.  Navigate to **All** &gt; **Workforce Optimization for ITSM** &gt; **Manager Workspace**.

2.  Select the coaching icon.

3.  Select the **Skills** tab.

4.  Approve or reject a skill that is recommended by Predictive Intelligence.

    1.  In the skill matrix, select **Recommended** to approve and recommend a skill for the user.
    2.  In the **Details** tab, review the request for skill approval, the sample incident resolutions that were used to predict the skill, and the activity stream.
        -   To approve a skill, select **Approve**. The skill is added to the agent and the lowest level for the skill is automatically associated with the added skill. The state for the request changes to **Approved** and the skill is added to the agent.
        -   To reject a skill, select **Reject**. The state for the request changes to **Rejected**. Predictive Intelligence doesn’t recommend the skill for the user again and the field changes to **Add**.
    3.  Select the more options \(\[Omitted image "ellipsis\_icon.png"\] Alt text: More options icon\) icon and select **Save**.
    The application assigns the skill to the user. If the assigned skill doesn’t have a skill level, the application adds the basic skill level to the user.


**Parent Topic:**[Adding skills to agents' skill set in Workforce Optimization for ITSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/workforce-optimization-for-it-service-management/adding-skills-agents-skillset-wfo-itsm.md)

