---
title: Major issue management for case types
description: Use major issue management with your case types so that you can promote a case of any supported case type to a major case and link related cases to it as child cases.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/customer-service-management/major-issue-mgmt-case-types.html
release: australia
topic_type: concept
last_updated: "2026-12-11"
reading_time_minutes: 1
breadcrumb: [Configure major issue management, Configure case management, Case management, Organize agent workspaces, Configure, Customer Service Management]
---

# Major issue management for case types

Use major issue management with your case types so that you can promote a case of any supported case type to a major case and link related cases to it as child cases.

System administrators configure major issue management for each case type. Developers define the fields that each case type requires and copies. Customer service leads use the major case workflow.

## How major cases work with case types

-   A promoted major case has the same case type as the proposed case.
-   Child cases have the same case type as their major case.
-   If the proposed case has no account or contact, the case becomes the major case directly, with no separate parent case.
-   When you create child cases from the **Affected Customers** list, up to 10 recipients are processed immediately. If the list has more than 10 recipients, the child cases are created in the background.
-   A case type that you exclude can't be proposed as a major case.
-   If fields for a case type aren't defined, the default settings from base case fields apply.

## Design considerations

-   Don't mix case types in one major case and its child cases. Different case types can have different fields, which can cause problems when values synchronize from the major case to its child cases.
-   Different case types can have different required fields. Make sure that every required field is defined for the case type so that cases are created without errors.
-   Different case types can have different resolution requirements, such as resolution notes. If they differ, child cases might not close when the major case closes. Align the resolution requirements across the case types that you use together.

## Limitations

-   Partner recipient lists aren't supported for child case creation. Use an account, consumer, or business organization list.
-   In the **Child Cases** and **Related Cases** related lists, **New** creates a base case. To add a case of another case type as a child case, use **Add**.

**Related topics**  


[Configure a case type for major issue management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/configure-case-type-major-issue-mgmt.md)

[Troubleshoot major issue management for case types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/troubleshoot-major-issue-mgmt-case-types.md)

