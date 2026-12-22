---
title: \(Legacy\) Add recommended topics and intents to Virtual Agent
description: After you run and review a Topic Recommendations report, select the pre-built topics and suggested intents to add to Virtual Agent.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/conversational-interfaces/add-tr-results-va.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [Add, topic recommendations, intents, Virtual Agent, NLU, Natural Language Understanding]
breadcrumb: [Using Virtual Agent Topic Recommendations, Build and deploy NLU conversations, \(Legacy\) Virtual Agent for NLU, Conversational Interfaces]
category: translation-type:source
solution_area: Platform
solution_area_id: SOLU014
---

# \(Legacy\) Add recommended topics and intents to Virtual Agent

After you run and review a Topic Recommendations report, select the pre-built topics and suggested intents to add to Virtual Agent.

## Before you begin

Role required: virtual\_agent\_admin or admin

## About this task

When you add a recommended topic to Virtual Agent, the Topic Recommendations app automatically does the following:

-   Duplicates the pre-built topics that you selected.
-   Creates empty topics for the intents you selected.
-   If you're using ServiceNow NLU:
    -   Creates a new NLU model if it doesn't exist.
    -   Updates and trains the NLU model with the added intents.

## Procedure

1.  Navigate to **All** &gt; **Conversational Interfaces** &gt; **Virtual Agent** &gt; **Topic Recommendations**.

2.  Go to the analysis results for your data source.

3.  Select one or more topic and intent cards to be added to Virtual Agent, and then select **Add to VA**.

    Selected cards are highlighted in blue and display as **Selected**, as shown in the following example.

    \[Omitted image "selected-topic-recommendation.png"\] Alt text: When selected, the topic card is blue and displays "Selected" with a check mark.

4.  If you're using ServiceNow NLU, select one of the following options in the **Model** list:

    -   **Create new model**

        Select this option to create a new model group. If other languages are enabled for your instance, select the languages to add as secondary models in the group. Select **make primary** for the primary language in the group.

        \[Omitted image "tr-create-model-add-va.png"\] Alt text: Select Create new model and enter a name. Specify which language should be the primary language for the model.

        For more information about model groups, see [Multilingual model management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/multilingual-model-managent.md).

    -   An existing model name

        If other languages are enabled for your instance, select the languages to add as secondary models in the group.

        \[Omitted image "tr-intent-add-nlu.png"\] Alt text: In the Model list, choose an existing model and select the languages you want to add as secondary models for the topic in the group.

5.  Select **Add to VA**.


## Result

For recommended pre-built topics, Virtual Agent duplicates the topic \(but removes the **Template** portion of the file name\). For recommended intents, Virtual Agent creates a new topic mapped to the intent. These topics are added to the **Recommended** category in the Virtual Agent Designer Topics page.

In the Topic recommendations page, the topic card shows the date it was added and its status \(**Active** or **Inactive**\). To open the new topic from the Topic Recommendations page, select the info icon to open the overlay card. Select the open link icon \[Omitted image "icon-open-link.png"\] Alt text: Open link icon. to open the topic in Virtual Agent Designer.

\[Omitted image "tr-vad-topic.png"\] Alt text: The pre-built topic card in Topic Recommendations page shows the date that it was added and its current state. The duplicated topic card displays in the Topics page.

