---
title: Domain separation and task outage
description: Task outage supports domain separation, which enables you to separate data, processes, and administrative tasks into logical groupings called domains. You can then control several aspects of this separation, including which users can see and access data.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/task-outage/domain-separation-task-outage.html
release: brazil
product: Task Outage
classification: task-outage
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Task outages, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Domain separation and task outage

Task outage supports domain separation, which enables you to separate data, processes, and administrative tasks into logical groupings called domains. You can then control several aspects of this separation, including which users can see and access data.

## Support level: Basic



-   Business logic: Ensure that data goes into the proper domain for the application’s service provider use cases.
-   The application supports domain separation at run time. The domain separation includes separation from the user interface, cache keys, reporting, rollups, and aggregations.
-   The owner of the instance must set up the application to function across multiple tenants.

Sample use case: When a service provider \(SP\) uses chat to respond to a tenant-customer’s message, the customer must be able to see the SP's response.

For more information on support levels, see [Application support for domain separation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/domain-separated-apps.md).

## Task-Outage Relationship table

The Task-Outage Relationship \[task\_outage\] table is domain separated. Outage records are domain separated, so you can expose them to the appropriate personas while helping protect data in other domains. Fulfillers can view any Task-Outage Relationship records regardless of the domain that the records belong to. When an administrator activates the optional Task-Outage Relationship plugin, the plugin installs the Task-Outage Relationship table.

**Parent Topic:**[Task outages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/task-outage/task-outage.md)

**Related topics**  


[Domain separation for service providers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/domain-sep-landing-page.md)

