---
title: Integrate Dynatrace with basic authentication
description: Integrate Dynatrace with Event Management by using basic authentication in the Dynatrace console.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/event-management/dynatrace-events-webhook.html
release: brazil
product: Event Management
classification: event-management
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 3
breadcrumb: [Integrate Dynatrace platform events, Integrate with push connectors, Configure a push connector, Configure Event Management connectors, Event Management Integrations, Configure, Event Management, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Integrate Dynatrace with basic authentication

Integrate Dynatrace with Event Management by using basic authentication in the Dynatrace console.

## Before you begin

Ensure that the Event Management Connectors \(sn\_em\_connector\) plugin is installed on the ServiceNow AI Platform instance.

Complete the prerequisites in [Integrate Dynatrace platform events](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-management/dynatrace-events-integration.md), including verifying that configuration items exist for the hosts managed by Dynatrace.

Create a user in the Users table, or select an existing user, with the **evt\_mgmt\_integration** role.

Role required: evt\_mgmt\_integration

## About this task

Configure the Event Management environment for the collection of events from Dynatrace by authenticating Dynatrace as a data source. In your Dynatrace console, set your ServiceNow AI Platform instance as the rest endpoint using a standard webhook.

## Procedure

1.  Set up basic authentication on the ServiceNow instance.

    1.  Generate a basic auth user: in the authentication section of the Dynatrace integration setup, select **Generate new basic auth user**. The user name and password are shown so you can copy them. Or select an existing user from the list.
    2.  To create the user manually instead, navigate to **All** &gt; **User Administration** &gt; **Users**, select **New**, and assign the `evt_mgmt_integration` role to the user. This is the only role required.

        **Note:** To ensure proper authentication, use the least privileged user with the `evt_mgmt_integration` role, rather than a high privileged user.

2.  Classic approach: define the integration settings in the Dynatrace console.

    1.  Navigate to **Settings** &gt; **Analyze and alert** &gt; **Notifications** &gt; **Problem notifications**.

    2.  In the Set up custom integration form, add the Endpoint URL that you copied from the ServiceNow integration setup.

        **Note:**

        For basic authentication, select **Create basic authorization header**. You can see the username and password fields for the user.

    3.  Enter the user name and password of the relevant user.

        **Note:** Ensure the evt\_mgmt\_integration role is assigned to the selected user. To ensure proper authentication, use the least privileged user with the evt\_mgmt\_integration role, rather than a high privileged user.

    4.  In the Custom payload section, add the following payload structure for the events that will be generated.

        Ensure that ImpactedEntities and ProblemDetailsJSONv2 are passed as JSON objects, not strings.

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
    4.  Create the ServiceNow ITOM Event connection: navigate to **Settings** &gt; **Connections** &gt; **ServiceNow** &gt; **ITOM Events** tab, and select **Connection**. Enter a **Connection name**. In **ServiceNow ITOM Event API URL**, paste the Endpoint URL. Under **Type**, select **Basic Authentication \(User and Password\)**, enter the user name and password of the relevant user, and then select **Create**.

        **Note:** Ensure the `evt_mgmt_integration` role is assigned to the selected user. For proper authentication, use the least-privileged user with the `evt_mgmt_integration` role rather than a highly privileged user.

    5.  Create a workflow from the template **Send problem as ITOM event to ServiceNow**, and in the **Send ITOM Event** action, select the connection you created.
    6.  Review the trigger. By default, it fires for problems in state ACTIVE and CLOSED, for all categories except Info, with a minimum duration of 5 minutes. The filter `isNull(event.severity) or event.severity <= 3` forwards severities 1 to 3 and problems with no severity. Edit the filter if you need severities 4 and 5.
    7.  Save and run the workflow.

## Result

Alerts start flowing from the Dynatrace console into the Event Management plugin. The plugin extracts information from the original Dynatrace alert message to populate the required event fields and inserts the event into the database. In your ServiceNow AI Platform instance, navigate to **All Events** to see the events.

**Note:** By default, host binding is enabled for Dynatrace events for all providers \(Azure/AWS/Google\). If all hosts in the environment are discovered using Cloud Discovery by providing credentials and discovered resources are in the cmdb\_ci\_vm\_object list, then the VM binding may not occur. To resolve this, you must enable the **Dynatrace - General** event rule. For further information about Event rules, see [Event rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-management/create-event-rules.md).

