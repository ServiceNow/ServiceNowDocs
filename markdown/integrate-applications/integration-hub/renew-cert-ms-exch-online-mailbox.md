---
title: Renew the certificate for the Mailbox actions
description: Replace the certificate that the Microsoft Exchange Online spoke Mailbox actions use before it expires. A self-signed certificate created with the default settings is valid for 1 year.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/renew-cert-ms-exch-online-mailbox.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 1
breadcrumb: [Configure certificate-based authentication for the Microsoft Exchange Online spoke Mailbox actions, Set up Microsoft Exchange Online spoke, Microsoft Exchange Online Spoke, Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Renew the certificate for the Mailbox actions

Replace the certificate that the Microsoft Exchange Online spoke Mailbox actions use before it expires. A self-signed certificate created with the default settings is valid for 1 year.

## Before you begin

-   Role required: admin, with access to the Microsoft Entra ID app registration and the MID Server hosts.

## Procedure

1.  Create a new certificate and export the `.pfx` and `.cer` files. See [Configure certificate-based authentication for the Microsoft Exchange Online spoke Mailbox actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/create-conn-ms-exchange-online-mailbox-action.md).

2.  Upload the new `.cer` file to the app registration.

3.  Import the new `.pfx` file on each MID Server host that runs the Mailbox actions.

4.  Update **Certificate Thumbprint** on the Microsoft Exchange Online MID connection.

5.  After the actions run successfully, remove the old certificate from Microsoft Entra ID.


## Result

The Mailbox actions sign in with the new certificate.

