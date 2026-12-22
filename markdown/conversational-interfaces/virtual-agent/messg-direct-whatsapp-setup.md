---
title: Set up Conversational Integration with WhatsApp \(WhatsApp Cloud API\)
description: Set up the Conversational Integration with WhatsApp \(WhatsApp Cloud API\) application so that you can engage requesters in bot conversations. Integrating with ServiceNow Virtual Agent enables you to interact on WhatsApp chat with a Virtual Agent or Live Agent.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/conversational-interfaces/virtual-agent/messg-direct-whatsapp-setup.html
release: australia
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 5
breadcrumb: [Configure, Conversational Integration with WhatsApp \(WhatsApp Cloud API\), Integrate VA with messaging apps, Integrate VA with other channels, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Set up Conversational Integration with WhatsApp \(WhatsApp Cloud API\)

Set up the Conversational Integration with WhatsApp \(WhatsApp Cloud API\) application so that you can engage requesters in bot conversations. Integrating with ServiceNow Virtual Agent enables you to interact on WhatsApp chat with a Virtual Agent or Live Agent.

## Before you begin

Before you begin, do the following:

-   Get ServiceNow entitlements for the following products and applications:

    -   Integration Hub
    -   Conversational Integration with WhatsApp \(WhatsApp Cloud API\)
    For more information, see [Get entitlement for a ServiceNow product or application](https://store.servicenow.com/$appstore.do#!/store/help?article=KB0030186).

-   Set up the following applications on your ServiceNow instance:
    -   Integration Hub
    -   Conversational Integration with WhatsApp \(WhatsApp Cloud API\)
    -   Conversational Custom Chat Integration \(com.glide.cs.custom.adapter\)
    -   ServiceNow IntegrationHub Runtime \(com.glide.hub.integration.runtime\)
    -   Agent-Initiated Messaging Interface \(sn\_agent\_initiated\). Optional, required only if agent-initiated messaging is used.
    -   Glide Virtual Agent \(com.glide.cs.chatbot\)
    -   Conversational Messaging \(com.glide.messaging.awa\)

Role required: admin

## Procedure

1.  Set up required on the meta developer account and Facebook business account.

    1.  Create a Meta developer app by completing steps 1 and 2 in the [WhatsApp Cloud API Get Started](https://developers.facebook.com/documentation/business-messaging/whatsapp/get-started) guide.

    2.  Copy the App Secret:

        -   On the Meta application dashboard, navigate to **App Settings** &gt; **Basic**.
        -   Note the App Secret.

            You would later use this token to authenticate the WhatsApp account on your ServiceNow instance.

    3.  Copy the Phone number ID:

        -   Navigate to **WhatsApp** &gt; **API Setup**.
        -   From the Send and receive messages section, select your WhatsApp-enabled phone number from the **From dropdown** list.

            You would need this ID to configure the provider record in your ServiceNow instance.

    4.  Create a system user access token in Meta Business Manager.

    For more information on how to create a system user access token, see [Generating System User Access Tokens](https://developers.facebook.com/documentation/business-messaging/whatsapp/access-tokens#generating-system-user-access-tokens). Grant the required permissions while creating the access token and copy the access token.

    You would need this token to configure the Token Verification record in your ServiceNow instance.

2.  To receive messages from WhatsApp in your ServiceNow instance, verify and configure the webhook URL.

    1.  Navigate to **All**, and then enter `sys_properties.list` in the navigation filter.

    2.  Locate and open the **sn\_va\_whatsapp.webhook\_verify\_token** property.

    3.  In the Value field, enter a chosen password or secret.

    4.  Select **Save**.

    5.  In the Meta developer console, navigate to **WhatsApp** &gt; **Configuration** &gt; **WhatsApp Configuration**.follow the steps in [WhatsApp use case configuration](https://developers.facebook.com/documentation/development/create-an-app/whatsapp-use-case#configuration) to open **WhatsApp Configuration**.

    6.  Under the webhook section, in the callback URL field, enter the URL in the format `https://<instance-name>.service-now.com/api/sn_va_whatsapp/va_whatsapp_adapter`.

    7.  In the Verify token field, enter the chosen password you configured in the ServiceNow instance in step \(c\).

    8.  Select **Verify and save**.

    9.  In the Webhook fields section, enable the **Subscribe** toggle switch to subscribe to messages.

3.  To authenticate incoming hash messages from the WhatsApp account, create a Hash Message Verification record that stores the authentication token.

    1.  Navigate to **All**, and then enter `hash_message_verification.list` in the navigation filter.

    2.  In the Hash Message Verifications list, select **New**.

    3.  On the form, fill in the fields.

<table id="table_rw5_syy_2mb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the record in the Hash Message Verification \[hash\_message\_verification\] table that stores the authentication token that is associated with your company's Meta app. For example, `WhatsappTestAppInboundToken`.

</td></tr><tr><td>

Description

</td><td>

Description of the record. For example, `WhatsApp Testing application Auth Token`.

</td></tr><tr><td>

Secret

</td><td>

App secret for the application that was set up in the Meta Developer Console.

</td></tr></tbody>
</table>    4.  Make a note of the name of the Hash Message Verification record.

    5.  Select **Submit**.

4.  To send messages with the required authentication headers to the WhatsApp account, create a Token Verification record that stores the system user access token.

    1.  Navigate to **All**, and then enter `token_verification.list` in the navigation filter.

    2.  In the Token Verifications list, select **New**.

    3.  On the form, fill in the fields.

        |Field|Description|
        |-----|-----------|
        |Name|Name of the record in the Token Verification \[token\_verification\] table that stores the system user access token that is associated with your company's Meta business account. For example, `WhatsappTestAppOutboundToken`.|
        |Description|Description of the record. For example, WhatsApp Business Testing Application Outbound Token.|
        |Token|System user access token created in Meta Business Manager|

    4.  Make a note of the name of the Token Verification record.

    5.  Select **Submit**.

5.  Associate outbound message records with a Message Auth record.

    1.  Navigate to **All**, and then enter `message_auth.list` in the navigation filter.

    2.  Select **New**.

    3.  On the form, fill in the fields.

        |Field|Description|
        |-----|-----------|
        |Name|Name of the record in the Message Auth \[message auth\] table. For example, `VA WhatsApp Test App Message Auth`.|
        |Provider|Provider of the auth token. Enter `WhatsApp`.|
        |Group name|Optional. Name of the group that you created.|
        |Service Portal|Optional. Customer service portal that you created.|
        |Inbound message verification|Name of the Hash Message Verification record that you created for the inbound hash messages.|
        |Outbound message verification|Name of the Token Verification record that you created for the authentication of outbound messages.|

    4.  Select **Submit**.

6.  Associate the Message Auth record with the WhatsApp-enabled phone number.

    1.  Navigate to **All**, and then enter `sys_cs_provider.list` in the navigation filter.

    2.  In the Provider Channels list, select **VA WhatsApp Adapter Provider** from the **Name** column corresponding to the WhatsApp channel.

        If the WhatsApp entry isn’t present, navigate to **All**, and then enter `sys_cs_provider_application.list` in the navigation filter to create the list.

    3.  In the Provider Channel Identity related list, select **New**.

    4.  On the form, fill in the fields.

        |Field|Description|
        |-----|-----------|
        |Name|Name of the entity that users are contacting, such as IT Service Desk.|
        |Inbound ID|Phone number ID corresponding to your WhatsApp-enabled phone number.|
        |Message auth|Message auth that you created.|

    5.  Select **Submit**.

7.  Configure the provider channel identity properties.

    1.  Select a provider channel identity that you created.

    2.  From the Provider Channel Identity Properties section, select **New**.

    3.  On the form, fill in the fields.

        |Field|Description|
        |-----|-----------|
        |Name|Name of the entity that users are contacting. Enter display\_phone\_number.|
        |Value|Enter the actual phone number corresponding to the Phone Number ID that you created.|
        |Description|Add a description for the provider channel.|

    4.  Select **Submit**.

8.  Enable the server to download media content sent by you.

    1.  Navigate to **All**, and then enter `sys_cs_provider.list` in the navigation filter.

    2.  In the Provider Channels list, select **VA WhatsApp Adapter Provider** from the Name column corresponding to the WhatsApp channel.

    3.  Enter `lookaside.fbsbx.com` in the trusted media domains field.

    4.  Select **Update**.

9.  Enable ServiceNow Otto for Virtual Agent for the WhatsApp channel.

    1.  Navigate to **All**, and then enter `sys_now_assist_deployment_channel.list` in the navigation filter.

    2.  Select **New**.

    3.  On the form, fill in the fields.

        |Field|Description|
        |-----|-----------|
        |Document Table|Select Provider Channel Identity from the dropdown.|
        |Document Id|Select the Provider Channel Identity \[sys\_cs\_provider\_application\] record corresponding to VA WhatsApp Adapter Provider.|
        |Now Assist Deployment|Select ServiceNow Otto for Virtual Agent \(default\).|
        |Active|Select the **Active** checkbox.|

    4.  Select **Submit**.


**Parent Topic:**[Configure Conversational Integration with WhatsApp \(WhatsApp Cloud API\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/messg-direct-whatsapp-configure.md)

