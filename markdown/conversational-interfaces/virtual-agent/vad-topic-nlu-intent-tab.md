---
title: Topic NLU Intent tab
description: You can edit and refine ServiceNow NLU models from within Assistant Designer Asset library. When a conversation topic is bound to an associated NLU model and intent, use the NLU Intent tab to review and edit utterances and associated entities.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/conversational-interfaces/virtual-agent/vad-topic-nlu-intent-tab.html
release: zurich
product: Virtual Agent
classification: virtual-agent
topic_type: reference
last_updated: "2025-07-31"
reading_time_minutes: 3
keywords: [Virtual Agent, topic, NLU, natural language understanding, intent, tab, utterances, entities, conflicts]
breadcrumb: [Assistant Designer Asset library interface reference, Virtual Agent reference, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Topic NLU Intent tab

You can edit and refine ServiceNow NLU models from within Assistant Designer Asset library. When a conversation topic is bound to an associated NLU model and intent, use the **NLU Intent** tab to review and edit utterances and associated entities.

**Note:** An updated Assistant Designer Asset library user interface is available when you install ServiceNow Otto in Virtual Agent. This content assumes that you can see the list view. If ServiceNow Otto in Virtual Agent is not installed, you see the legacy UI and topics page. For more information, see [Virtual Agent Designer legacy topics page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/vad-prev-topics-page.md).

If your topic uses NLU discovery, the topic **NLU Intent** tab appears on the Assistant Designer Asset library interface. Test your topic to see the prediction results for topic discovery and the corresponding confidence scores for the results. Depending on the results, you can modify the associated utterances and entities in the NLU model for your topic intent.

## Utterances tab

Use the **Utterances** tab to perform the following tasks.

<table id="table_ikh_vgz_rzb"><thead><tr><th>

I want to...

</th><th>

Do this

</th></tr></thead><tbody><tr><td>

Add an utterance

</td><td>

Use the **Add** field to enter an utterance for an intent. Each utterance must be unique and contain fewer than 200 characters.

</td></tr><tr><td>

Edit an utterance

</td><td>

Select the Edit icon \[Omitted image "edit-icon.png"\] Alt text: next to the utterance.

</td></tr><tr><td>

Duplicate an utterance

</td><td>

Select the Copy icon \[Omitted image "copy-utterance-icon.png"\] Alt text: next to the utterance.

</td></tr><tr><td>

Move an utterance to another intent

</td><td>

Select the Menu icon \[Omitted image "manage-bot-icon.png"\] Alt text:, and then select **Move this utterance to another intent**.

</td></tr><tr><td>

Delete an utterance

</td><td>

Select the Menu icon \[Omitted image "manage-bot-icon.png"\] Alt text:, and then select **Delete this utterance**.

</td></tr><tr><td>

Define a new entity

</td><td>

1.  Select a word in an utterance to use as an entity.
2.  In the Create New Entity picker, select the type of entity to be created, such as a simple or system-derived entity.

For information about the types of entities that you can define, see [NLU entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/intelligent-experiences/entities.md). For information about system entities, see [NLU system entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/nlu-system-entities.md). When you add an entity, it is also displayed in the **Associated Entities** tab.


</td></tr></tbody>
</table>\[Omitted image "NLU-intent-tab-utterances-2a.png"\] Alt text: The Check IT Ticket Status topic displays 24 utterances. There are two associated entities. You can add more utterances, or train and test your model.

\[Omitted image "NLU-intent-create-entities-2a.png"\] Alt text: Select a word or phrase in an utterance, then use the Create New Entity picker to add an entity related to it.

## Associated Entities tab

Use the **Associated Entities** tab to view the entities defined for the intent. Select the name to view the utterances that the entity is associated with.

\[Omitted image "associated-entities-tab.png"\] Alt text: The Associated Entities sub-tab lists the entities associated with the intent.

You can also associate system entities, such as date and time, with an intent. For more information about supported system entities, see [NLU system entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/nlu-system-entities.md).

## Conflicts tab

Use the **Conflicts** tab to view conflicts among your intents. For example, if two different intents use the same utterance, this will appear as a conflict in both Assistant Designer Asset library and NLU Workbench. Identifying and resolving conflicts improves the effectiveness of NLU topic discovery.

\[Omitted image "nlu-intent-tab-conflicts-2a.png"\] Alt text: The Conflicts tab shows problems that may interfere with topic discovery. In this example, two separate intents contain the same utterance.

**Parent Topic:**[Assistant Designer Asset library interface reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/vad-reference.md)

