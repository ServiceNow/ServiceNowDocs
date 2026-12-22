---
title: Multilingual service for AI applications
description: AI applications use the multilingual capabilities of large language models \(LLMs\) to translate user-generated content.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/translation-for-now-assist.html
release: brazil
topic_type: concept
last_updated: "2026-11-20"
reading_time_minutes: 6
keywords: [Translation, Now Assist, Generative AI, GenAI, Native translation]
breadcrumb: [Configure multilingual service for ServiceNow Otto applications, AI Admin Hub Settings, Exploring AI Admin Hub, AI Admin Hub, Generative AI skills, Enable AI Experiences]
solution_area: Platform
solution_area_id: SOLU014
---

# Multilingual service for AI applications

AI applications use the multilingual capabilities of large language models \(LLMs\) to translate user-generated content.

## Multilingual service overview

You can configure the multilingual services for AI applications to communicate with your users in their preferred languages. The LLM detects the language used based on the user's language choice in their Language &amp; Region preferences or the contents of the text, such as a conversation message.

Multilingual support is enabled for multiple LLM providers, such as Now LLM Service, Microsoft Azure OpenAI, Anthropic Claude, and Google Gemini. Azure OpenAI offers the most language support on the ServiceNow AI Platform.

## How the different multilingual services work

The inherent multi-language capabilities of the LLM is called native translation. In native translation, text is sent as-is to the model and the model responds in the user's language. For example, if a user sends a message in Spanish, the multilingual LLM supports Spanish, so it receives the Spanish input directly from the user. It then generates a response in Spanish, regardless of the language used in the source material it uses to create that response.

For Dynamic Translation, when non-English content is detected, the translation service translates the content to English before sending the request to the large language model \(LLM\). The response from the LLM is translated back into the user's preferred language, then displayed to the user. For example, a user enters a message in Slovenian. Dynamic Translation translates the Slovenian to English before submitting the message to the LLM. The LLM generates a response in English, and then Dynamic Translation translates that response to Slovenian to show to the user.

If you enable both native translation and Dynamic Translation, native translation has preference and is used first.

If you have native translation enabled, the LLM checks the user's language to see if it is supported. If the language is supported, only native translation is used and no Dynamic Translation occurs. A small number of languages are not yet natively supported by all models. Dynamic Translation is automatically applied to address this for unsupported languages. Additionally, if you have native translation enabled, then LLM requests that return outputs in the fallback language will not be translated by Dynamic Translation. Otherwise, they’ll be returned as-is to the user. This process helps increase skill performance and decrease latency.

**Note:** If you want to add a language that is not part of the regularly configured languages, you can do so. See the following section on this page: Adding languages beyond the P1, P2, and P3 language groups.

## Native translation

Supported languages are categorized into three basic groups.

P1 languages have the strongest native support across most model providers, meaning high-quality translation and generative capabilities with fewer errors. Nuance, idioms, and context are usually handled well because these languages are deeply integrated into the models.

P2 languages are supported natively by smaller ServiceNow models and most external providers, but not by every model \(for example, Canadian French and Dutch may be exceptions\). Accuracy is good, but there may be occasional gaps in nuanced understanding compared to P1 languages.

P3 languages include a broader set of languages supported by major providers like Microsoft Azure OpenAI, Google Gemini, and Anthropic Claude, but not natively by ServiceNow’s own large models. While coverage is comprehensive, these languages generally have less training depth, so subtle tone or idiomatic expressions may be harder to capture perfectly.

-   P1
    -   English
    -   French
    -   German
    -   Italian
    -   Spanish
    -   Brazilian Portuguese
-   P2
    -   Canadian French
    -   Japanese
    -   Dutch
-   P3
    -   Swedish
    -   Finnish
    -   Czech
    -   Hebrew
    -   Hungarian
    -   Korean
    -   Norwegian
    -   Polish
    -   Portuguese
    -   Russian
    -   Simplified Chinese
    -   Traditional Chinese
    -   Thai
    -   Turkish
    -   Arabic
    -   Danish

Specific models vary in their support.

-   ServiceNow Large Language Model v1 \(Llama 3.3 70B\) supports only English natively.
-   ServiceNow Large Language Model v2 \(GPT-OSS\) supports English, French, German, Spanish, and Italian natively.
-   ServiceNow Small Language Model v1 \(Mistral Nemo 12B\) and v2 \(Apriel\) supports all P1 and P2 languages.
-   Microsoft Azure OpenAI GPT-4.1 and GPT-4.1-mini support more than 80 languages, including P1, P2, and P3.
-   Google Gemini 2.5 Flash/2.5 Pro currently does not support French Canadian natively.
-   Anthropic Claude 4.0 Sonnet currently does not support French Canadian or Dutch natively.

## Adding languages beyond the P1, P2, or P3 language groups

Some providers, such as Azure OpenAI, offer additional language support beyond the P1, P2, and P3 language groups previously described. You can configure your instance to include additional languages.

**Note:** Before adding a language that is not in the P1, P2, or P3 groups, confirm whether the language is supported by the provider. If you add a language that isn't supported, you may get unexpected results. The LLM might fail to detect the language, or it might not translate effectively.

-   **Ensure the language is active on the sys\_language table.**

    Create a record for the language if necessary. The record should include the language name and code. The **Active** field should be set to true.

-   **Enable the language for the AI model.**
    -   Navigate to the sys\_generative\_ai\_model\_config table and open the record for the model you want to add the language to, such as gpt\_small by Azure OpenAI.

        **Note:** To make an addition to the language support for AI Search, edit the record for the model named E5FT. After updating, you must reindex all sources in the new language.

    -   In the **Supported languages** list, add the language, then save the record.
-   **Activate the language for AI applications.**
    -   Navigate to **All** &gt; **AI Admin Hub** &gt; **Settings** and open the **Multilingual service** tab.
    -   Scroll to the provider you edited, then select **Edit**.
    -   Select the language you added and save.

        **Note:** If you don't see your language as an option, ensure that the language is on the sys\_language table and **Active** is set to true.


**Note:** If semantic search is not working even after installing a language and enabling it for AI Search, you may need to clear the embedding model cache. To clear cache, run the following: `GlideCacheManager.flush("ais_semantic_embedding_model_cache");`.

## Dynamic Translation

Dynamic Translation for AI uses the Microsoft Azure OEM translation service through ServiceNow. Most languages available as a language pack on the ServiceNow platform are supported by Microsoft Azure OEM. Self-localized languages \(languages other than the default language packs\) aren't supported.

-   For the list of available language packs, see [Activate a language](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_ActivateALanguage.md).
-   For more information about Microsoft Azure OEM, see [Microsoft Azure OEM for Dynamic Translation in AI Applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/dynamic-translation-na-ms-azure-oem.md).

## Choosing a translation service

There are different factors that can go into your decision to use one translation service over the other, such as latency and quality of translation. Your entitlements determine what is available to you, but there are no additional costs associated with native translation service.

**Note:** The native translation service is included in Pro Plus and Enterprise licenses, by default.

For more information on tracking AI usage, see [Monitoring Now Assist usage in Subscription Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/monitoring-now-assist-usage.md).

## Enabling translation for AI applications

For details about activating multilingual services for AI applications, see [Configure multilingual service for ServiceNow Otto applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/enable-dynamic-translation-for-now-assist-applications.md).

**Parent Topic:**[Configure multilingual service for ServiceNow Otto applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/enable-dynamic-translation-for-now-assist-applications.md)

