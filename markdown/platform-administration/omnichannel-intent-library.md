---
title: Intent library
description: The intent library is a shared catalog of intents that the platform uses to detect what users are requesting in voice and chat interactions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/omnichannel-intent-library.html
release: brazil
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 1
keywords: [intent library, intent tracking, omnichannel, intent detection]
breadcrumb: [Explore, Notification agent and agentic workflows in Notifications, Notifications, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Intent library

The intent library is a shared catalog of intents that the platform uses to detect what users are requesting in voice and chat interactions.

## Intent library

Intent records help the system classify, understand, and route user input appropriately. Each intent record includes a name, a description, example utterances, detection criteria, resolution criteria, and a status. The intent library also records where each intent came from.

For more information on viewing and managing intents, see [Managing intents in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-managing-intents.md).

## Intents from AI Agent Advisor

AI Agent Advisor identifies AI automation opportunities from past interactions. Each of these opportunities is converted into a candidate intent with detection and resolution criteria populated and then compared with existing intents for deduplication. A candidate with no matching intent is added to the intent library as an inactive intent. A candidate that matches an existing intent is linked to that intent instead.

When an AI agent is created for an automation opportunity, the intent associated with that opportunity is activated automatically. For more information in AI Agent Advisor, see [AI Agent Advisor](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-agent-advisor-landing-page.md).

The action that generates intents from AI Agent Advisor opportunities is turned off by default. To enable the action, see [Enable intent creation from automation opportunities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/enable-intent-creation-from-automation-opportunities.md).

## Intent detection and resolution

Two skills work with the intent library. The intent detection skill identifies the intents expressed in an interaction. The resolution detection skill evaluates each detected intent against its resolution evaluation criteria and returns a resolution verdict.

Both skills run automatically when a voice or chat interaction moves to the Closed Complete or Closed Abandoned state and the full transcript is available. The skills run once per interaction close. If a skill fails, the interaction record isn't affected.

Detection and resolution results are stored as intent tracking records. These records support performance analytics for intents.

Intent tracking records are deleted after 180 days.

The intent and resolution detection flow that generates intent tracking records is turned off by default. To enable the action, see [Enable intent tracking for interactions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/enable-intent-tracking-for-interactions.md).

