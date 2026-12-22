---
title: Obtain and apply the runtime token
description: Create a runtime client in ServiceNow CPQ, and then add its token and origin URL to the Salesforce tenant settings.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-b2b-runtime-token.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
breadcrumb: [ServiceNow CPQ integration with Salesforce B2B Commerce, ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Obtain and apply the runtime token

Create a runtime client in ServiceNow CPQ, and then add its token and origin URL to the Salesforce tenant settings.

## Before you begin

The B2B integration components must be installed to Salesforce. For instructions, see [Install the B2B integration components to Salesforce](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-b2b-install-components.md).

You need access to both ServiceNow CPQ Admin and Salesforce Setup.

Role required:

## About this task

The runtime client token authenticates the B2B integration with ServiceNow CPQ. The URL in the Salesforce tenant settings must match one of the origins of the runtime client.

## Procedure

1.  In ServiceNow CPQ, create a runtime client with an origin that matches the ServiceNow CPQ base URL.

    Select **Copy** to copy the client token.

    \[Omitted image "cpq-integration-SFB2B-runtime-client-origin.png"\] Alt text: Edit runtime client

2.  In Salesforce, from Setup Home, go to **Custom Code** &gt; **Custom Settings**.

3.  For ServiceNow CPQ Tenant, click **Manage**.

    \[Omitted image "cpq-integration-SFB2B-SF-options-manage.png"\] Alt text: Custom settings screen

4.  Open the tenant settings for editing.

    1.  If settings already exist, click **Edit**.

    2.  If no settings exist, click **New** above the **Default Organization Level Value** header.

    \[Omitted image "cpq-integration-SFB2B-SF-custom-setting-edit.png"\] Alt text: Tenant details

5.  In the **Runtime Client Token** field, paste the token that you copied.

    Verify that the URL field or fields are set to the same URL as one of the runtime client's origins in ServiceNow CPQ Admin.

    \[Omitted image "cpq-integration-SFB2B-SF-custom-settings-2.png"\] Alt text: Edit tenant screen

6.  Click **Save**.


## Result

The runtime client token is saved in the Salesforce tenant settings, and the B2B integration can authenticate with ServiceNow CPQ.

**Parent Topic:**[ServiceNow CPQ integration with Salesforce B2B Commerce](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/logik_io_integration_with_salesforce_b2b_commerce.md)

**Related topics**  


[Install the B2B integration components to Salesforce](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-b2b-install-components.md)

[Set field-level security for B2B integration fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-b2b-field-level-security.md)

[Set Visualforce page access for the configurator](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-b2b-visualforce-page-access.md)

