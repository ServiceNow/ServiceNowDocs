---
title: Integrate Dynatrace platform events
description: Integrate Dynatrace with Event Management by adding the Dynatrace Monitor as an authenticated data source.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/event-management/dynatrace-events-integration.html
release: brazil
product: Event Management
classification: event-management
topic_type: concept
last_updated: "2026-11-26"
reading_time_minutes: 4
breadcrumb: [Integrate with push connectors, Configure a push connector, Configure Event Management connectors, Event Management Integrations, Configure, Event Management, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Integrate Dynatrace platform events

Integrate Dynatrace with Event Management by adding the Dynatrace Monitor as an authenticated data source.

## Choose an integration approach

|Approach|What it uses|Choose it when|
|--------|------------|--------------|
|Classic approach|A custom integration under Problem notifications, with a custom payload|You use the existing Problem notifications setup|
|Workflow approach|The Dynatrace Workflows template **Send problem as ITOM event to ServiceNow**|You use Dynatrace Workflows to automate problem handling|

Both approaches send events to the Endpoint URL and support Basic and OAuth authentication.

## What authentication is used

There are two methods of authentication:

-   OAuth authentication: Provides enterprise-grade authentication to keep your enterprise environment safe. Authentication is performed using Dynatrace Monitor V1 or V2 access tokens. For more information, see [Integrate Dynatrace with OAuth authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-management/dynatrace-oauth-authentication.md).
-   Basic authentication: Provides a basic standard of authentication, without the need for Dynatrace Active Directory. This authentication can be especially useful for distributed small teams, such as SRE or DevOps teams. For more information, see [Integrate Dynatrace with basic authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-management/dynatrace-events-webhook.md).

## Before you begin

-   Verify that configuration items \(CIs\) for the hosts managed by Dynatrace exist in ServiceNow. These CIs can be physical or virtual, and can be either manually created or discovered using IP discovery or Cloud Discovery.
-   If you use the Service Graph Connector for Dynatrace SaaS, enter its Connection\_sys\_id in the Provide details step, under Advanced settings. Otherwise, leave it empty.
-   Copy the Endpoint URL and the credentials for your chosen authentication method.

## Set up authentication on the ServiceNow instance

In the authentication section above, you can create or reuse the credentials directly:

-   **Basic:** Select **Generate new basic auth user** to create a user with the `evt_mgmt_integration` role. The user name and password are shown so you can copy them. Or select an existing user from the list.
-   **OAuth:** Select **Generate new OAuth credentials** to create an OAuth client record in the Application Registry. The Client ID and Client secret are shown so you can copy them. Or select an existing OAuth credential from the **Existing OAuth credentials** list.

Required for OAuth, including generated credentials: create the **glide.oauth.inbound.client.credential.grant\_type.enabled** system property. Without this property, OAuth authentication fails. For the steps, see [Integrate Dynatrace with OAuth authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-management/dynatrace-oauth-authentication.md).

To set up the user or the OAuth client manually instead, see [Integrate Dynatrace with basic authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-management/dynatrace-events-webhook.md) for basic authentication or [Integrate Dynatrace with OAuth authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-management/dynatrace-oauth-authentication.md) for OAuth authentication.

**Note:** To ensure proper authentication, use the least privileged user with the `evt_mgmt_integration` role, rather than a high privileged user.

## Configure Dynatrace \(common to both approaches\)

Define the following in your Dynatrace console before you set up the classic or workflow approach.

1.  Define Host Naming rules: navigate to **Settings** &gt; **Process and contextualize** &gt; **Naming** &gt; **Host naming**. Define the Host Naming rules for each cloud provider \(Azure, AWS, GCP\) to uniquely identify a CI from ServiceNow. This ensures that the ServiceNow CIs can be uniquely identified from the data received from Dynatrace.

    **Note:** You do not need to create a Host Naming rule for VMware machines because Dynatrace manages them as physical servers.

2.  Define anomaly detection rules: navigate to **Settings** &gt; **Analyze and alert** &gt; **Alerts** &gt; **Infrastructure**. In the **Hosts** tab, define rules on when to create alerts on the managed hosts.

## How the workflow builds the event

The Workflow approach uses the Dynatrace Workflows template to build the event itself, so no custom payload is needed. The template sets the following event fields.

-   **Node**

    The host name when the root cause or first affected entity is a host.

-   **Type**

    The problem category.

-   **Message Key**

    &lt;environment id&gt;: &lt;problem display id&gt;, which deduplicates updates to the same problem.

-   **Severity**

    Mapped to the ServiceNow 0-4 scale \(default 3\).

-   **Resolution State**

    ACTIVE becomes New and CLOSED becomes Closing, so closed problems clear their alerts.

-   **Time of event**

    A UTC timestamp in the format YYYY-MM-DD HH:MM:SS, taken from the problem start or end time, or from the event timestamp if neither is available.

-   **Metric name**

    The first impact level and the problem category combined, or whichever of the two is available.

-   **Description**

    The problem description from Dynatrace.

-   **Additional Info**

    The problem URL, workflow link, tags and the full Davis problem event.


**Note:** When a problem is reopened in Dynatrace, the original start time is retained and not updated to the time of reopening. This behavior is intentional and reflects how Dynatrace manages the problem lifecycle. Problems reopened within the defined reopening period \(typically 30 minutes\) are treated as a continuation of the original issue. The start time continues to reflect the timestamp of the earliest triggering event, even after reopening.

Do not use the evidence details timestamp as a substitute for the problem start time. The evidence timestamp refers to individual contributing events within the problem. It is part of the Root Cause Analysis \(RCA\) and does not indicate the start or duration of the overall problem.

Starting from the Xanadu release, the base system rules provided with the connector, which you have not previously used \(i.e., neither activated, deactivated, nor modified\), will now have the **Apply additional matching rules** check box set to true. Previously, this check box was disabled. This change allows you to execute more event rules or automation using the same filter conditions for the connector.

**Note:** This feature applies only to active event rules.

