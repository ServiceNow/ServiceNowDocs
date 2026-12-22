---
title: Context passing for ServiceNow voice assistants
description: Context passing sends the caller's language, call reason, and custom data from a Contact Center as a Service \(CCaaS\) provider to a ServiceNow voice assistant.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/voice-context-passing.html
release: australia
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 8
keywords: [context passing, call reason, custom variables, x-snc-context, CCaaS, voice assistant]
breadcrumb: [Create an AI voice assistant, Deploy AI voice agents, AI Agent Studio \(legacy\), Enable AI experiences]
---

# Context passing for ServiceNow voice assistants

Context passing sends the caller's language, call reason, and custom data from a Contact Center as a Service \(CCaaS\) provider to a ServiceNow voice assistant.

Your CCaaS call flow often has information about a call before it reaches the voice assistant. For example, the caller may have chosen a language or a menu option. With context passing, the CCaaS provider sends this information along with the call. The voice assistant uses it from the start of the conversation.

## Information you can pass

-   **Language**

    The language code for the conversation, such as `en` or `es-MX`. Language selection turns on when you turn on context passing. The voice assistant must offer every language that the CCaaS provider passes. See [How the voice assistant uses the context](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/voice-context-passing.md).

-   **Call reason**

    A short description of why the person is calling, such as "laptop repair." The call reason can be up to 500 characters. When call reason matching is turned on, the voice assistant also uses the call reason to route the conversation. See [Call reason matching](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/voice-context-passing.md).

-   **Custom variables**

    Any other details as name-value pairs, such as a description of the issue. Custom variables are stored with the interaction.


## Supported CCaaS providers

Context passing is supported with the following CCaaS providers:

-   Amazon Connect. See [Configure context passing for Amazon Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/configure-context-passing-amazon-connect.md).
-   Five9. See [Configure context passing for Five9](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/configure-context-passing-five9.md).
-   Genesys Cloud \(WebSocket\). See [Configure context passing for Genesys Cloud \(WebSocket\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/configure-context-passing-genesys-audio-connector.md).
-   Genesys Cloud \(SIP\). See [Configure context passing for Genesys Cloud \(SIP\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/configure-context-passing-genesys-sip.md).
-   NICE CXone. See [Configure context passing for NICE CXone](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/configure-context-passing-nice.md).

If you select a CCaaS provider that doesn't support context passing, the **Context passing** section on the **Communication channels** page is unavailable.

## How context passing works

1.  You turn on context passing for the voice assistant on the **Communication channels** page. See [Create an AI voice assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/create-an-ai-voice-service.md).
2.  Your CCaaS call flow collects or looks up the values, for example from a menu choice or a customer record.
3.  The call flow adds the values to the call in the format that the voice assistant expects, then transfers the call to the voice assistant.
4.  The voice assistant plays the opening message that's configured for the voice assistant. If the passed language is a secondary language of the voice assistant, it then plays the welcome message in that language. The rest of the conversation continues in that language.
5.  If a call reason was passed, the voice assistant states it after the welcome message. For example, "I see you're calling about laptop repair." The assistant doesn't ask what the caller needs. Write the welcome message without a question such as "How can I help you?"
6.  The voice assistant stores the language and call reason with the interaction, and the custom variables in the interaction context.

Context passing is turned off by default. If context passing is off, the voice assistant ignores any context that the CCaaS provider sends.

## Context format

The context is a JSON object with the following groups. All groups are optional.

```
{
  "user": {
    "language": "en",
    "call_reason": "laptop repair"
  },
  "custom": {
    "details": "laptop screen is flickering"
  }
}
```

The context format is the same for every provider. Where the context goes and how it's written depend on the provider.

|CCaaS provider|Where the context goes|Name|How the value is written|
|--------------|----------------------|----|------------------------|
|Amazon Connect|Contact attributes, which the ServiceNow Lambda function sends|`sn_language`, `sn_call_reason`, `sn_custom_`*name*|One plain value for each attribute. The Lambda function builds the context.|
|Five9|SIP header|`x-snc-context`|`snContext=` followed by the context, URL-encoded once when the voice assistant receives it|
|Genesys Cloud \(SIP\)|UUI \(User-to-User Information\) data on the transfer|The value starts with `snContext=`|`snContext=` followed by the context, not encoded|
|Genesys Cloud \(WebSocket\)|Input session variable on the Call Audio Connector action|`snContext`|The context only, not encoded|
|NICE CXone|SIP header|`x-snc-context`|`snContext=` followed by the context, URL-encoded once, with spaces written as `%20`|

**Important:** Keep the exact context format. If the context is malformed, or a value isn't in an accepted format, the voice assistant can't use it. For example, the language must be a language code such as `es-MX`. The voice assistant saves custom variables only when **Custom variables** is turned on. Send only the information that you're comfortable storing with the interaction.

## Limits and validation

|Item|Limit or behavior|
|----|-----------------|
|Call reason length|500 characters. A longer value is truncated to 500 characters. The call reason is saved once, at the start of the call.|
|Custom variable name length|64 characters|
|Custom variable value length|256 characters. A longer value isn't shortened. The whole entry is left out.|
|Number of custom variables|20. The first 20 valid entries are kept.|
|Total size of custom variables|4,000 characters. Entries are left out from the end until the total fits.|
|Value type|Text only. Send numbers and true or false values as text, for example `"42"`. Other value types are left out.|

An entry is also left out if its name is empty, or if its name or value contains control characters, such as a line break or a tab. The other valid entries are still saved, and the call continues.

If the context, or the `custom` group in it, isn't a JSON object, the request is rejected and the call doesn't start.

## How the voice assistant uses the context

**Language**

The voice assistant first checks for an exact match between the passed language code and its own languages. If there isn't one, it compares only the base language, such as `es` in `es-MX`.

|Voice assistant languages and the passed code|Result|
|---------------------------------------------|------|
|One language is configured.|Language selection doesn't run. The passed language is ignored, and the call uses the voice assistant's language.|
|Several languages are configured, and the code matches one. The match is exact, or the language is the only one with that base, such as `es` with only `es-MX` configured.|The language menu is skipped. The call opens in that language.|
|Several languages are configured, and the code matches more than one, such as `en` with `en-US`, `en-GB`, and `en-AU` configured.|The language menu plays, and the caller chooses.|
|Several languages are configured, and the code matches none or isn't a valid code.|The language menu plays, and the caller chooses.|

The opening message is fixed. It plays as written, in the language that you wrote it in, whatever language is passed. The welcome message plays in the passed language when that language is a secondary language of the voice assistant.

**Call reason**

The voice assistant uses the call reason to start the AI agent that handles it. It also opens with the call reason, for example, "I see you're calling about laptop repair," instead of asking the caller what they need. You can't change what the voice assistant says about the call reason. Write the welcome message without a question such as "How can I help you?" so that it doesn't conflict with the call reason. See Call reason matching.

**Custom variables**

The voice assistant doesn't use custom variables during the call. They're kept with the interaction for admins, and they can be passed to a live agent if the call is transferred.

**Values stay fixed for the call**

Passed values stay the same for the whole call, so a caller can't change them by what they say. If anything during the call tries to save a new value under the same name, the change is ignored.

## Call reason matching

When you turn on **Call reason** in the **Context passing** panel, the voice assistant uses the call reason to determine the first step of the conversation:

-   If the call reason matches an AI voice agent, the assistant acknowledges the reason and starts that agent. If the agent requires authentication, the caller is authenticated first.
-   If no AI voice agent matches, the assistant asks the caller to confirm the reason. If the caller confirms, the assistant uses your fallback, such as a live agent transfer. If the caller says the reason is wrong, the assistant asks what the caller needs help with. If the caller says something else, the conversation continues based on what they said.

If no call reason is passed, the conversation starts as usual.

**Important:** Call reason matching uses generative AI. Results can vary, and the assistant may match a call reason to the wrong agent. Test your voice assistant with realistic call reasons and review the results before you activate it.

## Where context is stored

The voice assistant saves the language and call reason on the interaction for the call. It saves the custom variables in the interaction context, only when **Custom variables** is turned on. Admins can open it later to see what each call received. If the voice assistant transfers the call to a live agent, the context can pass to the agent too. For details about the stored records, see [AI voice agent reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/voice-agent-reference.md).

## Check what the voice assistant received

1.  Make a test call to a number that your CCaaS provider sends to the voice assistant.
2.  In your ServiceNow instance, navigate to **Interactions** and open the interaction for the test call.
3.  Check the **User language** and **Call Reason** fields on the interaction.
4.  Select the **Interaction Context** tab and find the `custom_context_data` row. It holds the custom variables that the voice assistant received, for example `{"contractor":"no"}`.

You can also open the Interaction Context table directly to view the custom variables.

