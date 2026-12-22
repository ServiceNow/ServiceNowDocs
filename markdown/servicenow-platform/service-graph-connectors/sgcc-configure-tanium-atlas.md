---
title: Configure Service Graph Connector for Tanium Atlas using SGC Central
description: Use the playbook in SGC Central to set up the Service Graph Connector for Tanium Atlas and pull Tanium Atlas data into your CMDB.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/service-graph-connectors/sgcc-configure-tanium-atlas.html
release: australia
product: Service Graph Connectors
classification: service-graph-connectors
topic_type: task
last_updated: "2026-10-06"
reading_time_minutes: 7
breadcrumb: [Tanium Atlas, Service Graph Connectors, Integrating third-party data into CMDB, Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Configure Service Graph Connector for Tanium Atlas using SGC Central

Use the playbook in SGC Central to set up the Service Graph Connector for Tanium Atlas and pull Tanium Atlas data into your CMDB.

## Before you begin

Install Service Graph Connector for Tanium Atlas from the ServiceNow Store. For ServiceNow Store installation steps, see [Install a ServiceNow Store application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/installing-applications-in-application-manager.md).

Obtain the following information from your Tanium administrator:

-   Tanium host name
-   Tanium API token
-   List of sensors marked as harvested by Tanium \(see [Set up sensor harvesting](https://help.tanium.com/bundle/configuration-compliance-integration/page/ServiceNow_Integrations/Setup_harvesting.htm)\)

To use this Service Graph Connector, you need a subscription to a Subscription Unit that is based in the IT Operations Management \(ITOM\) Visibility application or in the ITOM Discovery application. As defined in the section titled "Managed IT Resource Types" in [ServiceNow Subscription Unit Overview](https://www.servicenow.com/products/entitlements-packages.html) for your subscription, for managed IT resources that are created or modified in the CMDB by this Service Graph Connector, but that aren’t yet managed by [ITOM Visibility or ITOM Discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-operations-management/itom-license-module.md), these resources will increase Subscription Unit consumption from that application. Review your current Subscription Unit consumption within ITOM Visibility or ITOM Discovery to ensure available capacity.

Dependencies and requirements:

-   The [Integration Commons for CMDB](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/cmdb-integration-commons/integration-commons-for-cmdb.md) store app, which is automatically installed.
-   The CMDB CI class models store app, which is automatically installed. See [CMDB CI Class Models app](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/cmdb-ci-class-models/cmdb-ci-class-models.md).
-   ITOM Licensing plugin \(com.snc.itom.license\). For more information, see [Request Discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-operations-management/t_ActivateTheDiscoveryPlugin.md).
-   The SGC Central application \(sn\_sgc\_central\), which is automatically installed.
-   The Software Asset Management \(SAM\) Professional plugin \(com.snc.samp\). See [Request Software Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-asset-management/t_RequSoftwareAssetMgmt.md).

Role required: The following table shows the roles required for each stage of the playbook.

|Stage|Role|
|-----|----|
|Prerequisites|admin|
|Setup|SGC-Admin \(sn\_cmdb\_int\_util.sgc\_admin\) or admin|

**Note:** The admin user role is required to run background scripts, to provide access to global tables to the SGC-Admin user, and to configure advanced data sources. For information about the user roles for Service Graph Connectors, see [Service Graph Connector user roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/cmdb-sgc-intro.md).

## About this task

The playbook experience for onboarding connectors is activated with SGC Central in the CMDB Workspace. To configure the SGC Central application, see [Configuring SGC Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/sgcc-configuring.md) and for more information on how to interact with a playbook, see Interact with Playbook.

## Procedure

1.  Use one of the following methods to open SGC Central:

    -   Navigate to **Workspaces** &gt; **Service Graph Workspace**, and from the left navigation panel, select the Ingestion icon \[Omitted image "icon-sgc-central.png"\] to open the SGC Central view.
    -   Navigate to **Workspaces** &gt; **CMDB Workspace** &gt; **SGC Central**.
2.  On the Overview page, select **Create connection**.

3.  On the Create connection window, select the Tanium Atlas connector type, and then select **Create connection**.

4.  Complete the initial prerequisites when setting up a connection for the first time.

    **Note:** This step is required only during the first-time setup. See [Perform initial setup tasks when creating a connection in SGC Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/sgcc-first-time-setup.md).

5.  Enter connection details and test the connection for importing Tanium Atlas data.

    1.  In the **Setup** stage, select **Create and test connection**.

    2.  On the form, fill in the fields.

<table id="table_br3_4cc_mjc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Connection name

</td><td>

Name to identify the Service Graph connection record for Tanium Atlas.

</td></tr><tr><td>

Host name

</td><td>

Base URL or IP address of the Tanium server.

</td></tr><tr><td>

Token

</td><td>

Authentication token for the Tanium API that grants access to the Tanium data \(see[Create an API token](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-create-api-token.md) \).

</td></tr><tr><td>

Use MID Server

</td><td>

Option to use a MID Server.**Note:** Use of a MID Server is optional.

</td></tr><tr><td>

MID selection

</td><td>

Name of the MID Server used by the connector.This field appears only when the **Use MID Server** check box is selected.

</td></tr></tbody>
</table>    3.  Select **Create and test connection**.

    4.  After the test completes, select **Continue**.

6.  Configure additional sensors.

    You can configure additional sensors later from the list of available sensors in the SG-Tanium-Atlas Sensors table \(see [Configure additional sensors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-configure-addtnl-sensors.md)\). To skip this step, select **Skip**.

    1.  In the **Setup** stage, select **Configure additional sensors**.

    2.  Select **Fetch sensors** to populate the SG-Tanium-Atlas Sensors table with the list of available additional sensors.

    3.  Set the **Ingest** field to `true` for the sensors from which data is to be imported.

    4.  Specify the data format in the **Type** field.

        -   **Single line**: For sensors that return one record per device—a simple set of attribute-value pairs, with no nested objects or lists.

            Example:

            ```
            JSON
            {"ip_address": "192.168.1.100"}
            ```

        -   **Multiline**: For sensors that return multiple records per device—each record contains attribute-value pairs, which are returned as an array of objects.

            Example:

            ```
            JSON
            {
              "AssetNetworkAdaptor":[
                  {"name": "eth0", "IPv4Address": "192.168.1.100"},
                  {"name": "eth1", "IPv4Address": "10.0.0.50"}
                ]
             }
            ```

        The Parameters column in the SG-Tanium-Atlas Sensors table displays the name and value pair of parameterized sensors. This field is empty for sensors without parameters.

        The `Enhanced Tags` sensor is a parameterized sensor. This sensor returns a `Tag Name` and a `Tag Value`. The `Enhanced Tags` sensor isn't activated by default. You can activate this sensor in the SG-Tanium-Atlas Sensors table \(set the **Ingest** field to `true`\).

        For information about Tanium sensors, see [What is a sensor?](https://help.tanium.com/bundle/ug_console_cloud/page/platform_user/interact_questions.html#What_is_a_Sensor), [Managing sensors for collecting endpoint data](https://help.tanium.com/bundle/ug_console_cloud/page/platform_user/authoring_sensors.html), and [Example: Multi-column sensors](https://help.tanium.com/bundle/ug_console_cloud/page/platform_user/authoring_example_multicolumn_sensor.html).

    5.  Note down the **Normalized Sensor Name** to use when you're configuring Robust Transform Engine \(RTE\) mappings for the sensors.

        The **Normalized Sensor Name** is used to look up the sensor's data in the endpoint JSON payload. This name is derived from the sensor name by removing whitespaces and replacing special characters with underscores. For example, the sensor name `Enhanced Tags` is converted to the normalized sensor name `EnhancedTags`.

    6.  Select **Mark as complete**.

7.  Configure the import schedule.

    For information about the parent and delta import schedules, see [Import schedules for Service Graph Connector for Tanium Atlas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-import-schedules-tanium-atlas.md).

    1.  In the **Setup** stage, select **Configure import schedule**.

    2.  Select the SG-Tanium-Atlas Hardware-Software import schedule for your connection, set it to **Active**, and fill in the run schedule details.

    3.  Select the SG-Tanium-Atlas Hardware Delta import schedule for your connection, set it to **Active**, and fill in the run schedule details.

        **Note:** The SG-Tanium-Atlas Hardware Delta import schedule runs only after you activate the SG-Tanium-Atlas Hardware-Software parent import schedule, and the initial run of the parent import schedule is complete.

    4.  Select **Save**, then **Continue**.

8.  Select **Confirm connection creation** to verify the connection.


## What to do next

Select **View all connections** to review the connection details.

You can manage connections from the SGC Central view of the CMDB Workspace. For more information, see [Managing connections added for Service Graph Connectors in SGC Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/sgcc-managing-connection.md).

**Related topics**  


[Import schedules for Service Graph Connector for Tanium Atlas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-import-schedules-tanium-atlas.md)

[Supported Tanium Atlas sensors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/cmdb-sgc-tanium-atlas-resource-types.md)

[Configure additional sensors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-configure-addtnl-sensors.md)

