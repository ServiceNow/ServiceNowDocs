---
title: Managing intents in AI Admin Center \(Lux UI\)
description: Use the asset library in AI Admin Center to view and manage the intents in your instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/ai-admin-center-lux-managing-intents.html
release: australia
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 5
keywords: [AI Admin Center, Now Assist Center, AI, AI setup, intent]
breadcrumb: [Managing AI assets, Setting up AI capabilities and configurations, AI Admin Center, Enable AI experiences]
---

# Managing intents in AI Admin Center \(Lux UI\)

Use the asset library in AI Admin Center to view and manage the intents in your instance.

**Important:** Lux is the new user experience for AI Admin Center. For more information on the Lux experience, see [AI Admin Center user experience \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-user-experience.md).

The Next Experience AI Admin Center workspace is being prepared for future deprecation and will no longer be supported. For more information on the Next Experience UI, see [AI Admin Center workspace \(Next Experience UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-center-workspace.md).

In AI Admin Center version 6.1, the Next Experience and Lux user interfaces are both available.

**Note:** This topic describes the AI Admin Center feature based on the Lux user experience \(UI\). There is no Next Experience UI version of this topic.

## Intent records

An intent is a data record that captures and defines what a user is trying to accomplish in an email, chat, or voice interaction. Intent records help the system classify, understand, and route user input appropriately.

Each intent record includes a name, a description, example utterances, detection criteria, resolution criteria, and a status.

\[Omitted image "ai-admin-center-lux-intent-details.png"\] Alt text: \[Omitted image ""\] Alt text: Intents details showing the properties of an intent record.

The intent library is a list of intents gathered from interactions across business units, use cases, and channels. You can view and manage the list of intents in the AI Admin Center asset library. For more information, see [View your intents in the asset library \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-view-intents.md).

## Intent creation

There are several ways that intents are created.

-   **Intents created manually**

    You can create an intent record directly in the AI Admin Center asset library or by using the conversational experience. For more information, see [Create an intent in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-create-intent.md).

-   **Intents created using the conversational experience**

    Use a chat request to have an AI agent help create and update natural language intents. For more information, see [Using the conversational experience in AI Admin Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/using-now-assist-panel-now-assist-center.md).

-   **Intents generated from AI automation opportunities**

    Intents are discovered and captured by AI Agent Advisor through scheduled analysis of multiple interaction channels.

    AI Agent Advisor identifies AI automation opportunities from past interactions. Each of these opportunities is converted by the Process Automation Opportunities flow into a candidate intent with detection and resolution criteria populated. It is then compared with existing intents for deduplication. A candidate with no matching intent is added to the intent library as an inactive intent. A candidate that matches an existing intent is linked to that intent instead.

    When an AI agent is created for an automation opportunity, the intent associated with that opportunity is activated automatically.

    For more information on intent detection performed by the Notifications agent and agentic workflows, see [Intent library](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/omnichannel-intent-library.md).

    For more information on how to set up AI Agent Advisor analysis of interactions, see [Set up a data source for analysis \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-set-up-data-source.md).


## Intent management

Use the features in the asset library to update and remove intents as needed.

-   [View your intents in the asset library \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-view-intents.md)

    Use the asset library to view and manage the intents in your instance.

-   [Edit an intent in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-edit-intent.md)

    Edit the details and activation status of an intent record.

-   [Deactivate an intent \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-deactivate-intent.md)

    Deactivate an intent record to suspend it from active use for intent management and tracking purposes.

-   [Delete an intent \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-delete-intent.md)

    Delete an intent record that you no longer want to keep for intent management and tracking purposes.


## Intent analytics

View the intents detected in chat conversations on the **Intent** tab of an assistant's details page. To open the tab, select **Analytics** &gt; **Performance** &gt; **Assistants**, select an assistant, and then select **Intent**.

Intents are detected in chat conversations only when the Intent &amp; Resolution Detection skill is active and the `sn_awa_ai.intent_detection.enabled` system property is set to `true`. The intents must also be selected for the assistant, and the assistant must be published.

For more information, see [Assistant details page in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-assistant-details.md).

-   **[View your intents in the asset library \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-view-intents.md)**  
Use the asset library to view and manage the intents in your instance.
-   **[Create an intent in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-create-intent.md)**  
Create an intent record to standardize a customer input goal and enable multichannel intent detection, AI agent routing, and contact center analytics.
-   **[Edit an intent in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-edit-intent.md)**  
Edit the details and activation status of an intent record.
-   **[Deactivate an intent \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-deactivate-intent.md)**  
Deactivate an intent record to suspend it from active use for intent management and tracking purposes.
-   **[Delete an intent \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-delete-intent.md)**  
Delete an intent record that you no longer want to keep for intent management and tracking purposes.

**Parent Topic:**[Managing AI assets in AI Admin Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-center-using-asset-inventory.md)

**Related topics**  


[View your AI assets in the asset inventory \(Next Experience UI\)]()

[View your AI assets in the asset library \(Lux UI\)]()

[Create an asset in the AI asset inventory \(Next Experience UI\)]()

[Create an asset in AI Admin Center \(Lux UI\)]()

