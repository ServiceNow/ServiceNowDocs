---
title: Email Composer and Email Viewer
description: Learn about how the Email Composer and Email Viewer function with CSM Configurable Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/migration-compose-preview-email.html
release: brazil
topic_type: concept
last_updated: "2026-10-25"
reading_time_minutes: 1
breadcrumb: [Migrate Agent Workspace features to CSM/FSM Configurable Workspace, Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Email Composer and Email Viewer

Learn about how the Email Composer and Email Viewer function with CSM Configurable Workspace.

In CSM Configurable Workspace, agents compose and preview email on the record page, such as the case page, without switching tabs. The Email Composer and Email Viewer components provide this experience, and there's no legacy table to migrate. Verify that both components appear on the record pages where agents handle email. If a page doesn't have them, add them in UI Builder.

## Email Composer

The Email Composer component enables requestors and fulfillers to use email to communicate. The component is associated with a record to include conversations as part of the record. For example, an agent can compose an email to a customer to gather information about the customer's case.

|Legacy table name|UIB table name|
|-----------------|--------------|
|No corresponding table|sys\_ux\_screen|

Configure the Email Composer in [UI Builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder-overview.md).

For more information about the Email Composer component, see [Next Experience Components documentation](https://developer.servicenow.com/dev.do#!/reference/next-experience/components?&query=&order_by=nameAsc&limit=120&offset=0&categories[]=uib_component&categories[]=uib_macroponent-component&categories[]=uib_facades).

## Email Viewer

The Email Viewer component enables customer service agents to preview emails in CSM Configurable Workspace before sending them to customers. The component is associated with a record to include emails as part of the record.

|Legacy table name|UIB table name|
|-----------------|--------------|
|No corresponding table|sys\_ux\_screen|

Configure the Email Viewer in [UI Builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder-overview.md).

For more information about the Email Viewer component, see [Next Experience Components documentation](https://developer.servicenow.com/dev.do#!/reference/next-experience/components?&query=&order_by=nameAsc&limit=120&offset=0&categories[]=uib_component&categories[]=uib_macroponent-component&categories[]=uib_facades).

