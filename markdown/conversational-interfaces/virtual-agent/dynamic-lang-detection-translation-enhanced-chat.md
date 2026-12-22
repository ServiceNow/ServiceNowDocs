---
title: Language detection and dynamic machine translation in Virtual Agent in enhanced chat
description: Enable a combination of language detection and machine translation for Virtual Agent to improve the chat experience for diverse users. You can designate fallback languages for locales or dynamically translate languages that are not professionally localized or are not supported in topic discovery.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/conversational-interfaces/virtual-agent/dynamic-lang-detection-translation-enhanced-chat.html
release: australia
product: Virtual Agent
classification: virtual-agent
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 8
breadcrumb: [Localization options for Virtual Agent, Build and deploy, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Language detection and dynamic machine translation in Virtual Agent in enhanced chat

Enable a combination of language detection and machine translation for Virtual Agent to improve the chat experience for diverse users. You can designate fallback languages for locales or dynamically translate languages that are not professionally localized or are not supported in topic discovery.

## Why enable language detection and dynamic translation

Chat users are more comfortable having conversations in their preferred language. Their preferred language is set in the user's profile language preference. For example, Virtual Agent greets users in the preferred language specified in their user profile. If a user responds in another language, Virtual Agent can detect the change. Users receive a prompt regarding whether they'd like to switch the conversational language to the detected language. If they accept the prompt to switch to the detected language, that language becomes the conversational language for the remainder of the conversation. In many cases, users don't have control over their preferred language, particularly if they are guest users.

Preferred language is the language set in a user's profile. Detected language is the language a user actually types in a conversation.

Guest conversations don't support language detection if resumable guest sessions aren't enabled. Language detection and dynamic machine translation can still improve the chat experience for languages your organization hasn't authored topic content in. For example, your organization may routinely translate topic content into Spanish and French, but you can also enable Dynamic Translation on your ServiceNow® instance to support additional languages, such as Dutch and Danish, without authoring separate content for each one.

You can use language detection to support custom or locale-specific language codes as well. For example, you could designate Spanish \(es\) as the fallback language for Mexican Spanish \(es-mx\) to ensure that those users have a good customer experience.

Virtual Agent conversations can be dynamically translated. Virtual Agent uses platform translations and if no platform translations are found, then Dynamic Translation is used instead. If some conversations have been professionally translated, disable dynamic translation for those specific languages. Professional translations may be more accurate and of higher quality than machine translations. Before making a dynamic translation call, the Text Translations for Dynamic Translation \[sys\_cs\_dynamic\_translation\_text\] and Message \[sys\_ui\_message\] tables are checked to see if the text has been previously translated or already has a localization record. A dynamic translation call is only made if no translation exists in either table. After a dynamic translation call is made and that text is translated, that translated text is stored in the Text Translations for Dynamic Translation \[sys\_cs\_dynamic\_translation\_text\] table for future use. This table is cleared every 24 hours to ensure that the most up-to-date translations stored in the Message \[sys\_ui\_message\] table are being referenced. Storing previously translated text results in fewer dynamic translation calls to third-party translation services.

**Note:** You can use language detection independently of Dynamic Translation. Language detection only occurs at the beginning of the conversation, while a Topic Picker is present. It doesn't apply when a user tries to switch the language in the middle of a topic.

## How dynamic translation resolves and caches text

You can use Dynamic Translation during the localization process as well. If you're localizing conversations with professional linguists, you can enable Dynamic Translation while some topics and strings remain untranslated. When your deployment in that language is complete, you can disable Dynamic Translation, since professional translations are likely more accurate.

\[Omitted image "icon-video-link.png"\] Alt text: Video link [Virtual Agent Academy: Dynamically translate languages in Virtual Agent](https://www.youtube.com/watch?v=QiwwPii5rq4&list=PLkGSnjw5y2U79gjQuQW-2GBqzEccwFkWH&index=5) Watch this video for a demonstration of using Virtual Agent with Dynamic Translation.

Dynamic translation is applicable to:

-   Virtual Agent for LLM \(standard chat and enhanced chat\)
-   ServiceNow Otto panel

## Language detection and Dynamic Translation process

When you enable language detection and Dynamic Translation for Virtual Agent for other languages, a variety of diverse users gain access to your Virtual Agent chat environment.

Language detection is only applicable to the first utterance entered into the conversation. Conversational language switching cannot occur mid-conversation. Language detection prompts users with a question regarding whether they'd like to switch the conversational language during Virtual Agent enhanced chat conversations. When language detection is turned off, no conversational language switching can occur.

The default system language sets all users’ default session language. That user's default session language is what sets the conversational language. When a user types an utterance that is not recognized as the system language, the results depend upon your configuration for that language.

The following examples show how a conversational language can be impacted depending upon the language detection and dynamic translation settings:

<table id="table_r24_xr4_ftb"><thead><tr><th>

Language configuration

</th><th>

Results in Virtual Agent enhanced chat conversations

</th></tr></thead><tbody><tr><td>

Language detection is enabled, but not Dynamic Translation

</td><td>

Language responses can show up differently depending on whether those topics have been translated. The conversation language may continue in the detected language if translated content for those topics already exists. If translated content doesn't exist, the conversation continues in the preferred conversational language.

 If the detected language is a locale or other language code that has been configured with a fallback language, Virtual Agent asks the user if they want to switch the conversation to the fallback language.

 For example, if the detected language is Mexican Spanish \(mx-es\), and Spanish \(es\) has been designated as the fallback language, Virtual Agent asks: `I have detected you are typing in Spanish. Would you like to switch the conversation to Spanish? (Yes/No)`

 If the user selects **Yes**, the fallback language is used for topic discovery and topic display. This continues until the conversation ends.

 If the user selects **No**, Virtual Agent does not prompt them again during the conversation.

</td></tr><tr><td>

Language detection and Dynamic Translation are enabled

</td><td>

If the detected language is enabled for dynamic translation, Virtual Agent asks the user whether to switch the conversation to the detected language.

 For example, the preferred conversational language is in English, but the user types the first utterance in Spanish. The user receives a prompt asking whether they'd like to switch the conversation to Spanish. The prompt reads, `I have detected you're typing in Spanish. Would you like to switch the conversation to Spanish? (Yes/No)`

 If the user selects **No**, Virtual Agent doesn't prompt them again during the conversation and the conversation continues in English.

 If the user selects **Yes**, the user's prompt is translated to the detected language. In this example, the conversation continues in Spanish and Virtual Agent expects the user to continue chatting in Spanish. After the conversation ends and the user restarts a new conversation by reloading their browser or initially navigating to a portal with no conversation in progress, the prior conversational language \(Spanish in this example\) continues.

</td></tr></tbody>
</table>The language detection and dynamic machine translation process operates according to the following principles:

-   Language detection occurs only once per conversation, at the initial user input.

    If a user tries to change the language in the middle of a conversation, Virtual Agent returns an `I didn't understand` message.

-   When the conversation has closed and restarted, the language used in the next conversation is the preferred conversational language.
-   If a user's detected language is the same as the preferred language, the user does not switch languages.
-   If a user's detected language has no fallback language specified and dynamic translation is not enabled for it, the conversation continues in the preferred language.
-   If a user's detected language is not activated on the instance, the conversation continues in the preferred language. For more information, see [Activate a language](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/t_ActivateALanguage.md).

**Note:** If you create exclusion rules for Dynamic Translation, those excluded terms are honored during Dynamic Translation. For more information about the Exclusion Framework, see [Exclusion Framework in Dynamic Translation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/dyn-translation-exclusion-framework.md).

For more information on enabling language detection, see [Enable Dynamic Translation for languages in Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/enable-dynamic-lang-detection.md). For more information on enabling dynamic translation, see [Configure multilingual service for ServiceNow Otto applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/enable-dynamic-translation-for-now-assist-applications.md).

**Note:** AI Search results aren't translated.

## Dynamic Translation and Agent Chat

If Dynamic Translation is enabled on Virtual Agent but turned off for Agent Chat, the live agent will see what the user sees. If the user started the conversation in another language and the conversational language switches, then the live agent will see the conversation in the user's detected language. This may cause some confusion for both the agent and the customer. To resolve this issue, consider turning on Dynamic Translation for Agent Chat as well. For details, see [Configuring Dynamic Translation for Agent Chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/agent-chat/configure-dtac.md).

## Supported languages

For better results, install the ServiceNow language plugins for each language that uses dynamic translation. For a detailed list of language plugins, see [Activate a language](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/t_ActivateALanguage.md).

You can enable dynamic translation for languages that are not currently supported on the ServiceNow platform. For details, see [Enable Dynamic Translation for an unsupported language](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/enable-dt-unsupported-language.md).

## Supported channels

Dynamic Translation for Virtual Agent is currently supported in the following channels:

-   ServiceNow chat widget
-   Microsoft Teams
-   Slack

**Note:** The Virtual Agent topic test window may identify user utterances from Microsoft Teams or other adapters as `sysparm_search_text`. Dynamic Translation will translate this content as well.

The following channels don't support Dynamic Translation for Virtual Agent:

-   ServiceNow mobile client
-   WhatsApp
-   Twilio SMS

**Parent Topic:**[Localization options for Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/multi-language-options-va.md)

