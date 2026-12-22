---
title: Party Management Open API v2
description: The Party Management Open API v2 provides endpoints for managing parties with a relationship to the enterprise, such as accounts, consumers, and contacts. Use this API to create, update, retrieve, and inactivate records in the Consumer \[csm\_consumer\], Account \[customer\_account\], and Contact \[customer\_contact\] tables.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/api-reference/rest-apis/tmf-party-mgmt-API-v2.html
release: australia
product: REST APIs
classification: rest-apis
topic_type: concept
last_updated: "2026-11-04"
reading_time_minutes: 2
breadcrumb: [Party Management Open API, REST API reference, API reference, API implementation and reference]
---

# Party Management Open API v2

The Party Management Open API v2 provides endpoints for managing parties with a relationship to the enterprise, such as accounts, consumers, and contacts. Use this API to create, update, retrieve, and inactivate records in the Consumer \[csm\_consumer\], Account \[customer\_account\], and Contact \[customer\_contact\] tables.

The Party Management Open API is a ServiceNow implementation of the TM Forum Party Management API REST specification, based on the TMF632 Party Management API Conformance Profile v5.0.0, June 2025. The API is conformance certified by TM Forum.

This API is provided within the sn\_tmf\_api namespace. The calling user must have the sn\_tmf\_api.party\_integrator role. The Customer Service Base Entities \(com.snc.cs\_base\) plugin is required.

v2 is the current version of the Party Management Open API and aligns with the TMF632 CTK. Requests use v2 by default. To use a [Party Management Open API v1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/tmf-party-mgmt-API-v1.md) endpoint, specify v1 in the endpoint path.

You can extend this API to customize required parameters, request body validation, additional REST operations, and field mappings. Sensitive fields, such as phone numbers, may require special ACL permissions for update or retrieval.

-   **[Party Management v2 – DELETE /api/sn\_tmf\_api/v2/party/individual/\{id\}](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-DELETE-id-v2.md)**  
Inactivates a specified record from the Consumer \[csm\_consumer\] and Contact \[customer\_contact\] tables.
-   **[Party Management - GET /api/sn\_tmf\_api/v2/party/individual/\{id\}](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-GET-id-v2.md)**  
Retrieves a specified record from the Consumer \[csm\_consumer\] or Contact \[customer\_contact\] tables. You can filter results by specific fields.
-   **[Party Management v2 – GET /api/sn\_tmf\_api/v2/party/individual](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-GET-individual-v2.md)**  
Retrieves a list of all individual \(party\) records with a relationship to the enterprise. You can filter results by specific fields or IDs.
-   **[Party Management v2 – GET/api/ sn\_tmf\_api/v2/party/organization/\{id\}](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-GET-org-id-v2.md)**  
Retrieves a specified record from the Account \[customer\_account\] tables. You can filter results by specific fields or IDs.
-   **[Party Management v2 - GET /api/sn\_tmf\_api/v2/party/organization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-GET-org-v2.md)**  
Retrieves organization-level party records from the Company \[core\_company\] and Account \[customer\_account\] tables. You can filter results by specific fields or IDs.
-   **[Party Management v2 – PATCH/api/sn\_tmf\_api/v2/party/individual/\{id\}](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-PATCH-id-v2.md)**  
Updates an existing individual party record in the Consumer \[csm\_consumer\] or Contact \[customer\_contact\] table without replacing the entire resource.
-   **[Party Management v2 - PATCH /api/sn\_tmf\_api/v2/party/organization/\{id\}](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-PATCH-org-id-v2.md)**  
Updates an existing individual party record in the Account \[customer\_account\] tables without replacing the entire resource.
-   **[Party Management v2 - POST /api/sn\_tmf\_api/v2/party/individual](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-POST-individual-v2.md)**  
Creates a new individual party management record in the Consumer \[csm\_consumer\] or Contact \[customer\_contact\] tables.
-   **[Party Management v2 - POST /api/sn\_tmf\_api/v2/party/organization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/partymgmt-POST-org-v2.md)**  
Creates a new party organization record in the Account \[customer\_account\] tables. You can also create and associate Contact and Location records inline during organization creation, eliminating the need for separate POST operations.

**Parent Topic:**[Party Management Open API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/tmf-party-management-open-api.md)

