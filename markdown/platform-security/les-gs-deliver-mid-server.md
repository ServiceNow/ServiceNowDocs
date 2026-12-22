---
title: Deliver logs with a MID Server consumer
description: The MID Server consumer reads the logs from Hermes and pushes them to your tool over HTTPS. Each Log Export Service consumer context runs on its own MID Server.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/les-gs-deliver-mid-server.html
release: brazil
topic_type: task
last_updated: "2026-12-13"
reading_time_minutes: 7
breadcrumb: [Deliver logs to your tool, Guided setup, Configure, Log Export Service \(LES\), Platform Security]
---

# Deliver logs with a MID Server consumer

The MID Server consumer reads the logs from Hermes and pushes them to your tool over HTTPS. Each Log Export Service consumer context runs on its own MID Server.

## Before you begin

Role required: admin or sn\_logstoanalytics.admin

The MID Server consumer must be chosen. See [Deliver logs to your log analytics tool](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-deliver-logs.md).

## Procedure

1.  Set up a secure connection to the Hermes Messaging Service.

    The MID Server consumer and the Kafka consumer both connect to Hermes over mutual TLS. To generate the keystore and truststore that they use, perform the following steps:

    \[Omitted image "set-up-secure-connection-to-hermes.png"\] Alt text: Set up a secure connection to Hermes step in guided setup

    1.  Select **Open Instance PKI Certificate Generator**, or navigate to **All** &gt; **Certificate Generator** &gt; **Instance PKI Certificate Generator**.

    2.  Select **Configure ACL** to limit the namespaces or topics that the certificate can read.

    3.  In the **Certificate Password** field, enter a password of at least 8 characters, and then select **Generate**.

        The system generates an instance-signed certificate in the Certificates \[sys\_kmf\_certificate\] table, a keystore, and a truststore.

    4.  Select **Download Keystore** and **Download Truststore** to save a copy of each file.

        Keep the certificate password, because your consumers need it.

    5.  Copy both files to every host that runs your Kafka consumer or MID Server.

        For more information, including how to control access to topics with ACLs, see [Set up a secure connection to the Hermes Messaging Service for LES](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-hermes-cert.md).

        **Note:**

        Keystores that you create any other way aren't supported. Keep the certificate password. On a MID Server it goes in three separate properties: the keystore password, the key password, and the truststore password.

        To generate the files, you need the hermes\_admin, sn\_kmf.cryptographic\_manager, or admin role, the Key Management Framework plugin \(com.glide.kmf.global\), and an instance that doesn't use a custom URL.

    6.  Select **I generated the keystore and truststore and copied them to my consumer hosts**, and then select **Continue**.

2.  Install and validate a MID Server.

    Install a dedicated MID Server for each Log Export Service consumer. A consumer reads from Hermes and posts to your tool continuously, so a dedicated MID Server keeps that work from competing with other MID Server jobs.

    \[Omitted image "validate-mid-server.png"\] Alt text: Install and validate a MID Server step with the MID Server list

    1.  Install a MID Server on Vancouver or later, so that it can run the Log Export Service consumer extension.

        Before you install, review [Install a MID Server on Windows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/mid-server-install-prereqs.md).

        For installation steps, see [Install a MID Server on Linux](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/t_InstallAMIDServerOnLinux.md) or [Install a MID Server on Windows with guided installation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/mid-server-install-prereqs.md).

    2.  Review the MID Server list, which shows each MID Server's status, whether it is validated, and the consumer context that uses it.

    3.  Bring up any MID Server with the status **Down**.

        To open the MID Server records, select **Open MID Servers**.

    4.  Validate any MID Server that shows **No** in the **Validated** column.

        For more information, see [Validate the MID Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/t_ValidateAMIDServer.md).

    5.  Select the refresh icon until every MID Server that a consumer context uses is up and validated.

    **Note:** Validating a MID Server confirms that you trust it. Until it is validated, a MID Server doesn't run jobs or extensions such as the Log Export Service consumer.

3.  Assign a LES consumer context.

    Assign a validated MID Server to each LES consumer context. This selects which MID Server the properties and delivery checks apply to. Every MID Server in the cluster must be up and validated. Create **New context** or choose an existing LES consumer context. To create a new LES consumer context, perform the following steps:

    1.  Select **New context**.

        \[Omitted image "new-context.png"\] Alt text: New LES consumer context form

    2.  In the **Name** field, enter a name for the context.

    3.  In the **Execute on** field, select **Specific MID Server**.

    4.  In the **MID Server** field, select a validated MID Server.

    5.  Select **Save**.

        **Note:** To use an existing context, open it and select a validated MID Server in the **MID Server** field.

    6.  Select **Continue** to proceed to the next step.

    **Note:** Log Export Service supports one consumer for each context and one context for each MID Server. For another consumer, add a context with its own MID Server. The LES extension comes with every MID Server, so you don't need to install it.

    **Note:** Start the extension after the properties and destination are configured. The **Start**, **Stop**, and **Restart** actions on the context control it.

4.  Configure MID Server properties.

    Select a MID Server to edit its properties. Valid changes save automatically. All properties are required, and the page lists the required properties that aren't set on each MID Server.

    1.  In the **MID Servers** list, select the MID Server that you want to configure.

        Your changes apply only to the selected MID Server and don't assign it to a consumer.

    2.  Select **Fill default values**.

        This fills in the bootstrap servers, client ID, and group ID for the selected MID Server from this instance. The bootstrap server values come from Hermes Diagnostics. To view them, select **Open Hermes Diagnostics**.

        **Note:** The `mid.les.kafka.security.protocol`, `mid.les.consumer.threads.count`, `mid.les.kafka.ssl.keystore.type`, and `mid.les.kafka.ssl.truststore.type` properties have default values that are specific to Log Export Service: SSL, 4, PKCS12, and PKCS12. These values don't come from Hermes Diagnostics, so they don't appear on that page.

    3.  Enter the keystore and truststore locations and passwords.

        Use the path where you copied each file in the secure connection step. For all three password properties, use the certificate password that you entered in the Instance PKI Certificate Generator.

        -   `mid.les.kafka.ssl.keystore.location` and `mid.les.kafka.ssl.truststore.location`: the path to each file.
        -   `mid.les.kafka.ssl.key.password`, `mid.les.kafka.ssl.keystore.password`, and `mid.les.kafka.ssl.truststore.password`: the certificate password.
        A stored password shows as dots, not as its value. To replace it, enter a new one.

        The page lists the properties in the following order. All properties are required.

        |Property|Required|Value|
        |--------|--------|-----|
        |`mid.les.consumer.threads.count`|Yes|Default value: 4.|
        |`mid.les.kafka.bootstrap.servers`|Yes|The bootstrap servers for the first Hermes cluster. Set by **Fill default values**.|
        |`mid.les.kafka.client.id`|Yes|The instance name. Set by **Fill default values**.|
        |`mid.les.kafka.group.id`|Yes|`snc.<client ID>.group1`. Set by **Fill default values**.|
        |`mid.les.kafka.security.protocol`|Yes|Default value: SSL.|
        |`mid.les.kafka.set2.bootstrap.servers`|Yes|The bootstrap servers for the second Hermes cluster. Set by **Fill default values**.|
        |`mid.les.kafka.ssl.key.password`|Yes|The certificate password.|
        |`mid.les.kafka.ssl.keystore.location`|Yes|The path where you copied the keystore file.|
        |`mid.les.kafka.ssl.keystore.password`|Yes|The certificate password.|
        |`mid.les.kafka.ssl.keystore.type`|Yes|Default value: PKCS12.|
        |`mid.les.kafka.ssl.truststore.location`|Yes|The path where you copied the truststore file.|
        |`mid.les.kafka.ssl.truststore.password`|Yes|The certificate password.|
        |`mid.les.kafka.ssl.truststore.type`|Yes|Default value: PKCS12.|

    4.  Repeat these steps for each MID Server that the page lists under **Required properties are not set on**.

    5.  When all properties are set on every MID Server, select **Continue**.

5.  Configure the destination.

    Tell the MID Server where to push the logs and how to log in.

    \[Omitted image "configure-new-destination.png"\] Alt text: Configure the destination step in guided setup

    1.  Select **New destination**.

    2.  Enter the name in the **Name** field and the destination URL of the HTTPS endpoint in the **Destination URL** field.

    3.  Select the **Destination Credentials** that log in to the endpoint.

    4.  Select the **Transform Script**, and then select **Save**.

        The predefined **SplunkTransform** is provided for Splunk endpoints.

    5.  Confirm that the destination status shows **Complete**, and then select **Continue**.

    **Note:** Log Export Service counts HTTP 200, 201, and 204 as delivered. If your endpoint answers with another code, such as 202, add it to the `mid.les.success.http.status.codes` property. Otherwise, every batch counts as failed.

6.  Configure and start consumers.

    Add, test, and activate one consumer for each Hermes topic. Each row shows the topic's path: the log sources that publish to it, the Hermes topic, the MID Server that runs its consumer, and the destination. Each row also shows the latest delivery status and any blocker.

    1.  Select **New consumer**, or select **Add a consumer** on a topic that has none.

    2.  Select **Test connection**.

        The check confirms that the MID Server can connect to Hermes with its properties and certificates. It doesn't contact your destination. The result appears in the consumer's status.

    3.  Select **Finish**.

    **Note:** A consumer reads one topic, and a topic can have only one consumer. To deliver another topic, add a consumer for it, with its own context on its own MID Server.

    If the consumer runs but no logs arrive, check the topic in Topic Inspector to confirm that it receives messages. Then confirm that your endpoint answers with a code that counts as delivered. The **Details** column and the MID Server log show errors.


## Result

Your consumer reads the Hermes topic, and your log analytics tool receives the logs.

After you select **Finish**, guided setup shows **Setup complete** and **2 of 2 parts done**.

\[Omitted image "set-up-completed.png"\] Alt text: Setup complete page in guided setup

To confirm that the logs arrive, inspect your endpoint or your Kafka consumer. To close guided setup, select **Exit**.

## What to do next

[Review log report](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-use.md).

**Parent Topic:**[Deliver logs to your log analytics tool](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-deliver-logs.md)

