---
title: Set up a runtime client
description: Configure a runtime client. Doing so creates a token that you can use to authenticate runtime calls. This can be useful when ServiceNow CPQ is embedded within a VisualForce page.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/setting\_up\_a\_runtime\_client.html
release: brazil
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up a runtime client

Configure a runtime client. Doing so creates a token that you can use to authenticate runtime calls. This can be useful when ServiceNow CPQ is embedded within a VisualForce page.

## Before you begin

Role required: None

## About this task

Runtime clients can be set up that provide a token for authentication of runtime calls when launching ServiceNow CPQ outside of the regular workflow. For example, ServiceNow CPQ may be started through a quote in Salesforce when embedding ServiceNow CPQ in a Visualforce page, Lightning web component, or HTML page.

**Note:** This authentication can be used only by end users launching a ServiceNow CPQ configuration in runtime. To authenticate admin calls, use admin API keys. For a more complete discussion of admin API keys, see [Intro to admin API keys](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-admin-api-keys.md).

## Procedure

1.  Create a runtime client.

    \[Omitted image "cpq-runtime-client.png"\] Alt text: runtime clients user interface

    1.  Navigate to **Utilities** &gt; **Runtime Clients** in the left-hand navigation pane.

    2.  In the upper-right corner, select **New**.

2.  Configure the runtime client.

    \[Omitted image "cpq-runtime-client-add.png"\] Alt text: Add a runtime client interface

    1.  Enter a name for your runtime client.

    2.  Set the **User ID**.

        The user ID is attached to any calls authenticated by this runtime client, which can help you track the origin of the calls.

    3.  For **Permissions**, select either **Config** or **Config and Flightpath**.

        Config lets you launch configurations. Flightpath lets you access Flightpath data of the configuration for debugging.

    4.  Set an expiration date for the runtime client.

        You can change this expiration date later to extend or shorten the time frame during which the token can be used.

    5.  In the origins box, enter the URL of an origin that makes calls using this token as authentication.

        For example, `https://<yourCPQUrlName>.<sector>.logik.io` or `*.salesforce.com`.

        **Note:** Make sure that your origin does not have a trailing slash. For example, use `*.salesforce.com` and not `*.salesforce.com/`.

    6.  Select **Add Origin**, and repeat these two substeps for each origin that you want to add.

    7.  When all the origins have been added, select **Save**.

3.  Open the runtime client that you created and copy the token.

    \[Omitted image "cpq-runtime-client-edit.png"\] Alt text: Edit runtime client


**Related topics**  


[Use case: Embed ServiceNow CPQ UI in a Salesforce VisualForce page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use_case_embed_logik_io_ui_in_salesforce_visualforce_page.md)

