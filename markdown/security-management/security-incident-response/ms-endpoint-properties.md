---
title: Microsoft Cloud endpoints
description: The Exchange Online integration uses the following endpoints for each Microsoft cloud environment.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/ms-endpoint-properties.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 1
keywords: [Microsoft cloud endpoints, Endpoint properties]
breadcrumb: [Configure, Microsoft Exchange Online integration, Security Incident Response integrations, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Microsoft Cloud endpoints

The Exchange Online integration uses the following endpoints for each Microsoft cloud environment.

|Option|Entra ID endpoint|Graph endpoint|
|------|-----------------|--------------|
|Commercial \(default\)|[https://login.microsoftonline.com](https://login.microsoftonline.com)|[https://graph.microsoft.com](https://graph.microsoft.com)|
|GCC High|[https://login.microsoftonline.us](https://login.microsoftonline.us)|[https://graph.microsoft.us](https://graph.microsoft.us)|
|DoD|[https://login.microsoftonline.us](https://login.microsoftonline.us)|[https://dod-graph.microsoft.us](https://dod-graph.microsoft.us)|

The OAuth scope is the Graph endpoint with `/.default` appended.

## Endpoint properties

Commercial tenants use the base properties. GCC High and DoD tenants use the properties with the `.gcc_high` and `.dod` suffixes. Don’t change these properties unless ServiceNow Support instructs you to.

-   **sn\_sec\_ms\_ex\_on.msft\_entra\_id\_endpoint**
-   **sn\_sec\_ms\_ex\_on.msft\_entra\_id\_endpoint.gcc\_high**
-   **sn\_sec\_ms\_ex\_on.msft\_entra\_id\_endpoint.dod**
-   **sn\_sec\_ms\_ex\_on.graph\_url**
-   **sn\_sec\_ms\_ex\_on.graph\_url.gcc\_high**
-   **sn\_sec\_ms\_ex\_on.graph\_url.dod**

**Parent Topic:**[Configure the Microsoft Exchange Online integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/msx_configure.md)

