---
title: Configure additional sensors
description: Configure additional Tanium Atlas sensors from which data is to be imported and map the sensors to the corresponding CMDB CI attributes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-configure-addtnl-sensors.html
release: australia
product: Service Graph Connectors
classification: service-graph-connectors
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 2
breadcrumb: [Tanium Atlas, Service Graph Connectors, Integrating third-party data into CMDB, Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Configure additional sensors

Configure additional Tanium Atlas sensors from which data is to be imported and map the sensors to the corresponding CMDB CI attributes.

## Before you begin

-   Verify that the connection configuration is complete.

    If the status of the Tanium Atlas connection isn't `Success`, address connection problems before proceeding with this task.

-   Validate credentials, API endpoint configuration, and network accessibility.

Role required: admin

## Procedure

1.  Use one of the following methods to open SGC Central:

    -   Navigate to **Workspaces** &gt; **Service Graph Workspace**, and from the left navigation panel, select the Ingestion icon \[Omitted image "icon-sgc-central.png"\] to open the SGC Central view.
    -   Navigate to **Workspaces** &gt; **CMDB Workspace** &gt; **SGC Central**.
2.  Navigate to **All connections** &gt; **Installed connections** &gt; **Tanium Atlas** &gt; **Configure Additional Sensors**.

    For first-time users, the SG-Tanium-Atlas Sensors table is empty.

3.  Select **Fetch sensors** to populate the SG-Tanium-Atlas Sensors table with the list of available additional sensors.

4.  Set the **Ingest** field to `true` for the sensors from which data is to be imported.

5.  Specify the data format in the **Type** field.

    -   **Single line**: For sensors that return one record per device \(for example, serial number and UUID\). The record is a simple set of attribute-value pairs, with no nested objects or lists.

        Example:

        ```
        JSON
        {"ip_address": "192.168.1.100"}
        ```

    -   **Multiline**: For sensors that return multiple records per device \(such as physical disk and logical disk\). Each record contains attribute-value pairs, which are returned as an array of objects.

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

6.  Note down the **Normalized Sensor Name** to use when you're configuring Robust Transform Engine \(RTE\) mappings.

    The **Normalized Sensor Name** is used to look up the sensor's data in the endpoint JSON payload. This name is derived from the sensor name by removing whitespaces and replacing special characters with underscores. For example, the sensor name `Enhanced Tags` is converted to the normalized sensor name `EnhancedTags`.

7.  Select **Save**.

8.  Navigate to **All** &gt; **Configuration** &gt; **IntegrationHub ETL** to map the sensors to the corresponding CMDB CI attributes.

9.  Select **Service Graph Connector for Tanium Atlas** and then select the **SG Tanium Atlas Hardware and Software** connection.

10. Select the **Data Source** for the connection that you created.

    The Sample Import Set field is populated with the ID of the latest import set for your connection.

11. Enter a value in the **Preview Size Override** field.

    Specify the size of the preview and import set scan. If a value isn't specified, the system property value is used by default.

12. Select **Save** and then select **Mark as Complete**.

13. On the ETL Transform Map Assistant page, select **Prepare Source Data for Mapping** and verify the data for the node that you activated.

14. On the ETL Transform Map Assistant page, select **Map Data to CMDB and Add Relationships** &gt; **Select CMDB Classes to Map Source Data**.

15. Select **Edit Mapping** for the CI class for which you want to map the data.

16. Select **Add Attribute** and then select an attribute from the **Attribute** drop-down list.

17. Select **Save**.

18. Select the attribute that you added and map the node that you activated.

19. Repeat step [8](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-configure-addtnl-sensors.md) to step [18](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-configure-addtnl-sensors.md) for each additional sensor.


