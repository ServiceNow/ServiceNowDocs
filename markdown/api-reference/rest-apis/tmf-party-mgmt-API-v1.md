---
title: Party Management Open API v1
description: The Party Management Open API v1 provides endpoints for managing parties with a relationship to the enterprise, such as accounts, consumers, and contacts. Use this API to create, update, retrieve, and inactivate records in the Consumer \[csm\_consumer\], Account \[customer\_account\], and Contact \[customer\_contact\] tables.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/api-reference/rest-apis/tmf-party-mgmt-API-v1.html
release: australia
product: REST APIs
classification: rest-apis
topic_type: concept
last_updated: "2026-11-04"
reading_time_minutes: 2
breadcrumb: [Party Management Open API, REST API reference, API reference, API implementation and reference]
---

# Party Management Open API v1

The Party Management Open API v1 provides endpoints for managing parties with a relationship to the enterprise, such as accounts, consumers, and contacts. Use this API to create, update, retrieve, and inactivate records in the Consumer \[csm\_consumer\], Account \[customer\_account\], and Contact \[customer\_contact\] tables.

**Note:** v2 is available for all Party Management Open API endpoints. Requests use v2 by default; to use a v1 endpoint, specify v1 in the endpoint path. For differences between versions, see [Party Management Open API v2](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/tmf-party-mgmt-API-v2.md).

This API is provided within the sn\_tmf\_api namespace. The calling user must have the sn\_tmf\_api.party\_integrator role. The Customer Service Base Entities \(com.snc.cs\_base\) plugin is required, particularly for all GET operations.

You can extend this API to customize required parameters, request body validation, additional REST operations, and field mappings. Sensitive fields, such as phone numbers, may require special ACL permissions for update or retrieval.

-   **[Party Management v1 – DELETE /api/sn\_tmf\_api/v1/party/individual/\{id\}](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-DELETE-id-v1.md)**  
Inactivates a specified record from the Consumer \[csm\_consumer\] and Contact \[customer\_contact\] tables.
-   **[Party Management v1 - GET /api/sn\_tmf\_api/v1/party/individual/\{id\}](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-GET-id-v1.md)**  
Retrieves a specified record from the Consumer \[csm\_consumer\] or Contact \[customer\_contact\] tables. You can filter results by specific fields.
-   **[Party Management v1 – GET /api/sn\_tmf\_api/v1/party/individual](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-GET-individual-v1.md)**  
Retrieves a list of all individual \(party\) records with a relationship to the enterprise. You can filter results by specific fields or IDs.
-   **[Party Management v1 – GET/api/ sn\_tmf\_api/v1/party/organization/\{id\}](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-GET-org-id-v1.md)**  
Retrieves a specified record from the Account \[customer\_account\] tables. You can filter results by specific fields or IDs.
-   **[Party Management v1 - GET /api/sn\_tmf\_api/v1/party/organization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-GET-org-v1.md)**  
Retrieves organization-level party records from the Company \[core\_company\] and Account \[customer\_account\] tables. You can filter results by specific fields or IDs.
-   **[Party Management v1 – PATCH/api/sn\_tmf\_api/v1/party/individual/\{id\}](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-PATCH-id-v1.md)**  
Updates an existing individual party record in the Consumer \[csm\_consumer\] or Contact \[customer\_contact\] table without replacing the entire resource.
-   **[Party Management v1 - PATCH /api/sn\_tmf\_api/v1/party/organization/\{id\}](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-PATCH-org-id-v1.md)**  
Updates an existing individual party record in the Account \[customer\_account\] tables without replacing the entire resource.
-   **[Party Management v1 - POST /api/sn\_tmf\_api/v1/party/individual](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-POST-individual-v1.md)**  
Creates a new individual party management record in the Consumer \[csm\_consumer\] or Contact \[customer\_contact\] tables.
-   **[Party Management v1 - POST /api/sn\_tmf\_api/v1/party/organization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-POST-org-v1.md)**  
Creates a new party organization record in the Account \[customer\_account\] tables. You can also create and associate Contact and Location records inline during organization creation, eliminating the need for separate POST operations.

**Parent Topic:**[Party Management Open API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/tmf-party-management-open-api.md)

