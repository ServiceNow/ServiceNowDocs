---
title: Create and map a Kafka Cluster API key
description: After the Service Graph Connector for Confluent imports the Kafka environments and clusters data in the first run, create a Kafka Cluster API key for each cluster. Then, map the keys to each cluster and enable the Topics scheduled import to import the Kafka topics data.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/service-graph-connectors/sgc-confluent-create-kafka-clus-api-key.html
release: australia
product: Service Graph Connectors
classification: service-graph-connectors
topic_type: task
last_updated: "2026-11-23"
reading_time_minutes: 2
breadcrumb: [Confluent, Service Graph Connectors, Integrating third-party data into CMDB, Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Create and map a Kafka Cluster API key

After the Service Graph Connector for Confluent imports the Kafka environments and clusters data in the first run, create a Kafka Cluster API key for each cluster. Then, map the keys to each cluster and enable the Topics scheduled import to import the Kafka topics data.

## Before you begin

Verify that the first run of the Organizations parent import schedule is complete and that the Environments and Clusters import schedules are set to **Active** \(navigate to the Import schedules tab of the connection\).

Role required: admin

## About this task

After the first run of the Organizations parent import schedule, data is fetched for the Kafka environments and clusters, but not for Kafka topics. The Kafka topics data is imported after you map the cluster credentials and enable the Topics scheduled import.

The Service Graph Connector for Confluent uses the cluster mappings to connect to the correct Kafka endpoint for retrieving Topics data for each cluster using the appropriate credentials.

## Procedure

1.  Create a Kafka Cluster API key for a cluster.

    1.  Navigate to **All** &gt; **Flow Designer** &gt; **Integrations** &gt; **Connections** &gt; **Confluent Kafka Cluster API Key** &gt; **Add Connection**.

    2.  On the Create Connection form, fill in the fields.

        |Field|Description|
        |:----|:----------|
        |Connection information|
        |Connection name|Name of the Confluent connection.|
        |Connection URL|The URL for the Kafka cluster.|
        |Credential information|
        |User name|User name for Confluent authentication.|
        |Password|Password for the Confluent authentication.|

    3.  Select **Save**, and close the Workflow Studio page.

        If your environment has multiple clusters, repeat step [1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-confluent-create-kafka-clus-api-key.md) to create a Kafka Cluster API key for each cluster.

2.  Navigate to **All** &gt; **Service Graph Connectors** &gt; **Confluent** &gt; **Setup**.

3.  From the **Connection** column of the Installed connections list, select a connection.

4.  Map a Kafka cluster to its corresponding connection and credential record.

    1.  Select the Cluster Credential Mapping table and then select **New**.

    2.  Select a **Kafka Cluster** from the list of available clusters.

    3.  Select the **Connection And Credential Alias** for the cluster.

        Ensure that the Kafka cluster is mapped to its corresponding Kafka Cluster API key. If a cluster is mapped to the wrong credential or has no mapping, topics data isn't fetched for that cluster.

    4.  Select **Save**.

        If your environment has multiple clusters, repeat step [4](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-confluent-create-kafka-clus-api-key.md) to map each Kafka cluster to its corresponding connection and credential record.

5.  Enable the Topics scheduled import.

    1.  Select the **Import schedules** table.

    2.  Select the Topics scheduled import, set it to **Active**, and fill in the run schedule details.

    3.  Select **Save**.

        Alternatively, select **Execute Now** to execute the import schedule immediately.

    4.  Verify that the topics data is imported after the job is complete.


