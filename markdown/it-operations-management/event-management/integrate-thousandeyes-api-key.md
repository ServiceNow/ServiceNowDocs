---
title: Integrate ThousandEyes with REST API key token
description: Integrate using an API key to establish secure communication and automate data exchange via REST API. This simplifies integration, enabling seamless access to services and enhancing operational efficiency.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/event-management/integrate-thousandeyes-api-key.html
release: brazil
product: Event Management
classification: event-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Integrate ThousandEyes platform events, Integrate with push connectors, Configure a push connector, Configure Event Management connectors, Event Management Integrations, Configure, Event Management, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Integrate ThousandEyes with REST API key token

Integrate using an API key to establish secure communication and automate data exchange via REST API. This simplifies integration, enabling seamless access to services and enhancing operational efficiency.

## Before you begin

Role required: evt\_mgmt\_integration

## Procedure

1.  Navigate to **All** &gt; **System Web Services** &gt; **API Access Policies** &gt; **REST API Key**.

    \[Omitted image "em-rest-api-navigation.png"\] Alt text: Rest API navigation

2.  Select **New**.

3.  On the form, fill the fields.

    **Note:** The user needs to be created with the evt\_mgmt\_integration role. Create a new one on the sys\_user table to use here to facilitate the right access.

    |Field|Description|
    |-----|-----------|
    |Name|Name to identify the REST API Key|
    |Description|Description for the REST API Key.|
    |Active|Status of the REST API Key.|
    |User|User associated to the REST API Key. Use the look-up icon to select the user.|
    |Auth Scope|Option to add auth scope to manage the authority of the REST API Key.|
    |Token|The REST API key generated. Copy the key to use as part of the REST API call within the Header or Query parameter.|
    |Expiry|Time after which the credential is no longer valid. Empty value means no expiration.|

4.  Unlock Auth Scope and add: UserAccount.

5.  Use the form menu and select **Save**.

    The system generates a token and saves it in the **Token** field. To see the token, use the lock icon and copy the contents display below the field. This is your query parameter \(or header\) value when your other system sends a REST API request to ServiceNow.

    \[Omitted image "em-rest-api-token.png"\] Alt text: Rest API token generated in the Token field.


## Result

Now you are ready to start sending events. In your monitoring tool you can send events either with the header or the query `param: x-sn-apikey`. For example:

```
https://[INSTANCENAME].service-now.com/api/sn_em_connector/em/inbound_event?source=[SOURCENAME]&sys_id=[SYSID OF PUSH CONNECTOR INSTANCE]&x-sn-apikey=[AUTH TOKEN]
```

