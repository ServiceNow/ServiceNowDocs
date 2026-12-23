---
title: NLU model mapping in Assistant Designer Asset library
description: ServiceNow model groups help you to manage the localization of both topics and Natural Language Understanding \(NLU\) models more easily. You can map Virtual Agent topics to a new or existing model group directly from Assistant Designer Asset library.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/conversational-interfaces/virtual-agent/nlu-model-binding-vad.html
release: zurich
product: Virtual Agent
classification: virtual-agent
topic_type: concept
last_updated: "2025-07-31"
reading_time_minutes: 2
breadcrumb: [Create a Virtual Agent asset, Getting started with Assistant Designer Asset library, Build and deploy, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# NLU model mapping in Assistant Designer Asset library

ServiceNow model groups help you to manage the localization of both topics and Natural Language Understanding \(NLU\) models more easily. You can map Virtual Agent topics to a new or existing model group directly from Assistant Designer Asset library.

A topic is a Virtual Agent conversation. Users find the appropriate conversation using either keyword or NLU topic discovery. If you're using [NLU for topic discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/advantages-nlu.md), this means that your topic is associated with an NLU intent, which contains potential user utterances and other information. When a topic is associated with an intent, it’s mapped to that intent. An NLU model is a group of related intents.

When you create or edit a topic and have ServiceNow NLU turned on, then you can do the following in Assistant Designer Asset library:

-   Map the topic to an existing model and intent.
-   Map the topic to an existing model and create an intent.

    Mappings are created for all languages that have been activated in NLU Settings as well. For more information, see [Configure Natural Language Understanding in Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/configure-nlu-settings.md).

-   Create and map the topic to a new model and intent.

    If more than one language has been activated in NLU Settings, mappings are automatically created for secondary languages in the new model group. For more information, see [Topic mapping to a multilingual NLU model group](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/multilingual-nlu-model-group-topic-mapping.md).


For example, when creating a topic, you can select the NLU model and its associated intent. In the following Company email issues topic, the selected model from the NLU Model drop-down list is the **ITSM NLU for Virtual Agent \(11 languages\)** model. After selecting the NLU model, the intent list refreshes and you can select your preferred intent. This action maps the NLU intent to this topic. You can change the NLU model and intent selections later on through the topic's **Properties** tab, if needed.

\[Omitted image "nlu-language-mapping-intent-new.png"\] Alt text: The Natural Language Understanding section displays on the Properties tab when NLU is enabled. Select an existing NLU model and associated intent or create new ones.

**Parent Topic:**[Create a Virtual Agent asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/create-virtual-agent-topic.md)

