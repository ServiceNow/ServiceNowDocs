---
title: Types of landing pages in Service Operations Workspace for ITSM
description: Tier 1 and tier 2 landing pages give agents quick visibility into assigned work, announcements, and upcoming tasks, based on the audience they belong to.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/service-operations-workspace/landing-page-types-sow.html
release: brazil
product: Service Operations Workspace
classification: service-operations-workspace
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Access controls in Service Operations Workspace for ITSM, Getting started with Service Operations Workspace for ITSM, Configuring Service Operations Workspace for ITSM, Service Operations Workspace for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Types of landing pages in Service Operations Workspace for ITSM

Tier 1 and tier 2 landing pages give agents quick visibility into assigned work, announcements, and upcoming tasks, based on the audience they belong to.

The following landing pages are available by default for the Service Operations Workspace ITSM Applications \(sn\_sow\_itsm\_cont\) application:

-   Tier 1 landing page
-   Tier 2 landing page

Other landing pages are available if you have the corresponding plugins installed, for example, Service Operations Workspace ITOM Apps \(sn\_sow\_itom\_cont\).

**Important:**

-   A user's access to the landing page is based on the audience associated with that page. Configure the audiences with the required service desk groups and the users that are part of these service desk groups can then access the landing page. For information about audiences, see [Learn about audiences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/add-audiences.md).
-   When multiple audiences are available for the landing page, the audience with the lowest order applies.

## Criteria to access the tier 1 landing page

Any user that meets one of the following audience criteria is redirected by default to the tier 1 landing page.

|Audience|Role|User criteria inclusion|
|--------|----|-----------------------|
|SOW Common Audience|admin|None|
|SOW Service Desk Audience Granular|sn\_incident\_write|User should belong to a user group included in the **Service Desk Group Inclusion** user criteria inclusion of the audience.|
|SOW Service Desk Audience|itil|User should belong to a user group included in the **Service Desk Group Inclusion** user criteria inclusion of the audience.|

## Criteria to access the tier 2 landing page

Any user that meets the following audience criteria is redirected by default to the tier 2 landing page.

|Audience|Role|User criteria inclusion|
|--------|----|-----------------------|
|SOW Tier 2/3 landing page Audience|itil|None|

