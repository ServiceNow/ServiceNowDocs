---
title: Set up the Apple Business connection
description: To connect your ServiceNow instance to Apple Business, complete the setup tasks in order, so HAM can download Apple warranty data and model numbers weekly.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/apple-business-connection-setup.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: concept
last_updated: "2026-12-03"
reading_time_minutes: 1
breadcrumb: [Integrations and advanced configuration, Configure, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Set up the Apple Business connection

To connect your ServiceNow instance to Apple Business, complete the setup tasks in order, so HAM can download Apple warranty data and model numbers weekly.

Each task depends on the results of the earlier tasks, so complete them in the following order:

1.  [Create an Apple Business API account](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/create-apple-business-api-acct.md).
2.  [Package the Apple Business private key](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/package-apple-business-key.md).
3.  [Import the Apple Business key into Key Management Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/import-apple-business-key.md).
4.  [Create the Apple Business connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/create-apple-business-connection.md).

-   **[Create an Apple Business API account](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/create-apple-business-api-acct.md)**  
Create an API account in Apple Business and download its private key, so your ServiceNow instance can retrieve warranty and model data.
-   **[Package the Apple Business private key](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/package-apple-business-key.md)**  
Convert the Apple Business private key into a PKCS12 key store \(.p12\), so Key Management Framework can import it.
-   **[Import the Apple Business key into Key Management Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/import-apple-business-key.md)**  
Import the .p12 key store into the Apple Business Spoke key store, so ServiceNow can sign token requests to Apple Business with the private key.
-   **[Create the Apple Business connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/create-apple-business-connection.md)**  
Create the connection that lets your ServiceNow instance get OAuth tokens from Apple Business, so scheduled jobs can download warranty data and model numbers.

**Parent Topic:**[Integrations and advanced configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/integrations-advncd-configs.md)

**Related topics**  


[Apple Business integration for Hardware Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/ham-with-apple-business.md)

