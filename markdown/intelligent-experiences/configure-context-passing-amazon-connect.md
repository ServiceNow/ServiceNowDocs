---
title: Configure context passing for Amazon Connect
description: Send the caller's language, call reason, and custom variables from Amazon Connect to a ServiceNow voice assistant, so callers don't have to repeat information.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/configure-context-passing-amazon-connect.html
release: australia
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 6
keywords: [context passing, Amazon Connect, AWS Lambda, contact attributes]
breadcrumb: [Integrate voice assistant with Amazon Connect, Integrating voice assistant with CCaaS provider, Deploy AI voice agents, AI Agent Studio \(legacy\), Enable AI experiences]
---

# Configure context passing for Amazon Connect

Send the caller's language, call reason, and custom variables from Amazon Connect to a ServiceNow voice assistant, so callers don't have to repeat information.

## Before you begin

-   The voice assistant must be integrated with Amazon Connect. See [Integrate ServiceNow voice assistant with Amazon Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/integrate-voice-service-with-amazon-connect.md).
-   The inbound contact flow and Lambda function from that setup must already send calls to the voice assistant.
-   The voice assistant must be configured to speak each language that you plan to pass.
-   You must have Amazon Connect access to edit and publish contact flows and edit phone numbers.
-   You must have AWS console access to edit, deploy, and test the Lambda function and to read its logs.

Role required: sn\_aia.admin

## About this task

Your Amazon Connect contact flow stores the values as contact attributes before the call goes to the voice assistant. The Lambda function reads the attributes and sends them when it requests the call. For more information about the context values and limits, see [Context passing for ServiceNow voice assistants](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/voice-context-passing.md).

## Procedure

1.  Turn on context passing in the voice assistant.

    1.  Navigate to **All** &gt; **Conversational Interfaces** &gt; **Assistant Designer** &gt; **Assistants**.

    2.  Find the voice assistant that's connected to Amazon Connect and select **Edit**.

    3.  Select the **Settings** tab, then select **Communication channels**.

    4.  In the **Context passing** section, select **Manage context passing**.

    5.  Turn on **Enable context passing**, then turn on **Call reason** and **Custom variables** if you plan to send them.

        For a description of each setting, see [Create an AI voice assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/create-an-ai-voice-service.md).

    6.  Select **Apply**, then select **Save**.

    Repeat this step in each ServiceNow instance that receives calls from this provider.

2.  In Amazon Connect, store the context in the contact flow.

    1.  Navigate to **Routing** &gt; **Flows** and open the inbound flow that sends calls to the voice assistant.

    2.  Add a **Set contact attributes** block just before the **AWS Lambda function** block that calls the voice assistant, and connect its **Success** branch to that block.

    3.  Set the attributes on **Current contact**.

    4.  For each value that you need to pass, add a **User defined** attribute with a name from the following table.

        |Attribute name|Sent to the voice assistant as|Example value|
        |--------------|------------------------------|-------------|
        |`sn_language`|`user.language`|`es-MX`|
        |`sn_call_reason`|`user.call_reason`|`laptop repair`|
        |`sn_custom_`*name*, for example `sn_custom_customer_tier`|`custom.`*name*, for example `custom.customer_tier`|`gold`|

        **Important:** Enter the attribute names exactly as shown. The text after `sn_custom_` becomes the custom variable name. Attributes with an empty value aren't sent.

    5.  For each value, select **Set manually** to enter a fixed value, or **Set dynamically** to use a value that the flow already has.

    6.  Save and publish the flow.

3.  In the AWS console, update the Lambda function so that it sends the context.

    Before the transfer, the Lambda function from the ServiceNow Amazon Connect setup requests the call from the voice assistant. Update the request so that it also carries the context. The following sample comes from a test setup. Use it as a starting point and adapt it to your own function.

    The sample does the following:

    -   `buildContextPayload` reads the `sn_` contact attributes and builds the `user` and `custom` groups. It skips empty values.
    -   `getCallContext` adds those groups to the request, next to the call ID and the caller's number.
    -   The log line records which values were sent, but not what they contain, because values can describe the caller.
    The sample uses helpers and settings that are already in the function, such as `sendHttpsRequest`, `log`, and the function's environment variables. The function doesn't validate the values. It sends whatever the flow stored.

    1.  Open the Lambda function that your contact flow calls.

        Its name is in the flow's **AWS Lambda function** block.

    2.  Add code that reads the `sn_` contact attributes and adds them to the request.

        ```
        // Context passing: the contact flow sets these contact attributes before it invokes getCallContext.
        //   sn_language        -> user.language
        //   sn_call_reason     -> user.call_reason
        //   sn_custom_<name>   -> custom.<name>
        const CUSTOM_ATTRIBUTE_PREFIX = 'sn_custom_';
        function buildContextPayload(attributes) {
          const attrs = attributes ?? {};
          const asString = (value) => (value === undefined || value === null ? '' : String(value));
          const user = {};
          const language = asString(attrs.sn_language);
          const callReason = asString(attrs.sn_call_reason);
          if (language.trim() !== '') user.language = language;
          if (callReason.trim() !== '') user.call_reason = callReason;
          const custom = {};
          for (const [attributeName, attributeValue] of Object.entries(attrs)) {
            if (!attributeName.startsWith(CUSTOM_ATTRIBUTE_PREFIX)) continue;
            const name = attributeName.slice(CUSTOM_ATTRIBUTE_PREFIX.length);
            const value = asString(attributeValue);
            if (name !== '' && value.trim() !== '') custom[name] = value;
          }
          const context = {};
          if (Object.keys(user).length > 0) context.user = user;
          if (Object.keys(custom).length > 0) context.custom = custom;
          return context;
        }
        
        async function getCallContext(accessToken, contactData, voiceServiceId) {
          const context = buildContextPayload(contactData.Attributes);
          const payload = JSON.stringify({
            call_correlation_id: contactData.ContactId,
            voice_service_id: voiceServiceId,
            ani: contactData.CustomerEndpoint?.Address ?? '',
            instance_name: process.env.now_instance_name,
            ...context
          });
          const options = {
            hostname: process.env.voice_service_host_name,
            path: process.env.call_context_api_path,
            method: 'POST',
            headers: {
              'Content-Type': 'application/json',
              'Authorization': `Bearer ${accessToken}`,
              'Content-Length': Buffer.byteLength(payload)
            }
          };
        
          // Values can describe the caller, so log only which fields were sent, never their content.
          log('INFO', 'Requesting call context', {
            contactId: contactData.ContactId,
            voiceServiceId,
            languageSent: Boolean(context.user?.language),
            callReasonSent: Boolean(context.user?.call_reason),
            customVariableCount: Object.keys(context.custom ?? {}).length
          });
          // ... your existing request and retry logic follows, unchanged.
        }
        
        ```

    3.  Deploy the function.

4.  In Amazon Connect, check that your phone number uses the updated flow.

    1.  Navigate to **Phone numbers** and select the number that callers dial.

    2.  Check that **Contact flow / IVR** is set to your updated flow, then save.

5.  Verify the setup.

    1.  Place a test call to the number that your call flow sends to the voice assistant.

        The voice assistant answers in the passed language and acknowledges the reason for the call.

    2.  In the Lambda function, create a test event with sample `sn_` contact attributes and run it.

        Use the following minimum test event. Replace each placeholder with your own value.

        ```
        {
          "Details": {
            "ContactData": {
              "ContactId": "<insert a sample ID, for example test-contact>",
              "CustomerEndpoint": { "Address": "<insert a phone number in E.164 format>" },
              "Attributes": {
                "sn_language": "<insert a language code, for example en-US>",
                "sn_call_reason": "<insert a call reason, for example laptop repair>"
              }
            },
            "Parameters": {
              "operation": "getCallContext",
              "voice_service_id": "<insert the sys_id of your voice assistant>"
            }
          }
        }
        ```

        The function runs, including its request to the voice assistant, without a phone call. The test makes real calls to the voice assistant. In CloudWatch, the `Requesting call context` log line shows `languageSent`, `callReasonSent`, and `customVariableCount`.

    3.  In your ServiceNow instance, navigate to **Interactions** and open the interaction for the test call.

    4.  Check the **User language** and **Call Reason** fields on the interaction.

    5.  Select the **Interaction Context** tab and check the `custom_context_data` row.

        For more information, see Context passing for voice assistants.


## Result

Calls that reach the voice assistant through Amazon Connect start in the passed language, and the call reason and custom variables are stored with the interaction.

**Parent Topic:**[Integrate ServiceNow voice assistant with Amazon Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/integrate-voice-service-with-amazon-connect.md)

