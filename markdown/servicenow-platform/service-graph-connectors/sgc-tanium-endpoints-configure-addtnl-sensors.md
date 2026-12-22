---
title: Configure additional sensors
description: Configure additional Tanium Atlas Endpoints sensors from which data is to be imported and map the sensors to the corresponding CMDB CI attributes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/service-graph-connectors/sgc-tanium-endpoints-configure-addtnl-sensors.html
release: australia
product: Service Graph Connectors
classification: service-graph-connectors
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 2
breadcrumb: [Tanium Atlas Endpoints, Service Graph Connectors, Integrating third-party data into CMDB, Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Configure additional sensors

Configure additional Tanium Atlas Endpoints sensors from which data is to be imported and map the sensors to the corresponding CMDB CI attributes.

## Before you begin

-   Verify that the connection configuration is complete.

    If the status of the Tanium Atlas Endpoints connection isn't `Success`, address connection problems before proceeding with this task.

-   Validate credentials, API endpoint configuration, and network accessibility.

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **Service Graph Connectors** &gt; **Tanium Atlas Endpoints** &gt; **Configure Additional Sensors**.

    For first-time users, the SG-Tanium-Atlas-Endpoints Sensors table is empty.

2.  Select **Fetch sensors** to populate the SG-Tanium-Atlas-Endpoints Sensors table with the list of available additional sensors.

3.  Set the **Ingest** field to `true` for the sensors from which data is to be imported.

4.  Specify the data format in the **Type** field.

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

5.  Note down the **Normalized Sensor Name** to use when you're configuring Robust Transform Engine \(RTE\) mappings in step .[7](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-endpoints-configure-addtnl-sensors.md)

    The **Normalized Sensor Name** is used to look up the sensor's data in the endpoint JSON payload. This name is derived from the sensor name by removing whitespaces and replacing special characters with underscores. For example, the sensor name `Enhanced Tags` is converted to the normalized sensor name `EnhancedTags`.

6.  Select **Save**.

7.  Navigate to **All** &gt; **Configuration** &gt; **IntegrationHub ETL** to map the sensors to the corresponding CMDB CI attributes.

8.  Select **Service Graph Connector for Tanium Atlas Endpoints** and then select the **SG Tanium Atlas Endpoints Hardware and Software** connection.

9.  Select the **Data Source** for the connection that you created.

    The Sample Import Set field is populated with the ID of the latest import set for your connection.

10. Enter a value in the **Preview Size Override** field.

11. Select **Save** and then select **Mark as Complete**.

12. On the ETL Transform Map Assistant page, select **Prepare Source Data for Mapping** and verify the data.

13. On the ETL Transform Map Assistant page, select **Map Data to CMDB and Add Relationships** &gt; **Select CMDB Classes to Map Source Data**.

14. Select **Edit Mapping** for the CI class for which you want to map the data.

15. Select **Add Attribute** and then select an attribute from the **Attribute** drop-down list.

16. Select **Save**.

17. Select the attribute that you added and map the required nodes.

18. Repeat any steps for more sensors?


