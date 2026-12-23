---
title: Configure Service Graph Connector for Confluent using SGC Central
description: Use the playbook in SGC Central to set up the Service Graph Connector for Confluent and pull Confluent data into your CMDB.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/servicenow-platform/service-graph-connectors/sgcc-configure-confluent.html
release: zurich
product: Service Graph Connectors
classification: service-graph-connectors
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Confluent, Service Graph Connectors, Integrating third-party data into CMDB, Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Configure Service Graph Connector for Confluent using SGC Central

Use the playbook in SGC Central to set up the Service Graph Connector for Confluent and pull Confluent data into your CMDB.

## Before you begin

Install Service Graph Connector for Confluent from the ServiceNow Store. For ServiceNow Store installation steps, see [Install a ServiceNow Store application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/platform-administration/t_InstallApplications.md).

Role required: The following table shows the roles required for each stage of the playbook.

|Stage|Role|
|-----|----|
|Prerequisites|admin|
|Setup|SGC-Admin \(sn\_cmdb\_int\_util.sgc\_admin\) or admin|

**Note:** The admin user role is required to run background scripts and to provide access to global tables to the SGC-Admin user. For information about the user roles for Service Graph Connectors, see [Service Graph Connector user roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/servicenow-platform/configuration-management-database-cmdb/cmdb-sgc-intro.md).

## About this task

The playbook experience for onboarding connectors is activated with SGC Central in the CMDB Workspace. To configure the SGC Central application, see [Configuring SGC Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/servicenow-platform/sgcc-configuring.md) and for more information on how to interact with a playbook, see [Interact with Playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/build-workflows/playbook-ui.md).

## Procedure

1.  Use one of the following methods to open SGC Central:

    -   Navigate to **Workspaces** &gt; **Service Graph Workspace**, and from the left navigation panel, select the Ingestion icon to open the SGC Central view.
    -   Navigate to **Workspaces** &gt; **CMDB Workspace** &gt; **SGC Central**.
2.  On the Overview page, select **Create connection**.

3.  On the Create connection window, select the Confluent connector type, and then select **Create connection**.

4.  Complete the initial prerequisites when setting up a connection for the first time.

    **Note:** This step is required only during the first-time setup. See [Perform initial setup tasks when creating a connection in SGC Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/servicenow-platform/sgcc-first-time-setup.md).

5.  Enter connection details and test the connection for importing Confluent data.

    1.  In the **Setup** stage, select **Create and test connection**.

    2.  On the Configure and test connection form, fill in the fields.

        |Field|Description|
        |:----|:----------|
        |Connection name|Name to identify the Confluent connection record.|
        |Connection URL|The Cloud API key required to fetch Confluent organization, Confluent environments, and Kafka clusters data.|
        |User name|User name for Confluent authentication.|
        |Password|Password for the Confluent authentication.|

    3.  Select **Create and test connection**.

    4.  After the test completes, select **Continue**.

6.  Set the configuration properties for the connection.

    1.  In the **Setup** stage, select **Set configuration properties**.

    2.  Fill in the value of the specific environments from which cluster data is to be imported in the **Data retrieval configuration** form.

        **Note:** The default behavior is to fetch all cluster data for all environments. To fetch all data, leave the **Environments to include** field empty.

    3.  Select **Continue**.

7.  Configure the import schedule.

    1.  In the **Setup** stage, select **Configure import schedule**.

    2.  Select the parent import schedule for your connection, set it to **Active**, and fill in the run schedule details.

        The Organizations scheduled import job is the default parent import schedule.

    3.  Select **Save**, then **Continue**.

        After the first run of the Organizations parent import schedule, data is fetched for the Kafka environments and clusters, but not for Kafka topics. The Kafka topics data is imported after you map the cluster credentials and enable the Topics scheduled import. For more information, see [Create and map a Kafka Cluster API key](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/servicenow-platform/service-graph-connectors/sgc-confluent-create-kafka-clus-api-key.md).

8.  Select **Confirm connection creation** to verify the connection.


## What to do next

Select **View all connections** to review the connection details.

You can manage connections from the SGC Central view of the CMDB Workspace. For more information, see [Managing connections added for Service Graph Connectors in SGC Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/servicenow-platform/sgcc-managing-connection.md).

