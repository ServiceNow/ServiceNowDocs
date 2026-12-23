---
title: Modify NLU utterances and entities for a Virtual Agent topic
description: View, test, and modify NLU utterances for a Virtual Agent topic on the NLU Intent tab in Virtual Agent Designer.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/yokohama/conversational-interfaces/virtual-agent/modify-nlu-utterances-va-topic.html
release: yokohama
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2025-01-30"
reading_time_minutes: 1
keywords: [NLU, Utterances, entities, Virtual Agent, Designer, topic, intent]
breadcrumb: [Create a Virtual Agent topic, Getting started with Virtual Agent Designer, Building and deploying Virtual Agent, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Modify NLU utterances and entities for a Virtual Agent topic

View, test, and modify NLU utterances for a Virtual Agent topic on the **NLU Intent** tab in Virtual Agent Designer.

## Before you begin

If the topic is not currently mapped to a model and intent, the **NLU Intent** tab is not available. Specify a model and intent on the **Properties** tab in Virtual Agent Designer.

Role required: virtual\_agent\_admin or admin

## Procedure

1.  Navigate to **All** &gt; **Conversational Interfaces** &gt; **Virtual Agent** &gt; **Designer**.

2.  Set the topic discovery type toggle switch to **NLU/Keyword**.

3.  Open a topic and select the **NLU Intent** tab.

4.  On the **Utterances** tab, you can do the following:

    -   Enter a new utterance in the box, and then select **Add**.
    -   Select the pencil icon to edit an utterance.

        When you are done making changes, select **Save**.

5.  Associate entities with words in utterances.

    Entities represent the context for the action. For example, common industry terms can be defined as entities to clarify the context. Universal system entities may include known elements like date and time or currency. NLU can match defined entities with user input to slot-fill the values. There are five types of entities you can define. For detailed information, see [NLU entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/intelligent-experiences/entities.md).

6.  Select **Save** in the header bar.


## What to do next

After making changes, you can [train, test, and publish the model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/train-test-publish-nlu-model-vad.md) from this tab.

**Parent Topic:**[Create a Virtual Agent topic](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/create-virtual-agent-topic.md)

