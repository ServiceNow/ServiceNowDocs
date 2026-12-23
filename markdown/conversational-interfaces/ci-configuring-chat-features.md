---
title: General chat settings
description: Use the Conversational Interfaces Console to set up the basic chat features shared by Virtual Agent and Agent Chat.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/yokohama/conversational-interfaces/ci-configuring-chat-features.html
release: yokohama
product: Conversational Interfaces
classification: conversational-interfaces
topic_type: concept
last_updated: "2025-01-30"
reading_time_minutes: 4
keywords: [General, chat, settings, Conversational Interfaces, console, Virtual Agent, Agent Chat]
breadcrumb: [Configuring Conversational Interfaces, Conversational Interfaces Console, Conversational Interfaces]
category: translation-type:source
---

# General chat settings

Use the Conversational Interfaces Console to set up the basic chat features shared by Virtual Agent and Agent Chat.

|I want to...|See these topics|
|------------|----------------|
|Chat Client Display Options|
|Brand my bot|[Branding your chat client](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/branding-chat-client.md)|
|Preview new or unread messages in a minimized chat window|[Enable message preview on the chat widget](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/web-client-message-preview.md)|
|Conversation Routing|
|Configure my bot to run in third-party messaging apps|[Integrating Virtual Agent with messaging apps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/va-integration-messaging-apps.md).|
|Create pre-chat surveys|[Define pre-chat survey configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/ac-configure-pre-chat-surveys.md)|
|Create and use context variables to store chat-related information|[Configure context variables for storing chat-related information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/ac-configure-context-variables.md)|
|Display or announce callback options to users through other ServiceNow apps|[Omnichannel Callback](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/servicenow-platform/omnichannel-callback.md)|
|Configure topic context intents|[Define topic context intent configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/ac-configure-context-topic-intent.md)|
|System Actions|
|Modify system chat messages|[Change Virtual Agent and Agent Chat system messages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/ac-change-system-messages.md)|
|Specify how links open from the chat window|[URL navigation in Conversational Interfaces](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/url-navigation-ci.md)|
|Configure my bot to detect sensitive data|[Configuring Sensitive Data Handler](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/agent-chat/ac-configure-sensitive-data-handling.md)|
|Send email summaries of unread messages to users when they are inactive|[Sending missed chat activity emails](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/agent-chat/ac-missed-activity-emails.md)|

-   **[Manage LLM virtual agents on the Assistants screen](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/manage-llm-va.md)**  
Create, edit, and turn on/off LLM virtual agents from the Assistants screen.
-   **[Add your bot to a portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/ac-configure-bot-portal.md)**  
Give your users a place to interact with your bot and human agents. Choose a Service Portal chat configuration provided with your base system, such as the Service Portal Agent Chat configuration used for Agent Chat and Virtual Agent. Your end users can initiate and maintain a bot or Agent Chat conversation in any page of the portal.
-   **[Branding your chat client](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/branding-chat-client.md)**  
Customize your chat interface with your own brand, including company logo and bot avatar, UI color schemes, fonts, and the chat support menu displayed to your users.
-   **[Enable message preview on the chat widget](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/web-client-message-preview.md)**  
Admins can allow their end users to see a preview of any new or unread messages waiting for them when the chat window is minimized.
-   **[Enable public access to the chat widget](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/enable-public-access-web-client.md)**  
Enable public access to the Virtual Agent chat widget for portals.
-   **[Configure context variables for storing chat-related information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/ac-configure-context-variables.md)**  
Specify chat context variables, also called Live Agent chat variables, for storing chat-related information, such as pre-chat survey responses. These variables contain contextual information that can be used to determine topic intent or control how chats are routed to live agents. You can also define variables to capture contextual information passed in Virtual Agent topic scripts to share with live agents.
-   **[Change Virtual Agent and Agent Chat system messages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/ac-change-system-messages.md)**  
Customize the default system messages displayed during Virtual Agent conversations and Agent Chat.
-   **[URL navigation in Conversational Interfaces](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/url-navigation-ci.md)**  
Use URL navigation settings to specify where and how chat links open. You can configure certain links to open in a specific portal. You can also specify the link target, such as a popup window.
-   **[Create chat surveys](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/create-chat-surveys.md)**  
Use Survey Designer to build conversational questionnaires for gathering pre-chat information and post-chat feedback from end users. These questionnaires run in the chat client for Virtual Agent and Agent Chat.
-   **[Define pre-chat survey configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/ac-configure-pre-chat-surveys.md)**  
Use pre-chat surveys to capture preliminary information from a customer. You can define a configuration that determines the pre-chat survey to be presented to your customers. From the responses received, Advanced Work Assignment routes chat conversations to appropriate queues and groups.
-   **[Define post-chat survey configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/define-post-chat-survey-config.md)**  
Control the post-chat questionnaire displayed to your requesters to gather feedback on their experience with live agents. You configure the post-chat surveys to be used for chat queues defined in Advanced Work Assignment.
-   **[Using pre-chat surveys with context variables for topic discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/using-context-intent-prechat-survey.md)**  
Capture user input from pre-chat surveys to use as utterances or keywords for topic discovery.

