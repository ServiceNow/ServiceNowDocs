---
title: Create a system user for OAuth authentication in SAP
description: Create a dedicated system user in SAP to serve as the OAuth 2.0 client ID for the Software Asset Management integration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/create-system-user-oauth-sap.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [SAP system user, OAuth authentication, SU01, SAP OAuth user, OAuth client ID, SOAUTH2, OAuth 2.0, system user type, OAUTH\_USER, OAuth client password, SAP Basis administrator]
breadcrumb: [SAP integration setup, Software Asset Management publisher pack for SAP, Supported software publisher licenses, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create a system user for OAuth authentication in SAP

Create a dedicated system user in SAP to serve as the OAuth 2.0 client ID for the Software Asset Management integration.

## Before you begin

The OData services must be activated and the system alias assigned before you create the OAuth system user. See [Activate OData services and assign a system alias](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/activate-odata-services-sap.md).

Role required: SAP Basis administrator

## About this task

Use transaction code **SU01** to create the system user. You use the system user as the OAuth client ID when you configure the OAuth client in the **SOAUTH2** transaction.

## Procedure

1.  Open transaction code **SU01** in your SAP system and create a user.

    For example, `OAUTH_USER`.

2.  Set the **User Type** value to **System**.

3.  Generate a password for the user and save it in a secure location.

    You need this password when you configure the OAuth client.

4.  Select **Save**.


## What to do next

Configure the OAuth client in SAP. For details, see [Configure an OAuth client in SAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/configure-oauth-client-sap.md).

**Parent Topic:**[SAP integration setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/setup-sap-integration.md)

