---
title: Create or migrate a change creator role for Cloud Cost Management
description: Create a change creator role or migrate an existing change creator so that Cloud Cost Management can create change requests on behalf of insights owners.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/cloud-cost-management/configure-change-creator-ccm.html
release: brazil
product: Cloud Cost Management
classification: cloud-cost-management
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 1
breadcrumb: [Configure, Cloud Cost Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create or migrate a change creator role for Cloud Cost Management

Create a change creator role or migrate an existing change creator so that Cloud Cost Management can create change requests on behalf of insights owners.

Role required: admin

From Cloud Cost Management 11.2.0, the change creator is a dedicated internal integration user. Cloud Cost Management uses it to create and update change requests for recommendations, scheduled by insights owners. The change creator connects to the instance through a Basic Auth Profile. Users who schedule jobs don't need access to credential tables.

Choose the path that matches your requirement.

-   **[Configure a change creator role](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/cloud-cost-management/setup-change-creator.md)**

    If you have installed Cloud Cost Management for the first time, or you never configured the change creator. Scheduling a job shows that credential setup is incomplete.

-   **[Migrate existing change creator](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/cloud-cost-management/migrate-existing-change-creator.md)**

    Migrate an existing setup if you set up the change creator earlier and its credential is stored in Discovery credentials. Scheduling a job shows that the credential is still stored in Discovery credentials.


**Note:** Use the same user name and password for the user and the Basic Auth Profile. If you change one, you must change the other.

