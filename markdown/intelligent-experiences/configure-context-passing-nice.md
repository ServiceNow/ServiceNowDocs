---
title: Configure context passing for NICE CXone
description: Send the caller's language, call reason, and custom variables from NICE CXone to a ServiceNow voice assistant, so callers don't have to repeat information.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/configure-context-passing-nice.html
release: australia
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 3
keywords: [context passing, NICE CXone, Studio, SIP header, x-snc-context]
breadcrumb: [Integrate voice assistant with Nice CXone, Integrating voice assistant with CCaaS provider, Deploy AI voice agents, AI Agent Studio \(legacy\), Enable AI experiences]
---

# Configure context passing for NICE CXone

Send the caller's language, call reason, and custom variables from NICE CXone to a ServiceNow voice assistant, so callers don't have to repeat information.

## Before you begin

-   The voice assistant must be integrated with NICE CXone. See [Integrate ServiceNow voice assistant with Nice CXone](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/integrate-voice-service-with-nice.md).
-   A Studio script must add the `x-snc-param` header from the voice assistant's **Communication channels** page and place the call with **Placecall**.
-   The voice assistant must be configured to speak each language that you plan to pass.
-   NICE CXone access must be available to edit and save Studio scripts.

Role required: sn\_aia.admin

## About this task

Your Studio script builds the context value and adds it to the call as the `x-snc-context` SIP header, next to the `x-snc-param` header that it already sends. The voice assistant reads the header when the call arrives. For more information about the context values and limits, see [Context passing for ServiceNow voice assistants](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/voice-context-passing.md).

## Procedure

1.  Turn on context passing in the voice assistant.

    1.  Navigate to **All** &gt; **Conversational Interfaces** &gt; **Assistant Designer** &gt; **Assistants**.

    2.  Find the voice assistant that's connected to NICE CXone and select **Edit**.

    3.  Select the **Settings** tab, then select **Communication channels**.

    4.  In the **Context passing** section, select **Manage context passing**.

    5.  Turn on **Enable context passing**, then turn on **Call reason** and **Custom variables** if you plan to send them.

        For a description of each setting, see [Create an AI voice assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/create-an-ai-voice-service.md).

    6.  Select **Apply**, then select **Save**.

    Repeat this step in each ServiceNow instance that receives calls from this provider.

2.  In NICE CXone Studio, build the context value in a **Snippet** action.

    1.  Open the script that sends calls to the voice assistant.

    2.  Add a **Snippet** action before the **Sipputheader** actions and the **Placecall** action.

    3.  In the **Snippet**, build the context value from your script's own values.

        The following example comes from a test setup and uses fixed values. It isn't code to paste as is. It shows which values go where and the steps that put the result in the format that the voice assistant requires. Your script depends on how your contact center is set up, so adapt the example to your own script.

        ```
        DYNAMIC ctx
        ASSIGN ctx.user.language = "en"
        ASSIGN ctx.user.call_reason = "Create incident"
        ASSIGN ctx.custom.customer_tier = "Gold plus"
        ASSIGN ctxJson = "{ctx.asjson()}"
        ASSIGN ctxEncoded = ctxJson.urlencode()
        ASSIGN ctxEncoded = ctxEncoded.replace('+','%20')
        ASSIGN sncContext = "snContext={ctxEncoded}"
        ```

        |Part of the example|What it does|In your script|
        |-------------------|------------|--------------|
        |`ctx.user.language`, `ctx.user.call_reason`, and `ctx.custom` lines|Sets the language, the call reason, and the custom variables.|Use your script's own values. Add one `ctx.custom` line for each custom variable, and leave out any value that you don't have.|
        |`ctx.asjson()`|Turns the values into the context value format.|Keep this step.|
        |`urlencode()`|URL-encodes the context value once.|Keep this step.|
        |`replace('+','%20')`|Writes spaces as `%20` instead of `+`, so spaces in values come through correctly.|Keep this step.|
        |`"snContext={ctxEncoded}"`|Adds `snContext=` in front and saves the result in `sncContext`.|Keep this step. You can use another variable name if the next step uses the same name.|

3.  Add the `x-snc-context` header to the call.

    1.  Add a **Sipputheader** action after the **Snippet** and before **Placecall**.

    2.  Set **Header Name** to `x-snc-context`, and set **Header Value** to the variable that holds the context value, for example `{sncContext}`.

    3.  Leave your other headers, including `x-snc-param`, as they are.

    4.  Save the script.

    **Important:** Encode the value once only, and keep `snContext=` in front. Otherwise the voice assistant starts the call as if nothing was passed.

4.  Verify the setup.

    1.  Place a test call to the number that your call flow sends to the voice assistant.

        The voice assistant answers in the passed language and acknowledges the reason for the call.

    2.  In your ServiceNow instance, navigate to **Interactions** and open the interaction for the test call.

    3.  Check the **User language** and **Call Reason** fields on the interaction.

    4.  Select the **Interaction Context** tab and check the `custom_context_data` row.

        For more information, see Context passing for voice assistants.


## Result

Calls that reach the voice assistant through NICE CXone start in the passed language, and the call reason and custom variables are stored with the interaction.

**Parent Topic:**[Integrate ServiceNow voice assistant with Nice CXone](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/integrate-voice-service-with-nice.md)

