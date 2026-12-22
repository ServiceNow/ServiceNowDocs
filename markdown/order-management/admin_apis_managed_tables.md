---
title: Admin APIs: Managed tables
description: Information about APIs that interact with managed tables
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/order-management/admin\_apis\_managed\_tables.html
release: australia
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [API overview and resources, ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Admin APIs: Managed tables

Information about APIs that interact with managed tables

Use [Admin API keys](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/cpq-admin-api-keys.md) to interact with the ServiceNow CPQ APIs for managed tables. Bulk-level permissions are necessary for your admin API key to authenticate calls related to managed tables. For more information on these APIs, see the full API documentation:

[ServiceNow CPQ API documentation](https://api-docs.logik.io/#introduction)

The following Postman collection demonstrates how to retrieve and manipulate table metadata and data using the deprecated JWT authorization noted below:

[Postman Collection managed tables APIs](https://drive.google.com/file/d/1V4c1SbBsIDwlJ0bZ7UPF2tO1-_R2Xegk/view?usp=share_link)

The following operations are demonstrated in this collection:

-   Retrieving a list of all tables defined in an environment
-   Manipulating table metadata \(schema\)
    -   Retrieving table metadata
    -   Uploading table metadata
    -   Adding table metadata
    -   Deleting table metadata
-   Manipulating table data
    -   Retrieving table data
    -   Adding a table data row
    -   Updating a table data row
    -   Deleting a table data row
    -   Uploading table data via CSV
    -   Exporting table data to CSV
    -   Getting the status of an export job
    -   Replacing a table

All calls use JWT authorization. The bearer token is stored in the global variable `{{logik_admin_BearerToken}}`. For instructions for generating JWT, see:

[Admin APIs: Authentication using a Salesforce-connected app](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/admin-apis-authentication-via-salesforce-connected-app.md)

