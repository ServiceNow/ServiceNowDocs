---
title: ServiceNow Otto panel
description: With the ServiceNow Otto panel, you can get assistance from AI experiences to solve customer issues faster. Use this conversational interface to summarize a chat, case, or incident, get help, or generate resolution notes so that you can get the context of this information more quickly.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/intelligent-experiences/now-assist-panel-overview.html
release: zurich
topic_type: concept
last_updated: "2025-01-30"
reading_time_minutes: 4
keywords: [Now Assist panel, Gen AI, Generative AI, Next Experience, chat summarization, Incident summarization]
breadcrumb: [AI Experiences, Exploring AI Admin Hub, AI Admin Hub, Enable AI experiences]
---

# ServiceNow Otto panel

With the ServiceNow Otto panel, you can get assistance from AI experiences to solve customer issues faster. Use this conversational interface to summarize a chat, case, or incident, get help, or generate resolution notes so that you can get the context of this information more quickly.

You must fulfill the following conditions to use the ServiceNow Otto panel:

-   Next Experience must be enabled. For more information, see [Considerations for activating Next Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/platform-user-interface/next-experience-adoption-paths.md).
-   You must have the now\_assist\_panel\_user role. Note that removing the now\_assist\_panel\_user role from a user record doesn't always remove access to the ServiceNow Otto panel. If the user has another role that contains the now\_assist\_panel\_user role, they will still have access to the panel. See [KB0965712](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB0965712) for more information about role management.
-   Your role must be applied to at least one active AI skill to use skills in the ServiceNow Otto panel.

There are three versions of ServiceNow Otto panel chats: standard, enhanced, and premium. Select one of the versions to learn more:

-   [Standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/intelligent-experiences/now-assist-panel-standard.md) - provides conversational support assistance within a standard, static chat window. To activate the ServiceNow Otto panel standard chat, see [Activate the ServiceNow Otto panel standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/intelligent-experiences/activate-now-assist-panel.md).
-   [Enhanced chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/intelligent-experiences/now-assist-panel-enhanced.md) - provides conversational support assistance within a dynamic window that gives a more intuitive and personalized experience. You must activate the ServiceNow Otto panel enhanced chat and configure your ServiceNow Otto instance to use the enhanced chat. See [Activate ServiceNow Otto panel enhanced chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/intelligent-experiences/now-assist-panel-enhanced-activate.md) for more information.
-   [Premium chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/intelligent-experiences/now-assist-panel-premium.md) - provides conversational support assistance within a fully agentic chat experience that enables the assistant to reason across multiple sources and execute complex workflows without leaving the conversation. You must activate the ServiceNow Otto panel premium chat and configure your ServiceNow Otto instance to use the premium chat. See [Display your assistant on Platform or ServiceNow Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/conversational-interfaces/display-nap-assistant.md) for more information.

If you want to use assistants, you must activate them. See [Configuring assistants overview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/conversational-interfaces/configure-now-assist-va.md) for information on activating assistants.

**Note:** Voice dictation is automatically activated when you activate the ServiceNow Otto panel. As of the Zurich Patch 4 release, voice dictation is configured in the [Configure Next Experience accessibility preferences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/platform-user-interface/next-experience-accessibility-preferences.md).

**Warning:** Do not modify or remove the default AI disclaimer. If you modify or remove the default AI disclaimer, you're responsible for communicating to end users that they are interacting with an AI system and any associated risks. ServiceNow is not responsible for the effects of any changes made.

For help with installation, see [Solving installation and configuration issues with ServiceNow AI features](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/intelligent-experiences/now-assist-install-config-checklist.md).

-   **[Standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/intelligent-experiences/now-assist-panel-standard.md)**  
ServiceNow Otto panel standard chat brings conversational support to a dynamic window where you can manage multiple active conversations and access superior search capabilities. Leverage generative AI to boost your productivity—summarize chats, cases, or incidents, request help, and generate resolution notes all in one place.
-   **[Enhanced chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/intelligent-experiences/now-assist-panel-enhanced.md)**  
ServiceNow Otto panel enhanced chat brings conversational support to a dynamic window where you can manage multiple active conversations and access superior search capabilities. Leverage generative AI to boost your productivity—summarize chats, cases, or incidents, request help, and generate resolution notes all in one place.
-   **[Premium chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/intelligent-experiences/now-assist-panel-premium.md)**  
ServiceNow Otto panel premium chat is an AI chat experience built into your ServiceNow environment. Ask questions, get answers from your organization's knowledge, and take action on records. It supports file uploads, web search, and multistep agentic tasks, so you can handle more complex requests without leaving the panel.

**Parent Topic:**[AI Experiences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/intelligent-experiences/now-assist-experiences.md)

