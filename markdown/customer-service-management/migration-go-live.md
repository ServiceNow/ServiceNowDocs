---
title: Go live with CSM/FSM Configurable Workspace
description: After you complete the migration steps, prepare your agents and your instance for go-live.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/migration-go-live.html
release: brazil
topic_type: concept
last_updated: "2026-11-13"
reading_time_minutes: 2
breadcrumb: [Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Go live with CSM/FSM Configurable Workspace

After you complete the migration steps, prepare your agents and your instance for go-live.

## Keep store apps updated

CSM Configurable Workspace is delivered as a store app.

## Pilot with a smaller agent group

CSM Configurable Workspace and CSM Agent Workspace can run on the same instance at the same time. Before you switch all agents over, pilot the new workspace with a smaller group of agents.

During the pilot, track the metrics you defined in your [migration goals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/migration-plan.md), such as first contact resolution or time taken to resolve. Prototype and test the new design with agents during the pilot, and iterate often.

## Involve agents throughout the process

Give agents a structured way to report issues with the new workspace and a clear process for how those issues are addressed.

Don't reproduce CSM Agent Workspace exactly as it was. Use the migration as an opportunity to remove friction from agent workflows, and plan three or four improvements to your workspace design.

## Provide structured training before go-live

CSM Configurable Workspace is a professional power user tool, and some training and practice are required. Plan for the following:

-   Identify workspace champions in each agent team.
-   Provide structured training sessions, with consistent communication about the change.
-   Reassure agents that there's an active program to monitor productivity improvements while everyone gets used to the new workspace.
-   Plan to staff accordingly during the adoption period.

## Continue to iterate after go-live

After agents go live, create a roadmap for further improvements based on their feedback, and communicate progress regularly. Conduct an early post-go-live review to catch configuration gaps.

Track feature adoption to measure productivity impact and guide future refinements.

## Learning resources for UI Builder

CSM Configurable Workspace is built on the UI Builder framework. Staying as close to the base system configuration as possible reduces upgrade effort and lets you benefit from new enhancements. If your team is new to UI Builder, the following resources can help:

-   [How do I learn UI Builder?](https://www.servicenow.com/community/next-experience-articles/how-do-i-learn-ui-builder-fundamentals-now-learning-course-free/ta-p/3130073) \(Next Experience and UI Builder community resources\)
-   [UI Builder Fundamentals](https://sn.works/UIBFunX)
-   Workshops and lab guides: [Next Experience workshops](https://sn.works/NEWorkshops)
-   [Next Experience Center of Excellence](https://nxtxp.link/coe)
-   [Next Experience Academy](https://sn.works/nextacademy)
-   [You and I Builder Live playlist](https://www.youtube.com/playlist?list=PL3rNcyAiDYK2Bgzj4mRdtfxMpGkI5KXBJ)

## Configure new capabilities

CSM Configurable Workspace includes additional capabilities that you can configure after migration. These aren't migration steps.

|Capability|Description|More information|
|----------|-----------|----------------|
|Collaborate|The Collaborate component lets agents start chats or meetings with colleagues, experts, or customers from a case record without leaving the workspace. Before you configure it, integrate the communication tool, such as Microsoft Teams or Zoom, with your instance.|[Enable collaboration services for configurable workspaces](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/activate-collab-config-workspace.md)|

