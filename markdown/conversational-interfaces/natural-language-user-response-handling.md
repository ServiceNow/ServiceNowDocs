---
title: \(Legacy\) Enhanced natural language handling of user inputs in NLU topic discovery
description: Give Virtual Agent the capability of recognizing natural variations on yes and no from the user, such as sure or nope. By defining a range of boolean responses as affirmative or negative, Virtual Agent doesn't have to prompt the user to restate their preference.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/conversational-interfaces/natural-language-user-response-handling.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure NLU in Virtual Agent, Configure NLU, \(Legacy\) Virtual Agent for NLU, Conversational Interfaces]
category: translation-type:source
solution_area: Platform
solution_area_id: SOLU014
---

# \(Legacy\) Enhanced natural language handling of user inputs in NLU topic discovery

Give Virtual Agent the capability of recognizing natural variations on `yes` and `no` from the user, such as `sure` or `nope`. By defining a range of boolean responses as affirmative or negative, Virtual Agent doesn't have to prompt the user to restate their preference.

When Virtual Agent doesn't understand unexpected user input, it prompts the user again for information that it can understand. Starting with the Tokyo release, Virtual Agent can understand natural variations in boolean "yes/no" responses, such as `yep` or `nah`.

## Natural language handling in ServiceNow NLU

The VA NLU Dispatches \[sys\_cs\_nlu\_dispatch\] table stores the names of the model and intents that handle utterance variations.

For ServiceNow® NLU, the Setup Topics Model is already configured to handle boolean user inputs in English. There are two records in the table, **BOOLEAN\_NO** and **BOOLEAN\_YES**, which are mapped to the **Negative** and **Affirmative** intents in the Setup Topics Model.

\[Omitted image "va-nlu-dispatches-list.png"\] Alt text: The VA NLU Dispatches table displaying the names of the intent and model that handle the utterance variations.

The Setup Topics Model and intents are read only, so if you need to modify the intents or add additional intents in other languages, create a new model with new intents. You can update the existing entries and add new ones to the table.

## Setting up natural language handling for third-party NLU providers

If you are using IBM Watson or Google Dialogflow for NLU topic discovery, add entries for the corresponding model and intents in the VA NLU Dispatches table, as described in [\(Legacy\) Configure enhanced natural language user input handling](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/set-up-natural-lang-handling-other-nlu.md).

## Changing the confidence threshold

The confidence threshold for boolean inputs is defined in the **com.glide.cs.dialog.boolean\_threshold** system property. The default value is **0.9**. For more information, see [Add a system property](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AddAPropertyUsingSysPropsList.md).

