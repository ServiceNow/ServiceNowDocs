---
title: Integrate Dynatrace with OAuth authentication
description: Integrate Dynatrace with Event Management by authenticating Dynatrace V1 or V2 tokens in the Dynatrace Monitor.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/event-management/dynatrace-oauth-authentication.html
release: brazil
product: Event Management
classification: event-management
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 4
breadcrumb: [Integrate Dynatrace platform events, Integrate with push connectors, Configure a push connector, Configure Event Management connectors, Event Management Integrations, Configure, Event Management, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Integrate Dynatrace with OAuth authentication

Integrate Dynatrace with Event Management by authenticating Dynatrace V1 or V2 tokens in the Dynatrace Monitor.

## Before you begin

Ensure that the Event Management Connectors \(sn\_em\_connector\) plugin is installed on the ServiceNow AI Platform instance.

The Event Management plugin must be installed on the ServiceNow AI Platform instance.

Complete the prerequisites in [Integrate Dynatrace platform events](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-management/dynatrace-events-integration.md), including verifying that configuration items exist for the hosts managed by Dynatrace.

Role required: evt\_mgmt\_integration

## About this task

Dynatrace integration with OAuth authentication is available starting from the Washington DC platform release or later.

## Procedure

1.  Configuration on the ServiceNow instance.

    1.  Create **glide.oauth.inbound.client.credential.grant\_type.enabled** system property to use Client Credentials grant type for OAuth inbound integrations.

        -   Type: true\|false
        -   Value: true
        **Note:** An administrator must create this system property because the evt\_mgmt\_admin role lacks permission to do so. Without this property, OAuth authentication fails.

    2.  Generate new OAuth credentials, or select an existing OAuth credential, in the authentication section of the Dynatrace integration setup. The Client ID and Client secret are shown so you can copy them. To set up the OAuth client manually instead, complete the following steps.
    3.  Create an OAuth Entity endpoint for clients to access the instance.
        1.  Navigate to **All** &gt; **System OAuth** &gt; **Application Registry** and then select **New**.
        2.  On the interceptor page, select **Create an OAuth API endpoint for external clients** and then fill in the form.
        3.  To create an OAuth client record, select **Submit**.
    4.  Add the OAuth Application User and the Default Grant Type to the created OAuth client record.
        1.  On the OAuth Entity form, add the **OAuth Application User** and the **Default Grant Type** fields to use the Client Credentials grant type for OAuth inbound integrations.
        2.  Open the created OAuth client record.
        3.  From the page header, select the **More** options icon.
        4.  Select **Configure** &gt; **Form Layout**
        5.  On the Form Layout page, add **OAuth Application User and Default Grant Type** from the list of fields.
        6.  **Save** or **Update** the form.
        7.  For the **OAuth Application User** field, select the user.

            The user must have the evt\_mgmt\_integration role that will be used to create the events sent by Dynatrace.

            **Note:** To ensure proper authentication, use the least privileged user with the evt\_mgmt\_integration role, rather than a high privileged user.

        8.  Set **Default Grant Type** field value to **Client Credentials**.
    5.  Create the REST API auth scope. Navigate to **All** &gt; **System Web Services** &gt; **API Auth Scopes** &gt; **REST API Auth Scope**, and create a record. Provide a name, set **Active** to true, set **Auth scope** to `useraccount`, set **REST API** to **Event Connectors**, and select all three **Apply auth scope to all** options \(HTTP methods, versions, and resources\).
2.  Classic approach: define the integration settings in the Dynatrace console.

    1.  Navigate to **Settings** &gt; **Analyze and alert** &gt; **Notifications** &gt; **Problem notifications**.
    2.  In the Set up custom integration form, add the Endpoint URL that you copied from the ServiceNow integration setup.
    3.  Enable **Use OAuth 2.0 for authentication**.
    4.  In the OAuth 2.0 credentials section, perform the following steps.
        1.  Provide Access token URL as `https://<instance_name>.service-now.com/oauth_token.do`.
        2.  Provide the value for **Client ID** with the client id of the OAuth Entity Client created in ServiceNow instance.
        3.  Provide "Client secret" with the client secret of the OAuth Entity Client created in ServiceNow instance.
        4.  Select **Save**.
    5.  In the Custom payload section, add in the following payload structure for the events that will be generated. Ensure that `ImpactedEntities` and `ProblemDetailsJSONv2` are passed as JSON objects, not strings.

        ```
        { 
          "ImpactedEntities": {ImpactedEntities}, 
          "ImpactedEntity": "{ImpactedEntity}", 
          "PID": "{PID}", 
          "ProblemDetailsHTML": "{ProblemDetailsHTML}", 
          "ProblemDetailsJSONv2": {ProblemDetailsJSONv2},  
          "ProblemDetailsMarkdown": "{ProblemDetailsMarkdown}", 
          "ProblemDetailsText": "{ProblemDetailsText}", 
          "ProblemID": "{ProblemID}", 
          "ProblemImpact": "{ProblemImpact}", 
          "ProblemSeverity": "{ProblemSeverity}", 
          "ProblemTitle": "{ProblemTitle}", 
          "ProblemURL": "{ProblemURL}", 
          "State": "{State}", 
          "Tags": "{Tags}" 
        }
        ```

3.  Workflow approach: create the connection and workflow in the Dynatrace console.

    1.  Prerequisite: the user who creates the connection needs the `settings:objects:read`, `settings:objects:write`, and `settings:schemas:read` permissions where `settings:schemaId = "app:dynatrace.servicenow:itom-event.connection"`.
    2.  Add a host pattern: navigate to **Settings** &gt; **General** &gt; **External requests** &gt; **New host pattern**. Enter `{your-instance-name}.service-now.com`, or your custom domain if you use one. This allows Workflows to reach the ServiceNow APIs.
    3.  Grant permissions to Workflows: navigate to **Workflows** &gt; **Settings** &gt; **Authorization settings**. Add `app-settings:objects:read` under **Primary permissions**, along with the standard Workflows permissions.
    4.  Create the ServiceNow ITOM Event connection: navigate to **Settings** &gt; **Connections** &gt; **ServiceNow** &gt; **ITOM Events** tab, and select **Connection**. Enter a **Connection name**. In **ServiceNow ITOM Event API URL**, paste the Endpoint URL. Under **Type**, select **OAuth Client Credentials \(Client ID and Client Secret\)**, enter the Client ID and Client secret of the OAuth client, and then select **Create**.
    5.  Create a workflow from the template **Send problem as ITOM event to ServiceNow**, and in the **Send ITOM Event** action, select the connection you created.
    6.  Review the trigger. By default, it fires for problems in state ACTIVE and CLOSED, for all categories except Info, with a minimum duration of 5 minutes. The filter `isNull(event.severity) or event.severity <= 3` forwards severities 1 to 3 and problems with no severity. Edit the filter if you need severities 4 and 5.
    7.  Save and run the workflow.

## Result

Alerts start flowing from Dynatrace agents into the Event Management plugin. The plugin extracts information from the original Dynatrace alert message to populate the required event fields and inserts the event into the database. In your ServiceNow AI Platform instance, navigate to All Events to see the events.

**Note:** By default, host binding is enabled for Dynatrace events for \(AWS/Azure/GCP\) providers. If all hosts in the environment are discovered using Cloud Discovery by providing credentials and discovered resources are in the cmdb\_ci\_vm\_object list, then the VM binding may not occur. To resolve this, you must enable the Dynatrace - General event rule. For further information about Event rules, see [Event rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-management/create-event-rules.md).

