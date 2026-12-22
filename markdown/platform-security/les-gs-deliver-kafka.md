---
title: Deliver logs with a Kafka consumer
description: Set up the Kafka consumer so that your tool reads logs from Hermes, either natively or through a Kafka connector.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/les-gs-deliver-kafka.html
release: brazil
topic_type: task
last_updated: "2026-12-13"
reading_time_minutes: 3
breadcrumb: [Deliver logs to your tool, Guided setup, Configure, Log Export Service \(LES\), Platform Security]
---

# Deliver logs with a Kafka consumer

Set up the Kafka consumer so that your tool reads logs from Hermes, either natively or through a Kafka connector.

## Before you begin

Role required: admin or sn\_logstoanalytics.admin

The Kafka consumer must be chosen. See [Deliver logs to your log analytics tool](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-deliver-logs.md).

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

2.  Connect your Kafka consumer.

    Create two consumer processes, one for each Hermes cluster, that read the same topics with the same consumer group ID. Hermes runs as a pair of Kafka clusters for failover, each with its own bootstrap servers.

    \[Omitted image "connect-your-kafka-consumer.png"\] Alt text: Connect your Kafka consumer step with the connection values

    The page shows the values that your consumer processes need:

    |Value|Description|
    |-----|-----------|
    |Bootstrap servers - cluster 1|The bootstrap servers for the first Hermes cluster, on ports 4100–4103: `<instance_name>.service-now.com:4100,<instance_name>.service-now.com:4101,<instance_name>.service-now.com:4102,<instance_name>.service-now.com:4103`|
    |Bootstrap servers - cluster 2|The bootstrap servers for the second Hermes cluster, on ports 4200–4203: `<instance_name>.service-now.com:4200,<instance_name>.service-now.com:4201,<instance_name>.service-now.com:4202,<instance_name>.service-now.com:4203`|
    |Suggested consumer group ID|The consumer group ID for both processes. The suggested ID follows the Log Export Service convention, `snc.<instance_name>.group1`.|
    |Topics|The full names of the Hermes topics that your log sources publish to. A full name is the topic name with `snc.<instance_name>.` prepended.|

    1.  Import the Hermes keystore and truststore on the consumer host, following the documentation for your Kafka connector or Kafka server.

    2.  Create two consumer processes, one for each Hermes cluster, and give each process the bootstrap servers for its cluster.

    3.  Give both processes the same consumer group ID.

        Use the suggested consumer group ID from the page.

    4.  Subscribe both processes to the topics that the page lists.

        Use the full topic names when you subscribe from outside the instance.

    5.  For Kafka Connect, set `key.converter.schemas.enable=false` and `value.converter.schemas.enable=false`.

    6.  Verify that your Kafka consumer processes pull logs from Hermes, and then select **My Kafka consumer processes are pulling logs from Hermes**.

    7.  Select **Finish**.

    **Note:**

    Install the keystore and truststore files in a location that your consumer processes can read.

    Open ports 4100–4103 for cluster 1 and ports 4200–4203 for cluster 2 from your consumer hosts to this instance.


## Result

Your consumer reads the Hermes topic, and your log analytics tool receives the logs.

After you select **Finish**, guided setup shows **Setup complete** and **2 of 2 parts done**.

To confirm that the logs arrive, inspect your endpoint or your Kafka consumer. To close guided setup, select **Exit**.

## What to do next

[Review log report](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-use.md).

**Parent Topic:**[Deliver logs to your log analytics tool](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-deliver-logs.md)

