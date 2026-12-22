---
title: Set up the CPQ Admin MCP server
description: Connect your ServiceNow instance to your ServiceNow CPQ admin tenant, enabling the CPQ AI agents to add fields and configuration rules to configurable offerings in ServiceNow CPQ and deploy the configuration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/set-up-cpq-admin-mcp-server.html
release: brazil
topic_type: task
last_updated: "2026-12-17"
reading_time_minutes: 3
keywords: [CPQ Admin MCP server]
breadcrumb: [ServiceNow Otto for Product Catalog Management, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up the CPQ Admin MCP server

Connect your ServiceNow instance to your ServiceNow CPQ admin tenant, enabling the CPQ AI agents to add fields and configuration rules to configurable offerings in ServiceNow CPQ and deploy the configuration.

## Before you begin

Role required: admin

## Procedure

1.  Create a ServiceNow CPQ admin API key.

    1.  Navigate to **All** &gt; **Product Catalog Management** &gt; **Offerings** &gt; **CPQ Administration**.

    1.  On the CPQ Administration page, select **UTILITIES** and then select **Admin API Keys**.

    2.  Select **+ New**.

    3.  On the Add API Key dialog box, fill in the fields.

        |Field|Description|
        |-----|-----------|
        |Name|Name of the admin API key.|
        |User ID|User ID of the user.|
        |Expiration Date|Date on which the API key expires.|
        |Permission|This must be set to Admin.|

    4.  Select **Save**.

    5.  Copy the API key to the clipboard.

        **Note:** You can copy an admin API key only when it is created. Make sure to copy and store the key.

2.  Configure the CPQ Admin MCP connection to enable the CPQ Advanced Field Configurator and CPQ Advanced Rules Configurator AI agents to communicate with your ServiceNow CPQ environment.

    1.  Navigate to **All** &gt; **System Definition** &gt; **Scripts - Background**.

    2.  Modify the following script before entering it in the Run script \(JavaScript executed on server\) field.

        Replace &lt;ServiceNow CPQ Host URL&gt; with your ServiceNow CPQ environment URL.

        ```
        // ============================================================ 
        // ServiceNow Otto for Product Catalog Management - Set the CPQ Admin MCP connection 
        // ====================================================================== 
        // This script sets the ServiceNow CPQ host on the "CPQ Admin MCP" connection. 
        // The CPQ Advanced Field Configurator and the CPQ Advanced Rules Configurator AI agents use this connection. 
        // The script does not set the API key. After the script runs, open the credential link that it shows. 
        // Enter the key in the "API Key" field as "Bearer <key>". 
         
        var adminHost = '<ServiceNow CPQ Host URL>';            // e.g. 'https://your-host.env.logik.io' (no path) 
         
        // ---- Do not edit below this line ---- 
         
        var CONNECTION_SYS_ID = '20a4f86493b813904696f8c6dd03d680'; // "CPQ Admin MCP" (http_connection) 
        var CREDENTIAL_SYS_ID = '20a4f86493b813904696f8c6dd03d67e'; // "CPQ Admin MCP" (api_key_credentials) 
         
        var host = adminHost.trim().replace(/^https?:\/\//, '').split('/')[0]; 
        var adminUrl = 'https://' + host + '/api/mcp'; 
        var instanceUrl = gs.getProperty('glide.servlet.uri'); 
         
        var conn = new GlideRecord('http_connection'); 
        if (!conn.get(CONNECTION_SYS_ID)) { 
            gs.info('FAILED - Connection record ' + CONNECTION_SYS_ID + ' not found. Install Product Catalog Management AI first.'); 
        } else { 
            conn.setValue('connection_url', adminUrl); 
            conn.setValue('host', host); 
            if (conn.update()) { 
                gs.info('SUCCESS - Connection URL set to ' + adminUrl); 
                gs.info('NEXT - Enter the API key in the credential form: ' + 
                    instanceUrl + 'api_key_credentials.do?sys_id=' + CREDENTIAL_SYS_ID); 
            } else { 
                gs.info('FAILED - Could not update the connection record.'); 
            } 
        } 
        ```

    3.  Select **Run Script**.

        When the script completes execution, the execution log displays a success message confirming the connection URL, as shown in the following example:

        ```
        *** Script: SUCCESS - Connection URL set to <ServiceNow CPQ Host URL>/api/mcp
        *** Script: NEXT - Enter the API key in the credential form: <ServiceNow CPQ Host URL>/api_key_credentials.do?sys_id=20a4f86493b813904696f8c6dd03d67e
        ```

    4.  Open the API key credential URL in another browser window.

        The API Key Credentials CPQ Admin MCP form opens.

    5.  In the **API Key** field, enter your ServiceNow CPQ admin API key in the following format.

        ```
        Bearer <API key>
        ```

        Replace the &lt;API key&gt; with the actual key you copied earlier.

    6.  Select **Update**.


## Result

The CPQ Admin MCP connection is configured with your ServiceNow CPQ MCP endpoint and API key credentials for use by the CPQ Advanced Field Configurator and CPQ Advanced Rules Configurator AI agents.

## What to do next

Verify the setup by creating fields and rules using the ServiceNow Otto panel. For sample prompts, see:

-   [Create and deploy configuration rules conversationally](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-config-rule-product-catalog-agent.md)
-   [Create and deploy configuration fields conversationally](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-config-field-product-catalog-agent.md)

