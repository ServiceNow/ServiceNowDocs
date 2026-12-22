---
title: Authenticate admin API calls using a Salesforce JWT
description: Create a Salesforce connected app and generate a JSON web token \(JWT\) that you can use as a bearer token for ServiceNow CPQ admin API calls.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/admin-apis-authentication-via-salesforce-connected-app.html
release: brazil
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [API overview and resources, ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Authenticate admin API calls using a Salesforce JWT

Create a Salesforce connected app and generate a JSON web token \(JWT\) that you can use as a bearer token for ServiceNow CPQ admin API calls.

## Before you begin

An integration user must exist in your Salesforce org so that it can be selected as the Run As user for the connected app.

Role required: Salesforce administrator \(access to Setup and App Manager\).

## About this task

Use this task to authenticate ServiceNow CPQ administration API calls when ServiceNow CPQ uses Salesforce for user authentication. The JWT that you generate can be used as a bearer token to manipulate managed tables, write rules, deploy blueprints, and perform other admin API operations.

**Note:** Admin API keys are the recommended method for authenticating admin API calls. See [Intro to admin API keys](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-admin-api-keys.md). The JWT method was recommended before February 2025 and has since been deprecated by Salesforce. Use this task only if you cannot use admin API keys, and follow the steps below rather than any earlier version of this procedure.

## Procedure

1.  Go to Salesforce Setup, and then navigate to **Apps** &gt; **App Manager**.

2.  Create a connected app, or update your existing JWT connected app so that its OAuth settings match the following image.

    If you are updating an existing app, it must already have been created by following the instructions in the legacy asset token flow.

    \[Omitted image "cpq-apis-enable-oauth-settings.png"\] Alt text: API settings

3.  Select **Manage** in your JWT connected app, and then select **Edit Policies**.

    1.  In the **Client Credentials Flow** section, select your integration user in the **Run As** field.

    2.  In the **JWT-Based Access Token Settings for Named Users** section, select **Issue JSON Web Token \(JWT\)-based access tokens**, and then select a default timeout.

    3.  Select **Save**.

    \[Omitted image "cpq-apis-policies.png"\] Alt text: OAuth Policies

4.  Get the client ID and client secret for the connected app by navigating to **Consumer Key and Secret** &gt; **Manage Consumer Details**.

5.  Generate the JWT by using the Postman collection for your instance, which makes a single call to Salesforce.

    The Postman collection is documented at [https://logikio.atlassian.net/wiki/spaces/CS/pages/1615036449/Admin+APIs+Authentication+via+Salesforce+Connected+App](https://logikio.atlassian.net/wiki/spaces/CS/pages/1615036449/Admin+APIs+Authentication+via+Salesforce+Connected+App).

    For in-depth information about the Salesforce flow, see [OAuth 2.0 Client Credentials Flow for Server-to-Server Integration](https://help.salesforce.com/s/articleView?id=xcloud.remoteaccess_oauth_client_credentials_flow.htm&type=5).

    Salesforce returns an access token. Because the **Issue JSON Web Token \(JWT\)-based access tokens for named users** setting is enabled, this token is a JWT.


## Result

The JWT is ready to use as a bearer token in the Authorization header of ServiceNow CPQ admin API calls.

