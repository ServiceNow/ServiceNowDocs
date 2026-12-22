---
title: Assign tasks to ServiceNow Arc
description: Use ServiceNow Arc to complete multi-step work, such as investigating incidents, creating reports, or coordinating updates across platforms. Combine skills, sub-agents, and connectors in a single request so Arc can complete the work from start to finish.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/assign-tasks-cowork.html
release: brazil
topic_type: task
last_updated: "2026-09-27"
reading_time_minutes: 2
keywords: [complex tasks, multistep tasks, skills, subagents]
breadcrumb: [Chats in Arc, Use, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Assign tasks to ServiceNow Arc

Use ServiceNow Arc to complete multi-step work, such as investigating incidents, creating reports, or coordinating updates across platforms. Combine skills, sub-agents, and connectors in a single request so Arc can complete the work from start to finish.

## Before you begin

The platforms the task uses, such as your ServiceNow instance, Microsoft 365, or GitHub, must be connected. For more information, see [Connectors in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/connectors-in-cowork.md).

Role required: sn\_app\_arc.user

## Procedure

1.  In the message box, describe the outcome you want, including the goal, the sources to use, and the format of the result.

    For example: Find my open P1 incidents, check each one for related changes in the last week, summarize the likely cause, and draft an update email to each assignment group.

    Arc determines the steps automatically, so describe the result, not the steps.

2.  To run a skill as part of the task, enter a slash followed by the skill name, such as `/plan-my-time`.

    Arc also uses skills automatically when your request matches a skill's description.

3.  To hand part of the work to a sub-agent, name the sub-agent in your request.

    For example: Use the researcher sub-agent to find the API documentation, and then use the build-fixer sub-agent to fix the failing test. Arc automatically routes work to a sub-agent when part of a task matches the sub-agent's purpose.

4.  To run the task on a schedule, include when it runs, such as every Monday at 9 a.m.

5.  To use a different model for this task, select one from the model list in the message box.

6.  Select the send icon.

7.  To follow the task, select **Kanban** in the sidebar.

8.  If Arc asks for approval or input, respond in the chat so the task can continue.

    Example request: Every Monday, summarize last week's P1 incidents, create a PowerPoint presentation with a slide per incident, and post the summary to my team's Teams channel.

    Arc processes this request in stages:

    1.  Queries ServiceNow for P1 incidents through the ServiceNow connector.
    2.  Assigns the analysis to the sn-analyst sub-agent.
    3.  Uses the pptx skill to create the presentation.
    4.  Asks for your approval before it posts to Teams through the Microsoft 365 connector.
    5.  Saves the request as a scheduled task that runs every Monday.

## Result

Arc runs each step of the task, using the required skills, sub-agents, and connectors. When the task is done, it moves to **Completed** on the **Kanban** board, and the results appear in the chat.

## What to do next

For better results with complex tasks:

-   Name specific sources, such as a ServiceNow table, a Microsoft SharePoint folder, or a GitHub repository.
-   State the output format, such as an email draft, a spreadsheet, or a slide per item.
-   For work you repeat, turn it into a custom skill.

**Parent Topic:**[Chats in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/chats-arc.md)

