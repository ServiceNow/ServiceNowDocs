---
title: Set up work order synchronization in Care Team Operations for Biomed
description: The Field Service Management \[com.snc.work\_management\] plugin is required for work order synchronization to function with Care Team Operations for Biomed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/healthcare-life-sciences/cto-biomed-plugin-info.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Care Team Operations for Biomed, Healthcare Operations, Healthcare and Life Sciences]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up work order synchronization in Care Team Operations for Biomed

The Field Service Management \[com.snc.work\_management\] plugin is required for work order synchronization to function with Care Team Operations for Biomed.

For Care Team Operations for Biomed to create work orders from Healthcare Biomed cases, the Field Service Management \[com.snc.work\_management\] plugin must be installed.

This plugin provides all roles and features needed for the healthcare biomed case to synchronize with work orders.

For information on fulfilling work orders, see [Manage work orders](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/c_ManageWorkOrders.md).

When a work order is created from a Care Team Operations for Biomed case, the work order gets the case's short description, description, and service organizations. When the work order is updated, the case is updated to match:

-   **State**: The case state is set according to a predefined state mapping. To change which work order state maps to which case state, see [Modify state decision tables in Care Team Operations for Biomed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/cto-biomed-modify-states.md).
-   **Assignment**: The case gets the work order's assignment group and assigned to values. The case service organization is set from the work order's provider service organization.
-   **Comments**: Work order comments are added to the case as work notes.
-   **Resolution**: When the work order is resolved, its close notes are copied to the case, and the case gets a resolution code.

Changes to work order tasks aren't copied to the case.

**If the Field Service Management \[com.snc.work\_management\] plugin isn’t installed:**

Work orders won’t be created from healthcare biomed cases. Instead, agents work on fulfilling those cases directly from their portals.

Cases created are assigned to assignment groups based on the requesting location associations and are configured normally with CSM case management functionality.

