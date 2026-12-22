---
title: Configure event collection from Zabbix server
description: Configure the Zabbix server connector instance to receiving alerts from the Zabbix server.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/event-management/t\_EMConfigureZabbixConnector.html
release: australia
product: Event Management
classification: event-management
topic_type: task
last_updated: "2026-11-30"
reading_time_minutes: 3
breadcrumb: [Configure a pull connector, Configure Event Management connectors, Event Management Integrations, Configure, Event Management, ITOM AIOps, IT Operations Management]
---

# Configure event collection from Zabbix server

Configure the Zabbix server connector instance to receiving alerts from the Zabbix server.

## Before you begin

Supported versions: from 3.0.0 up to 7.0.32

The Zabbix server connector instance requires a credential that lets the instance access Zabbix server accounts. You can use an existing credential or [create a new one](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/create-credentials-zabbix.md).

Role required: evt\_mgmt\_admin

## About this task

This connector has the **logPayloadForDebug** log parameter enabled, which logs event and metric payloads from the source system. Once debugging is complete, set this parameter to **false** to prevent overloading the system.

## Procedure

1.  Navigate to **All** &gt; **Event Management** &gt; **Integrations** &gt; **Connector Instances**.

2.  Click **New**.

3.  On the form, fill in the fields.

<table id="table_b4z_kr2_sbb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Descriptive name for the connector.

</td></tr><tr><td>

Host IP

</td><td>

IP address for the Zabbix server.

 If it's Zabbix cloud environment and the URL is `https://<node-name>.zabbix.cloud`, then set **HOST IP** as `<node-name>.zabbix.cloud`.

</td></tr><tr><td>

Credential

</td><td>

Select the credential with basic authentication that you created for this connector. For more information, see [Create Zabbix server credentials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/create-credentials-zabbix.md).

</td></tr><tr><td>

Schedule \(seconds\)

</td><td>

Frequency, in seconds, that the system checks for new events from the Zabbix server.

</td></tr><tr><td>

Description

</td><td>

Description for the use of the Zabbix server event collection instance.

</td></tr><tr><td>

Connector Definition

</td><td>

Name of the connector definition. Select **Zabbix**.

</td></tr><tr><td>

Last error message

</td><td>

Last error message. Automatically updated.

</td></tr><tr><td>

Last run time

</td><td>

Last run time value. Automatically updated.

</td></tr><tr><td>

Last run status

</td><td>

Last run time status. Automatically updated.

</td></tr><tr><td>

MID Servers \(MID Server for Connectors section\)

</td><td>

Optional. Name of a MID Server. If no MID Server is specified, an available MID Server that has a matching IP range is used. In the MID Servers for Connectors section, specify a MID Server that is up and valid. You can configure several MID Servers. If the first is down, the next MID Server is used. If that MID Server is not available, the next is selected, and so on. MID Servers are sorted according to the order that their details were entered into the MID Server for Connectors section.

</td></tr></tbody>
</table>4.  Right-click the form header and select **Save**.

    The connector instance values are added to the form and the parameters that are relevant to the connector appear.\[Omitted image "zabbix-connector-values.png"\] Alt text: Zabbix connector values

5.  Verify and modify the values, as needed.

    In the Connector Instance Values section, the default connector instance values appear.

<table id="table_fnm_wbr_k2b"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

days\_from

</td><td>

Number of days for which events must be collected at the first collection cycle.

 Default value: `2`

 **Note:** The maximum number of past events that can be collected is 3,000. The first time that this connector runs, the number of past events is counted in the past from the current date.

</td></tr><tr><td>

port

</td><td>

Port number.

 Default value: `80`

</td></tr><tr><td>

protocol

</td><td>

Protocol type.

 Default value: `https`

</td></tr><tr><td>

api\_endpoint\_suffix

</td><td>

Path of the Zabbix API endpoint.

 Default value: `/zabbix/api_jsonrpc.php`

 For Zabbix Cloud environments: As the Zabbix frontend is served from the root URL \(`https://<node-name>.zabbix.cloud`\), set its value to `/api_jsonrpc.php`.

 For custom paths: If your Zabbix frontend URL uses a different subpath, enter that subpath followed by `/api_jsonrpc.php` \(for example, `/custompath/api_jsonrpc.php`\).

</td></tr></tbody>
</table>6.  Right-click the form header and select **Save**.

7.  Click **Test Connector** to verify the connection between the MID Server and the connector.

8.  If the test fails, follow the instructions that are issued by the error to correct the problem and then run another test.

    **Note:** Use a network tool, such as ping, to verify credential correctness and network connectivity from the MID Server to the Zabbix server.

9.  After a successful test, select **Active** and then click **Update**.


-   **[Create Zabbix server credentials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/create-credentials-zabbix.md)**  
Create credentials to access Zabbix server.

**Parent Topic:**[Configure a pull connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/t_EMConfigureConnectorInstance.md)

