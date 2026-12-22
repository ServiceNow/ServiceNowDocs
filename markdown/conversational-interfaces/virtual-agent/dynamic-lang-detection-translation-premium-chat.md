---
title: Language detection and multilingual translation service in Virtual Agent in premium chat
description: Language detection in ServiceNow Otto for Virtual Agent premium chat helps users chat in their preferred language. Native translation lets the large language model \(LLM\) reply in the language that the user types.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/conversational-interfaces/virtual-agent/dynamic-lang-detection-translation-premium-chat.html
release: brazil
product: Virtual Agent
classification: virtual-agent
topic_type: concept
last_updated: "2026-11-06"
reading_time_minutes: 8
keywords: [Language detection, machine translation, native translation, Dynamic Translation, premium chat, Virtual Agent]
breadcrumb: [Translate conversations, Virtual Agent, Conversational Interfaces]
category: translation-type:source
solution_area: Platform
solution_area_id: SOLU014
---

# Language detection and multilingual translation service in Virtual Agent in premium chat

Language detection in ServiceNow Otto for Virtual Agent premium chat helps users chat in their preferred language. Native translation lets the large language model \(LLM\) reply in the language that the user types.

## Why enable language detection and a multilingual translation service

Chat users are more comfortable having conversations in their preferred language. Their preferred language is set in the user's profile language preference. Detected language is the language a user actually types in a conversation. For example, ServiceNow Otto for Virtual Agent greets users in the preferred language specified in their user profile. If a user responds in another language, Virtual Agent can detect the change. Users receive a prompt regarding whether they'd like to switch the conversational language to the detected language. If they accept the prompt to switch to the detected language, that language becomes the conversational language for the remainder of the conversation. Sometimes, users don't have control over their preferred language, particularly if they are guest users.

Guest conversations don't support language detection if resumable guest sessions aren't enabled. Language detection and a multilingual translation service can still support chats in languages for which your organization hasn't authored topic content. For example, your organization may routinely translate topic content into Spanish and French, but you can also enable native translation on your ServiceNow® instance to support additional languages, such as Dutch and Danish, without authoring separate content for each one.

You can use language detection to support custom or locale-specific language codes as well. For example, you could designate Spanish \(es\) as the fallback language for Mexican Spanish \(es-mx\) so that those users have a good customer experience.

ServiceNow Otto for Virtual Agent conversations can be translated either through native translation or Dynamic Translation. Virtual Agent uses platform translations and if no platform translations are found, then either native translation or Dynamic Translation is used instead. If you enable both native translation and Dynamic Translation, native translation has preference and is used first.

**Important:** Dynamic Translation is only applicable for premium chat topics and not other premium chat assets. You can use language detection independently of native translation or Dynamic Translation. Language detection only occurs at the beginning of the conversation. It doesn't apply when a user tries to switch the language in the middle of a topic.

## How the reply language is chosen

Virtual Agent replies in the conversation language. The conversation language starts as the user's preferred language, which is set in the user's profile language preference. When language detection is turned on, Virtual Agent asks the user whether to switch the conversation to the detected language. If they accept the language detection prompt, the conversation language switches to the language that the user typed in the first message.

If replies don't match the language that the user is using, check the following:

-   Language detection is turned on. When language detection is turned off, no conversational language switching can occur.
-   The language plugin for the user's detected language is installed and the language is activated on the instance. If it isn't, the conversation continues in the preferred language.
-   A fallback language is set for locale-specific language codes, such as Spanish \(es\) for Mexican Spanish \(es-mx\).
-   The locale of your knowledge base content matches the language that users speak.

## Multilingual translation services: Dynamic Translation vs. native translation

Dynamic Translation is different from native translation. With Dynamic Translation, the translation service translates the user's message to English before sending it to the large language model \(LLM\), and then translates the LLM response back to the user's language.

Dynamic Translation is applicable to:

-   ServiceNow Otto for Virtual Agent topics
-   ServiceNow Otto panel topics

**Important:** Dynamic Translation is only applicable for premium chat topics and not other premium chat assets.

If you create exclusion rules for Dynamic Translation, those excluded terms are honored during Dynamic Translation. For more information about the Exclusion Framework, see [Exclusion Framework in Dynamic Translation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/dyn-translation-exclusion-framework.md).

Native translation is the multilingual capability of the large language model \(LLM\). With native translation, the LLM receives the user's message in the language that the user typed and responds in that language. Language support depends on the language and on the LLM that your instance uses. Native translation is applicable to all premium chat assets.

If you enable both native translation and Dynamic Translation, native translation has preference and is used first.

For more information about native translation, including supported languages and models, see [Multilingual service for Now Assist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/translation-for-now-assist.md). For more information about turning on native translation for ServiceNow Otto applications, see [Enable translation for ServiceNow Otto applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/virtual-agent/enable-dynamic-translation-for-now-assist-applications.md).

## Language detection and multilingual service process

When you enable language detection and a multilingual translation service for Virtual Agent for other languages, diverse users gain access to your Virtual Agent chat environment.

Language detection is only applicable to the first utterance entered into the conversation. Conversational language switching cannot occur mid-conversation. Language detection prompts users with a question regarding whether they'd like to switch the conversational language during Virtual Agent LLM premium chat conversations. When language detection is turned off, no conversational language switching can occur.

The following table shows how a conversational language can be impacted depending on the language detection and multilingual translation settings.

<table id="dynamic-lang-detection-translation-premium-chat-results-table"><thead><tr><th>

Language configuration

</th><th>

Results in Virtual Agent premium chat conversations

</th></tr></thead><tbody><tr><td>

Language detection is enabled, but not native translation.

</td><td>

Language responses can show up differently depending on whether those topics have been translated. The conversation language may continue in the detected language if translated content for those topics already exists. If translated content doesn't exist, the conversation continues in the preferred conversational language.

 If the detected language is a locale or other language code that has been configured with a fallback language, Virtual Agent asks the user whether to switch the conversation to the fallback language.

 For example, if the detected language is Mexican Spanish \(es-mx\), and Spanish \(es\) has been designated as the fallback language, Virtual Agent asks: `I have detected you are typing in Spanish. Would you like to switch the conversation to Spanish? (Yes/No)`

 If the user selects **Yes**, the fallback language is used for topic discovery and topic display. This continues until the conversation ends.

 If the user selects **No**, Virtual Agent doesn't prompt them again during the conversation.

</td></tr><tr><td>

Language detection and native translation are enabled.

</td><td>

If the detected language is enabled for native translation, Virtual Agent asks the user whether to switch the conversation to the detected language.

 For example, the preferred conversational language is in English, but the user types the first utterance in Spanish. The user receives a prompt asking whether they'd like to switch the conversation to Spanish. The prompt reads, `I have detected you're typing in Spanish. Would you like to switch the conversation to Spanish? (Yes/No)`

 If the user selects **No**, Virtual Agent doesn't prompt them again during the conversation and the conversation continues in English.

 If the user selects **Yes**, the user's prompt is translated to the detected language. In this example, the conversation continues in Spanish and Virtual Agent expects the user to continue chatting in Spanish. After the conversation ends and the user restarts a new conversation by reloading their browser or initially navigating to a portal with no conversation in progress, the prior conversational language \(Spanish in this example\) continues.

</td></tr></tbody>
</table>The language detection and multilingual translation process operates according to the following principles:

-   Language detection occurs only once per conversation, at the initial user input.

    If a user tries to change the language in the middle of a conversation, Virtual Agent returns an `I didn't understand` message.

-   When the conversation has closed and restarted, the language used in the next conversation is the preferred conversational language.
-   If a user's detected language is the same as the preferred language, the user doesn't switch languages.
-   If a user's detected language has no fallback language specified and Dynamic Translation isn't enabled for it, the conversation continues in the preferred language.
-   If a user's detected language isn't activated on the instance, the conversation continues in the preferred language. For more information, see [Activate a language](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_ActivateALanguage.md).

For more information about enabling language detection, see [Enable Dynamic Translation for languages in Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/virtual-agent/enable-dynamic-lang-detection.md). For more information about enabling native translation or Dynamic Translation, see [Configure multilingual service for ServiceNow Otto applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/virtual-agent/enable-dynamic-translation-for-now-assist-applications.md).

**Note:** AI Search results aren't translated.

## Dynamic Translation and Agent Chat

If Dynamic Translation is enabled on Virtual Agent but turned off for Agent Chat, the live agent sees what the user sees. If the user started the conversation in another language and the conversational language switches, then the live agent sees the conversation in the user's detected language. This may cause some confusion for both the agent and the customer. To resolve this issue, consider turning on Dynamic Translation for Agent Chat as well. For details, see [Configuring Dynamic Translation for Agent Chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/agent-chat/configure-dtac.md).

## Supported languages

For better results, install the ServiceNow language plugins for each language that uses Dynamic Translation. For a detailed list of language plugins, see [Activate a language](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_ActivateALanguage.md).

You can enable Dynamic Translation for languages that aren't currently supported on the ServiceNow platform. For details, see [Enable Dynamic Translation for an unsupported language](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/virtual-agent/enable-dt-unsupported-language.md).

For information about the supported native translation languages, see [Multilingual service for Now Assist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/translation-for-now-assist.md).

## Supported channels

Dynamic Translation for ServiceNow Otto for Virtual Agent is currently supported in the following channels:

-   ServiceNow chat widget
-   Microsoft Teams

**Note:** The Microsoft Teams conversation language is whatever the user has set in their Microsoft Teams preferences. The Virtual Agent topic test window may identify user utterances from Microsoft Teams or other adapters as **sysparm\_search\_text**. Dynamic Translation translates this content as well.

