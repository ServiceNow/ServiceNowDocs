---
title: Plan and execute recall campaign phases and sub-phases using ServiceNow Otto
description: Plan and execute recall campaign phases and sub-phases AI agent enables product recall campaigns to generate and manage phase.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/manufacturing/mco-plan-and-execute-recall-campaign-phases-and-subphases.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Create a campaign, Recall management, MCO workspace, Use, Manufacturing Commercial Operations]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Plan and execute recall campaign phases and sub-phases using ServiceNow Otto

Plan and execute recall campaign phases and sub-phases AI agent enables product recall campaigns to generate and manage phase.

## Before you begin

Role required: sn\_rcl\_claim\_mgmt.recall\_manager and sn\_rcl\_claim\_mgmt.recall\_phase\_owner

The Product Recall Phase Planning skill must be active. If the skill is inactive, the Plan and Execute Recall Campaign Phases and Sub-phases AI agent can't run.

## About this task

The Plan and Execute Recall Campaign Phases AI agent generates and manages recall campaign phase plans based on user inputs, asset and parts data, and regulatory conditions. It supports plan creation, updates, approvals, execution, and knowledge graph integration for phases and sub-phases.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace** &gt; **Lists** &gt; **Recall Management** &gt; **Phases &amp; Sub-phases**.

2.  Select the ServiceNow Otto icon \[Omitted image "icon-ai-sparkle.png"\] Alt text: to launch the ServiceNow Otto panel.

3.  Submit a request to create phases for my recall campaign.

    If the Product Recall Phase Planning skill isn't active, the agent displays a message asking you to contact your administrator to activate the skill.

    The orchestrator activates the Plan and Execute Recall Campaign Phases and Subphases AI Agent, prompting you to proceed with the creation of the phases and subphases.

4.  The agent prompts you to choose one of the **In progress recall campaigns** for which require phases and subphase planning.

5.  The agent reviews the recall campaign, which is selected.

    The agent displays existing phases and sub-phases on the recall campaign. It prompts you to confirm whether draft phases should be cancelled and their associated assets included in the new plan.

    **Note:**

    The agent doesn't update an existing phase hierarchy. If you change the phase requirements for a campaign that already has phases, the agent cancels the draft phases and creates a new phase hierarchy. For example, adding a sub-phase to an existing phase triggers this behavior. Impacted assets are removed from the cancelled phases in the background, so they might stay associated with those phases for a short time.

    The agent checks if a plan exists. Also, it provides the list on what basis the phases can be organized.

6.  Submit the list on which you want to organize the phases.

    The agent validates the request. The agent prompts you to confirm the request. The agent provides the phase plan options.

7.  Select a plan from the options to add a subphase level plan.

    Before you approve the plan, you can modify it by adding sub-phases, merging phases, or removing phases. After you approve the plan, the system creates the phases and sub-phases and assigns eligible impacted assets to the newly created phases.

    The recommendation score shows how well the option matches your requirements.

    The agent generates a phased roll-out list with phases and subphases. All phases and subphases are displayed.


**Parent Topic:**[Create a campaign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/manufacturing/mco-rc-my-campaigns.md)

**Related topics**  


[Recall a campaign phase](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/manufacturing/mco-recall-campaign-phases.md)

