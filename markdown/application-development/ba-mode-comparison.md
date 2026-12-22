---
title: Build Agent and Autonomous Engineer modes
description: Compare how you work, plan, build, test, and receive output in Build Agent and Autonomous Engineer.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ba-mode-comparison.html
release: brazil
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [Autonomous Engineer, Build Agent, mode picker, chat panel, comparison]
audience: programmer
breadcrumb: [Explore, Build Agent, Build, AI Workflow Factory Prime, Agentic app development, Building applications]
solution_area: Platform
solution_area_id: SOLU014
category: AI-assisted application development
---

# Build Agent and Autonomous Engineer modes

Compare how you work, plan, build, test, and receive output in Build Agent and Autonomous Engineer.

Autonomous Engineer is a separate product that runs as a second mode in the same chat. Use the mode picker in the chat input to switch between modes.

The two modes share the chat panel, tools, models, settings, and deployment paths, with two exceptions. MCP servers work only in Build Agent, and background work in Autonomous Engineer skips application-level rules and skills.

|Aspect|Build Agent|Autonomous Engineer|
|------|-----------|-------------------|
|How you work|Chat in which you build a piece at a time and change course as you go|Requirements that you hand over up front, as a prompt or as a file such as a product requirements document|
|Planning|Plan for larger requests that you approve|Interview followed by a plan of work items with acceptance criteria that you approve|
|Building and testing|Building in the chat, with testing by Test Agent when you ask for it or accept its offer|Building of work items in parallel in the background, with testing against acceptance criteria and your review of each work item|
|Output|Checkpoints, each with its own update set|Batch update set when every work item is complete|
|Entitlement|Build Agent \(Trial\) or ServiceNow Otto for Creator|AI Workflow Factory, with the Autonomous Engineer app from the ServiceNow Store|
|Best for|Exploring, iterating, and making focused edits|Work with a clear scope that you can write down and do not need to watch being built|

**Parent Topic:**[Exploring Build Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/exploring-build-agent.md)

