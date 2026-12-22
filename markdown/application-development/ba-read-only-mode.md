---
title: Read-only mode in Build Agent and Autonomous Engineer
description: Assign the read-only role to users who should use Build Agent and Autonomous Engineer to investigate, analyze, and plan without making changes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ba-read-only-mode.html
release: brazil
topic_type: concept
last_updated: "2026-11-30"
reading_time_minutes: 2
keywords: [Build Agent, read-only role, Read mode, Agent mode, access, ServiceNow Studio, ServiceNow IDE, ServiceNow Otto, AI Agents, generative AI, agentic AI]
audience: administrator
breadcrumb: [Explore, Build Agent, Build, AI Workflow Factory Prime, Agentic app development, Building applications]
solution_area: Platform
solution_area_id: SOLU014
category: AI-assisted application development
---

# Read-only mode in Build Agent and Autonomous Engineer

Assign the read-only role to users who should use Build Agent and Autonomous Engineer to investigate, analyze, and plan without making changes.

## How the read-only role works

The read-only role restricts users in Build Agent and Autonomous Engineer. It doesn't grant access to ServiceNow Studio, the ServiceNow IDE, or Build Agent/Autonomous Engineer on its own. Users must also have a role that gives them access to Build Agent and Autonomous Engineer. For more information, see [Accessing Build Agent in ServiceNow Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/access-build-agent.md).

When you have the read-only role, Build Agent runs in Read mode for you. The role takes precedence over every other role for Build Agent and Autonomous Engineer, including the admin role and the delegated admin permission. The restriction applies in ServiceNow Studio and the ServiceNow IDE, whether you receive the role directly, through a group, or by inheritance.

The role restricts Build Agent and Autonomous Engineer only. It doesn't restrict what you can do manually outside Build Agent and Autonomous Engineer.

## Read mode and Agent mode

The Build Agent chat panel shows which mode is currently active: Read mode or Agent mode \(regular usage of Build Agent and Autonomous Engineer\). Users in Read mode don't have access to Agent mode.

## What you can do in Read mode

In Read mode, you can use the chat panel in the following ways:

-   Ask questions about your apps and your instance.
-   Investigate and analyze existing code, metadata, and records.
-   Plan a change.
-   Review an explanation of what would need to change, including the affected files, records, or metadata.
-   Get suggested code or configuration.

## Requests for changes

When you ask for a change in Read mode, Build Agent blocks the operation. It explains what would need to change, states that it made no change, and explains that the read-only role restricts your session. Admin and delegated admin access don't override the role, and Build Agent doesn't retry a blocked operation.

## Considerations for the read-only role

-   Adding or removing the role takes effect after the normal authorization refresh, not immediately.
-   A chat that you used in Agent mode before you received the role opens in Read mode. Restoring a checkpoint doesn't restore your earlier mode.
-   A chat that someone shares with you uses your mode, not the mode of the person who started the chat.
-   Removing the role doesn't run operations that Build Agent blocked earlier.

To assign the role, see [Assign a role to a user](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AssignARoleToAUser.md).

**Parent Topic:**[Exploring Build Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/exploring-build-agent.md)

