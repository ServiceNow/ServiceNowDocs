---
title: Configure context passing for Genesys Cloud \(WebSocket\)
description: Send the caller's language, call reason, and custom variables from Genesys Cloud to a ServiceNow voice assistant over WebSocket.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/configure-context-passing-genesys-audio-connector.html
release: australia
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 3
keywords: [context passing, Genesys Cloud, Audio Connector, WebSocket, snContext]
breadcrumb: [Integrate voice assistant with Genesys \(WebSocket\), Integrating voice assistant with CCaaS provider, Deploy AI voice agents, AI Agent Studio \(legacy\), Enable AI experiences]
---

# Configure context passing for Genesys Cloud \(WebSocket\)

Send the caller's language, call reason, and custom variables from Genesys Cloud to a ServiceNow voice assistant over WebSocket.

## Before you begin

-   The voice assistant must be integrated with Genesys Cloud over WebSocket. See [Integrate ServiceNow voice assistant with Genesys Cloud service \(WebSocket\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/integrate-voice-service-with-genesys.md).
-   A published Architect inbound call flow with a Call Audio Connector action must use the Audio Connector integration for your voice assistant.
-   The voice assistant must be configured to speak each language that you plan to pass.
-   You must have Genesys Cloud access to edit and publish Architect flows.

Role required: sn\_aia.admin

## About this task

Your Architect inbound call flow sends the context value as an input session variable named `snContext` on the **Call Audio Connector** action. The context value has no prefix and isn't encoded. For more information about the context values and limits, see [Context passing for ServiceNow voice assistants](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/voice-context-passing.md).

## Procedure

1.  Turn on context passing in the voice assistant.

    1.  Navigate to **All** &gt; **Conversational Interfaces** &gt; **Assistant Designer** &gt; **Assistants**.

    2.  Find the voice assistant that's connected to Genesys Cloud over WebSocket and select **Edit**.

    3.  Select the **Settings** tab, then select **Communication channels**.

    4.  In the **Context passing** section, select **Manage context passing**.

    5.  Turn on **Enable context passing**, then turn on **Call reason** and **Custom variables** if you plan to send them.

        For a description of each setting, see [Create an AI voice assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/create-an-ai-voice-service.md).

    6.  Select **Apply**, then select **Save**.

    Repeat this step in each ServiceNow instance that receives calls from this provider.

2.  In Genesys Cloud Architect, get the values in your inbound call flow.

    Before the **Call Audio Connector** action, your inbound call flow requires the language code, the call reason, and any custom variables stored as variables, for example `Task.language`. The values can come from a bot flow that asks the caller, a menu choice, a data lookup, or a fixed value.

    If a bot flow collects the language, use a List slot type. Set the values to language codes, such as `es-MX`. Set the synonyms to what callers say, such as "Mexican Spanish."

3.  Add the `snContext` session variable to the **Call Audio Connector** action.

    1.  Open the **Call Audio Connector** action.

    2.  Under **Session Variables - Inputs**, add a variable.

    3.  Set **Variable Name** to `snContext`.

    4.  Set **Value To Assign** with an expression that writes the context value.

        Don't add `snContext=` in front, and don't encode the value.

        The following example expression comes from a test setup. Your variables differ. The result must be the context value, for example `{"user":{"language":"es-MX"}}`.

        ```
        "{\"user\":{\"language\":\"" + Task.language + "\"" +
        If(Task.callReason != "", ",\"call_reason\":\"" + Task.callReason + "\"", "") +
        "},\"custom\":{\"contractor\":\"" + Task.contractor + "\"}}"
        ```

        **Important:** Enter the name exactly as `snContext`.

    5.  Save and publish the flow.

    Other session variables that you already send work as before.

4.  Verify the setup.

    1.  Place a test call to the number that your call flow sends to the voice assistant.

        The voice assistant answers in the passed language and acknowledges the reason for the call.

    2.  In Architect, open the inbound call flow, select **Execution History**, and select your call to see the value that your flow built.

    3.  In your ServiceNow instance, navigate to **Interactions** and open the interaction for the test call.

    4.  Check the **User language** and **Call Reason** fields on the interaction.

    5.  Select the **Interaction Context** tab and check the `custom_context_data` row.

        For more information, see Context passing for voice assistants.


## Result

Calls that reach the voice assistant over WebSocket start in the passed language, and the call reason and custom variables are stored with the interaction.

**Parent Topic:**[Integrate ServiceNow voice assistant with Genesys Cloud service \(WebSocket\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/integrate-voice-service-with-genesys.md)

