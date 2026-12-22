---
title: Configure context passing for Five9
description: Send the caller's language, call reason, and other details from Five9 to a ServiceNow voice assistant, so callers don't have to repeat information.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/configure-context-passing-five9.html
release: australia
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 4
keywords: [Five9, context passing, x-snc-context, IVR script, SIP header]
breadcrumb: [Integrate voice assistant with Five9, Integrating voice assistant with CCaaS provider, Deploy AI voice agents, AI Agent Studio \(legacy\), Enable AI experiences]
---

# Configure context passing for Five9

Send the caller's language, call reason, and other details from Five9 to a ServiceNow voice assistant, so callers don't have to repeat information.

## Before you begin

-   The voice assistant must be integrated with Five9. See [Integrate ServiceNow voice assistant with Five9](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/integrate-voice-service-with-five9.md).
-   The voice assistant must be configured to speak each language that you plan to pass.
-   Five9 VCC Administrator access is required to edit the interactive voice response \(IVR\) script for your campaign.

Role required: sn\_aia.admin

## About this task

Your Five9 call flow adds the context to the call in the `x-snc-context` SIP header before it transfers the call to the voice assistant. The values can come from anything your call flow already has, such as a menu choice or a customer record lookup. The values can also come from answers that a Five9 IVA Studio task collects from the caller.

ServiceNow requires the `x-snc-context` and `x-snc-param` header names, the `snContext=` prefix, the JSON field names, and single URL-encoding. Your Five9 setup defines the rest, such as list and module names, where they sit in the script, and where the values come from.

For more information about the context values and limits, see [Context passing for ServiceNow voice assistants](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/voice-context-passing.md).

## Procedure

1.  Turn on context passing in the voice assistant.

    1.  Navigate to **All** &gt; **Conversational Interfaces** &gt; **Assistant Designer** &gt; **Assistants**.

    2.  Find the voice assistant that's connected to Five9 and select **Edit**.

    3.  Select the **Settings** tab, then select **Communication channels**.

    4.  In the **Context passing** section, select **Manage context passing**.

    5.  Turn on **Enable context passing**, then turn on **Call reason** and **Custom variables** if you plan to send them.

        \[Omitted image "ai-voice-assistant-context-passing-panel-open.png"\] Alt text: Communication channels page with the Context passing panel open, showing Enable context passing turned on, Language selection marked Enabled, and the Call reason and Custom variables switches.

        For a description of each setting, see [Create an AI voice assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/create-an-ai-voice-service.md).

    6.  Select **Save**.

    Repeat this step in each ServiceNow instance that receives calls from Five9.

2.  In your Five9 call flow, build the context value.

    The context is a JSON object. Include only the groups and fields that you need.

    |Field|Description|
    |-----|-----------|
    |`user.language`|Language code for the conversation, such as `en` or `es-MX`.|
    |`user.call_reason`|Short description of why the person is calling.|
    |`custom`|Other details as name and value pairs. Send every value as text. You can use any names that stay within the limits. See [Limits and validation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/voice-context-passing.md).|

    The following example shows the format. It isn't a complete schema.

    ```
    {"user":{"language":"en","call_reason":"laptop repair"},"custom":{"details":"laptop screen is flickering"}}
    ```

    URL-encode the value, and prefix it with `snContext=`. The voice assistant decodes the value once, so it must arrive URL-encoded exactly once. If any step in your call path decodes the value before it reaches the voice assistant, add one layer of encoding for each decoder. For example, a value that a Five9 IVA Studio task builds needs two layers, because Studio removes one when it returns the value to the IVR script.

3.  In the IVR script, add the context value to the list that your ServiceNow transfer module sends, using a **Set Variable** module.

    Add the module before the module that transfers the call to the voice assistant, and before any step that copies the list to a call variable for reporting. Use the following function:

    ```
    PUT(ToIVA, "x-snc-context", *context value*)
    ```

    `ToIVA` is an example list name, not a reserved Five9 name. Use the name of the list that's configured on your transfer module. If the names don't match, ServiceNow receives no context. Five9 sends each entry in the list as a SIP header. The list must also contain the `x-snc-param` entry that you added when you integrated Five9, and its instance value must match the instance that receives the call. For more information about IVR scripts, see the [Five9 documentation](https://documentation.five9.com).

4.  Verify the setup.

    1.  Place a test call through the Five9 campaign.

        The voice assistant answers in the passed language when that language is configured on the assistant as a secondary language. Otherwise, it uses its default language, even when the header is valid.

    2.  In Five9, copy the list to a call variable that's enabled for reporting, and check what Five9 sent.

        Restrict access to the report, and mask the `x-snc-param` value and caller numbers before you share it.

        A correctly encoded context value starts with `%7B%22user%22`. If it starts with `%257B`, it has one layer too many. If it starts with `{"user"`, it has one layer too few.

        With the wrong number of layers, the call still connects, but the voice assistant ignores the context and uses its default greeting.

    3.  In your ServiceNow instance, navigate to **Interactions** and open the interaction for the test call.

    4.  Check the **User language** and **Call Reason** fields on the interaction.

    5.  Select the **Interaction Context** tab and check the `custom_context_data` row.

        For more information, see Context passing for voice assistants.


## Result

Calls that reach the voice assistant through Five9 start in the passed language, and the call reason and custom variables are stored with the interaction.

**Parent Topic:**[Integrate ServiceNow voice assistant with Five9](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/integrate-voice-service-with-five9.md)

