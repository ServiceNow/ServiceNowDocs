---
title: Live agent configurability
description: Virtual Agent routes a conversation to a live agent only when the user request matches the configured live agent topic. You can turn off a live agent for an assistant or limit live agent routing to specific use cases.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/conversational-interfaces/virtual-agent/live-agent-configurability.html
release: brazil
product: Virtual Agent
classification: virtual-agent
topic_type: concept
last_updated: "2026-12-04"
reading_time_minutes: 1
keywords: [live agent, topic discovery]
breadcrumb: [Escalate to human assistance, Use, Virtual Agent, Conversational Interfaces]
category: translation-type:source
solution_area: Platform
solution_area_id: SOLU014
---

# Live agent configurability

Virtual Agent routes a conversation to a live agent only when the user request matches the configured live agent topic. You can turn off a live agent for an assistant or limit live agent routing to specific use cases.

**Note:** Virtual Agent uses topic discovery to decide whether a request should trigger the configured live agent topic. This Virtual Agent behavior pertains only to the standard chat and enhanced chat experiences. The premium chat experience isn't affected.

## How live agent triggering works

Virtual Agent compares the user's input with the title and description of the configured live agent topic. If the input is relevant to a topic, Virtual Agent triggers that topic. If it isn't relevant, Virtual Agent doesn't trigger the topic.

The title and description of the configured live agent topic determine when it runs. Clear, specific names and descriptions help Virtual Agent route requests correctly.

## Use cases for live agent compatibility

You can configure live agent behavior for each assistant in one of the following ways:

-   Disable live agent. Virtual Agent doesn't route any conversation to a live agent for that assistant.
-   Dedicate live agents to specific use cases. Virtual Agent routes a conversation to a live agent only when the request relates to the use case that the configured live agent topic describes. For example, a request to speak with a live agent about an IT issue can trigger the configured IT live agent topic. A request to speak with someone in HR doesn't trigger that topic, so Virtual Agent doesn't route the user to an IT live agent.

For custom live agent topics, Virtual Agent triggers custom topics based on their titles and descriptions. Review each custom live agent topic and make sure that it has a clear, accurate name and description that describe when it should run.

**Parent Topic:**[Escalate to human assistance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/virtual-agent/using-va-agent-chat.md)

