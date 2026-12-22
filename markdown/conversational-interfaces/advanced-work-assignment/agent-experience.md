---
title: Agent Inbox controls
description: Control certain elements of the agent experience in Agent Workspace. Define the agent presence \(availability\) states and the work item rejection reasons used by agents to decline work assignments in their Agent Workspace inbox.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/conversational-interfaces/advanced-work-assignment/agent-experience.html
release: brazil
product: Advanced Work Assignment
classification: advanced-work-assignment
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Explore, Advanced Work Assignment, Manage people and work, Conversational Interfaces]
category: translation-type:source
solution_area: Platform
solution_area_id: SOLU014
---

# Agent Inbox controls

Control certain elements of the agent experience in Agent Workspace. Define the agent presence \(availability\) states and the work item rejection reasons used by agents to decline work assignments in their Agent Workspace inbox.

## Agent presence states



\[Omitted image "agent-availability.png"\] Alt text: Agent Workspace inbox availability states.

AWA admins can define the presence states that agents choose in their inbox to indicate their availability. The default states are

-   Available: Solid green bubble indicates that the agent is available to receive work.
-   Away: Solid yellow bubble indicates that the agent is not available to receive work.
-   Offline: Solid grey bubble indicates that the agent is not available to receive work.

AWA developers with the awa\_integration\_user role can also use JavaScript or REST APIs to get or set agent presence and agent channel availability. For more information, see

-   [Agent Presence API \(REST APIs\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/agent-api.md)
-   [Agent - Global \(JavaScript APIs\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/server-api-reference/c_AgentAPI.md)

## Agent rejection controls

AWA admins can give agents the option to reject work assignments and specify the reason for rejecting it. The **Reject** button displays on work assignment cards. When an agent rejects an assignment, a pop-up window enables the agent to select a reason for declining the work item.

