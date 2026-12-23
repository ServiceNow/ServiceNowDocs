---
title: Test Virtual Agent with Google Dialogflow ES NLU in Virtual Agent Designer
description: Test topic discovery with Google Dialogflow and Virtual Agent in the Virtual Agent Designer interface.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/yokohama/conversational-interfaces/virtual-agent/test-va-nlu-dialogflow.html
release: yokohama
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2025-01-30"
reading_time_minutes: 1
breadcrumb: [Configure Google Dialogflow ES as the NLU provider for Virtual Agent, Configure Natural Language Understanding in Virtual Agent, Configuring Virtual Agent, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Test Virtual Agent with Google Dialogflow ES NLU in Virtual Agent Designer

Test topic discovery with Google Dialogflow and Virtual Agent in the Virtual Agent Designer interface.

## Before you begin

Check the following:

-   Ensure that your Google Dialogflow agent \(model\) is published as a version with the most recent changes.

    For more information, see [Versions and environments](https://cloud.google.com/dialogflow/es/docs/agents-versions) in the Google Dialogflow documentation.

-   Ensure that at least one topic is mapped to an existing Google Dialogflow agent \(model\) and intent.

Role required: virtual\_agent\_admin or admin

## Procedure

1.  Navigate to **All** &gt; **Conversational Interfaces** &gt; **Virtual Agent** &gt; **Designer**.

2.  In the Topics page, click **Test Active Topics**.

3.  Type an utterance that should trigger the Google Dialogflow intent that is mapped to the topic.

4.  To test entity slot-filling, do the following:

    1.  On the **Flow** tab, add a Text user input node.

    2.  Select an entity for the **NLU entity** field.

    Ensure that the entity you select is configured in your Google Dialogflow ES agent. When a matching utterance is entered in the Test this topic window, the topic should be triggered, and the entity should slot-fill automatically.

    \[Omitted image "ggl-df-test-topic-slotfill.png"\] Alt text: When the user's first utterance is "I like red," Virtual Agent matches the intent and responds with, "We have red as Input Color, is this correct?"


**Parent Topic:**[Configure Google Dialogflow ES as the NLU provider for Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/configure-dialogflow-es-integration.md)

**Previous topic:**[Activate the Google Dialogflow ES service and enable it in your instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/activate-ggl-df-es-service.md)

**Next topic:**[Enhanced natural language handling of user inputs in NLU topic discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/natural-language-user-response-handling.md)

