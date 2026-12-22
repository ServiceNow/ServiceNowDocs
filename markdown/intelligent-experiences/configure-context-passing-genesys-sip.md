---
title: Configure context passing for Genesys Cloud \(SIP\)
description: Send the caller's language, call reason, and custom variables from Genesys Cloud to a ServiceNow voice assistant over SIP.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/configure-context-passing-genesys-sip.html
release: australia
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 4
keywords: [context passing, Genesys Cloud, SIP, UUI data, Architect]
breadcrumb: [Integrate voice assistant with Genesys \(SIP\), Integrating voice assistant with CCaaS provider, Deploy AI voice agents, AI Agent Studio \(legacy\), Enable AI experiences]
---

# Configure context passing for Genesys Cloud \(SIP\)

Send the caller's language, call reason, and custom variables from Genesys Cloud to a ServiceNow voice assistant over SIP.

## Before you begin

-   The voice assistant must be integrated with Genesys Cloud over SIP. See [Integrate ServiceNow voice assistant with Genesys Cloud service \(SIP\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/integrate-voice-service-with-genesys-sip.md).
-   A published Architect inbound call flow with a **Transfer to SIP** action must send calls to the voice assistant.
-   The voice assistant must be configured to speak each language that you plan to pass.
-   Genesys Cloud access is required to edit and publish Architect flows.

Role required: sn\_aia.admin

## About this task

Your Architect inbound call flow builds the context value and attaches it to the call as User-to-User Information \(UUI\) data. When the flow transfers the call to the voice assistant over SIP, the UUI data goes with it. For more information about the context values and limits, see [Context passing for ServiceNow voice assistants](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/voice-context-passing.md).

## Procedure

1.  Turn on context passing in the voice assistant.

    1.  Navigate to **All** &gt; **Conversational Interfaces** &gt; **Assistant Designer** &gt; **Assistants**.

    2.  Find the voice assistant that's connected to Genesys Cloud over SIP and select **Edit**.

    3.  Select the **Settings** tab, then select **Communication channels**.

    4.  In the **Context passing** section, select **Manage context passing**.

    5.  Turn on **Enable context passing**, then turn on **Call reason** and **Custom variables** if you plan to send them.

        For a description of each setting, see [Create an AI voice assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/create-an-ai-voice-service.md).

    6.  Select **Apply**, then select **Save**.

    Repeat this step in each ServiceNow instance that receives calls from this provider.

2.  In Genesys Cloud Architect, get the values in your inbound call flow.

    Before the **Transfer to SIP** action, your inbound call flow requires the language code, the call reason, and any custom variables stored as variables, for example `Task.language`. The values can come from a bot flow that asks the caller, a menu choice, a data lookup, or a fixed value.

    If a bot flow collects the language, use a List slot type. Set the values to language codes, such as `es-MX`. Set the synonyms to what callers say, such as "Mexican Spanish."

3.  Build the context value.

    1.  After the flow has the values and before **Transfer to SIP**, add an **Update Data** action.

    2.  Add a String variable, for example `Task.snContext`.

    3.  Set its value with an expression that writes `snContext=` followed by the context value.

        Don't encode the value.

        The following example expression comes from a test setup. Its variables come from that setup's bot flow, so yours differ.

        ```
        "snContext={\"user\":{\"language\":\"" + Task.language + "\"" +
        If(Task.callReason != "", ",\"call_reason\":\"" + Task.callReason + "\"", "") +
        "},\"custom\":{\"contractor\":\"" + Task.contractor + "\"}}"
        ```

        Filled in, the value must look like this:

        ```
        snContext={"user":{"language":"es-MX","call_reason":"book a flight to Paris"},"custom":{"contractor":"no"}}
        ```

        **Important:** Start the value with `snContext=`. The voice assistant looks for that name in the UUI data, so the value can sit next to UUI values that you already send.

4.  Send the context value as UUI data.

    1.  Add a **Set UUI Data** action after **Update Data** and before **Transfer to SIP**.

    2.  Set **Outgoing UUI Data** to **For Transfers**, with the value `Task.snContext`.

    3.  Save and publish the flow.

    The flow runs **Update Data**, **Set UUI Data**, and then **Transfer to SIP**. If you already send UUI values, append the `snContext=` value to your existing UUI value. The voice assistant receives the context as long as the `snContext` key is present in the UUI data.

5.  Verify the setup.

    1.  Place a test call to the number that your call flow sends to the voice assistant.

        The voice assistant answers in the passed language and acknowledges the reason for the call.

    2.  In Architect, open the inbound call flow, select **Execution History**, and select your call to see the values that your flow built.

    3.  In your ServiceNow instance, navigate to **Interactions** and open the interaction for the test call.

    4.  Check the **User language** and **Call Reason** fields on the interaction.

    5.  Select the **Interaction Context** tab and check the `custom_context_data` row.

        For more information, see Context passing for voice assistants.


## Result

Calls that reach the voice assistant through Genesys Cloud over SIP start in the passed language, and the call reason and custom variables are stored with the interaction.

**Parent Topic:**[Integrate ServiceNow voice assistant with Genesys Cloud service \(SIP\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/integrate-voice-service-with-genesys-sip.md)

