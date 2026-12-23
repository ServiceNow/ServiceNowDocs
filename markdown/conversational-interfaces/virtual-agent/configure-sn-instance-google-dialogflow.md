---
title: Configure connections to Google Dialogflow in your Virtual Agent Bot Interconnect instance
description: To use Google Dialogflow with Virtual Agent Bot Interconnect, the fourth step is to configure the connection in your ServiceNow instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/yokohama/conversational-interfaces/virtual-agent/configure-sn-instance-google-dialogflow.html
release: yokohama
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2025-01-30"
reading_time_minutes: 2
breadcrumb: [Using Google Dialogflow as a secondary bot with Virtual Agent Bot Interconnect, Using Virtual Agent Bot Interconnect in your configuration, Building and deploying Virtual Agent, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Configure connections to Google Dialogflow in your Virtual Agent Bot Interconnect instance

To use Google Dialogflow with Virtual Agent Bot Interconnect, the fourth step is to configure the connection in your ServiceNow® instance.

## Before you begin

[Generate a Java Keystore file from the JSON private key file](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/generate-jks-from-json-dialogflow.md).

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **Connections &amp; Credentials** &gt; **Connection &amp; Credential Aliases**.

2.  On the Connection &amp; Credential Aliases page, click the **Bot Interconnect Dialogflow Integration** record.

3.  Under Related Links, click **Create New Connection &amp; Credential**.

4.  Use the JSON file you downloaded in a [previous step](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/create-srvc-acct-key-dialogflow.md) to fill in the form.

    |Field|Description|
    |-----|-----------|
    |Connection Name|A name for your credential. For example, `Dialogflow Connection`.|
    |Project ID \(project\_id\)|The value that corresponds with the **project\_id** parameter in the JSON file. For example, **my-agent-ukpy**.|
    |Service Account Email \(client\_email\)|The value that corresponds with the **client\_email** parameter in the JSON file. For example, **my-srvc-account@my-agent-ukpy.iam.gserviceaccount.com**.|
    |Private Key ID \(private\_key\_id\)|The value that corresponds with the **private\_key\_id** parameter in the JSON file. For example, **8347eb542980d21e0c22a3bd6cc577ce0ac3a1a1**.|
    |Keystore Password|The password that you used when you created the Java Keystore \(JKS\) file in a [previous step](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/generate-jks-from-json-dialogflow.md).|
    |Keystore|Select the JKS file you created in a previous step.|

5.  Click **Create and Get OAuth Token**.


**Parent Topic:**[Using Google Dialogflow as a secondary bot with Virtual Agent Bot Interconnect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/using-va-api-ggl-dialogflow.md)

**Previous topic:**[Generate a Java Keystore file from the JSON private key file](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/generate-jks-from-json-dialogflow.md)

**Next topic:**[Create a Virtual Agent Bot Interconnect shell topic to call Google Dialogflow topics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/link-ggl-dialogflow-intents-va.md)

