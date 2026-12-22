---
title: Enable AI Voice Agents for Amazon Connect integration
description: Connect an AI voice assistant to your Amazon Connect instance so that inbound calls are handled by the voice assistant.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/enable-ai-voice-agents-amazonconnect.html
release: australia
topic_type: task
last_updated: "2026-11-23"
reading_time_minutes: 3
breadcrumb: [Integrate ServiceNow Voice with Amazon Connect, Integrating Voice with other applications, ServiceNow Voice, Manage people and work capabilities, Extend ServiceNow AI Platform capabilities]
---

# Enable AI Voice Agents for Amazon Connect integration

Connect an AI voice assistant to your Amazon Connect instance so that inbound calls are handled by the voice assistant.

## Before you begin

-   The setup in [Integrate ServiceNow Voice with Amazon Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/integrate-ccc-amazonconnect.md) must be complete.
-   The **AI Voice Agents** capability must be enabled for your instance by an administrator.

Role required: sn\_cti\_amzn\_cct.admin

## About this task

AI Voice Agents support inbound calls only. Outbound calls aren't supported.

\[Omitted image "enable-ai-voice-agents.png"\] Alt text: Enable AI Voice Agents section of the setup guide.

## Procedure

1.  Create a voice assistant in Assistant Designer, if you have not already done so.

    In the **Enable AI Voice Agents** section of the setup guide, select **Learn more**. This opens Assistant Designer, where you create voice assistants.

2.  Obtain the **Call Context API URL** and **Voice Service ID** values.

    Obtain these values from the voice service configured in Assistant Designer. You enter them in the **Enable AI Voice Agents** section of the setup guide.

3.  Confirm the communication channel settings for the voice assistant.

    Open the **Amazon Connect** voice assistant in Assistant Designer, select **Edit**, and then go to **Settings** &gt; **Communication channel**. Confirm that:

    -   The communication channel is **Public switch telephone network**.
    -   The provider is **Amazon Connect**.
4.  Note the client ID and client secret for the voice assistant.

    The client ID and client secret are in the **Call Context API** section of the voice assistant. You copy and paste these values in the authentication step later. Keep this page open, or save the values before you continue.

5.  Enable context data persistence for the voice service.

    The configure attribute on the voice service must be set to true.

    1.  Navigate to `sys_now_assist_deployment_config_attributes.list` and check whether a **persist\_context\_data** attribute exists for your voice service.

    2.  If the attribute exists, open it and set **Value** to `true`.

6.  Download the inbound contact flow from ServiceNow and upload it to Amazon Connect.

    The inbound contact flow includes a flow module that connects the inbound flow to the voice service.

7.  Reselect the imported flow module in the invoke module block.

    In the inbound contact flow, the invoke module block is typically the second block. The display name of the flow module appears after you download it, but you must select the imported flow module in the block after you upload the flow. Otherwise, the flow module is not applied.

8.  Enable CloudWatch logs.

    To send logs to CloudWatch, enable logging in the contact flow itself.

9.  Set up real-time transcription.

    To use real-time transcription for the live agent portion of a call, follow the steps in [Configure Real Time Transcription for ServiceNow Voice Customer Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configure-rtt-sn-voice.md). No changes apply for AI Voice Agents.

10. Set up call recording events.

    Follow the call recording event steps in [Integrate ServiceNow Voice with Amazon Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/integrate-ccc-amazonconnect.md). No changes apply for AI Voice Agents.

11. Set up authentication for the voice assistant.

    Create the two additional parameters required for AI Voice Agents. Enter the client ID and client secret that you noted earlier. For the other authentication steps, see [Integrate ServiceNow Voice with Amazon Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/integrate-ccc-amazonconnect.md).


**Parent Topic:**[Integrate ServiceNow Voice with Amazon Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/integrate-ccc-amazonconnect.md)

