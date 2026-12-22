---
title: Edit an integration
description: Editing an integration enables you to modify existing published integrations to adapt to evolving requirements or correct configurations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/edit-an-integration-sir.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Use SIR Integration Builder, LLM-powered SIR integration builder, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Edit an integration

Editing an integration enables you to modify existing published integrations to adapt to evolving requirements or correct configurations.

When editing an existing integration, note the following:

-   You can't edit the application and connection details. To change credentials or connection details, create an integration.
-   You can only change the capabilities and their API information.
-   You can add or remove capabilities.
-   After making API updates, select the **Save changes** button. You have to create API endpoint details, generate the parsing and invocation scripts. For more details, see [Add APIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/add-apis.md).
-   Once you save and publish your changes, you can’t revert to the previous version from the UI.
-   When you republish an integration, new capabilities are generated, and any capabilities you removed are marked as inactive.

