---
title: Set up a runtime client
description: Configure a runtime client. Doing so creates a token that you can use to authenticate runtime calls. This can be useful when ServiceNow CPQ is embedded in a VisualForce page.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/order-management/cpq-set-up-a-runtime-client.html
release: australia
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [ServiceNow CPQ admin settings, ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up a runtime client

Configure a runtime client. Doing so creates a token that you can use to authenticate runtime calls. This can be useful when ServiceNow CPQ is embedded in a VisualForce page.

## Before you begin

Role required: admin

## About this task

Runtime clients can be set up that provide a token for authentication of runtime calls when launching ServiceNow CPQ outside of the regular workflow. For example, ServiceNow CPQ may be started through a quote in Salesforce when embedding ServiceNow CPQ in a Visualforce page, Lightning web component, or HTML page.

**Note:** This authentication can be used only by end users launching a ServiceNow CPQ configuration in runtime. To authenticate admin calls, users should leverage [Admin API Keys](https://logikio3.my.site.com/s/article/Logik-io-admin-API-Keys).

## Procedure

1.  In the Utilities tab of the navigation pane, click **Runtime clients**.

2.  Click **New**.

    \[Omitted image "cpq-runtime-client.png"\] Alt text: Runtime clients user interface

3.  Name the runtime client.

    \[Omitted image "cpq-runtime-client-add.png"\] Alt text: Add a runtime client interface

4.  Set the user ID.

    Setting the user ID attaches the ID to all calls authenticated by this client. This can help track the origin of the calls.

5.  Set whether the permissions apply to Config or Config and Flightpath.

    Config enables launching configurations. Flightpath helps with debugging by allowing for accessing the flightpath data of the configuration.

6.  Set an expiration date for the runtime client \(optional\).

    The expiration date can be changed to extend or shorten the time frame during which this token can be used.

7.  Add a URL, such as `https://<yourCPQUrlName>.<sector>.cpq` or `*.salesforce.com`, and then click `Add Origin`.

    Users must specify the origin of calls made using this token to authenticate. Make sure that the URL has no trailing slash. For example, use \*.salesforce.com and not `*.salesforce.com/`. You can continue adding origins by repeating this step. When all the origins have been entered, click **Save** \(6\).

8.  Click to open the new runtime client, and copy the token.

    \[Omitted image "cpq-runtime-client-edit.png"\] Alt text: Edit runtime client


**Related topics**  


[Use case: Embed ServiceNow CPQ UI in a Salesforce VisualForce page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/use_case_embed_logik_io_ui_in_salesforce_visualforce_page.md)

