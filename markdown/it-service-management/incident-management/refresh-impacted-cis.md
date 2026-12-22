---
title: Refresh impacted services and CIs for an incident
description: Refresh the Impacted Services or CIs related list of an incident to update its records and the records in the Service Offerings and Business Applications related lists. The records are refreshed and updated based on the affected CIs. You can then identify the impacted services and CIs and act on them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/incident-management/refresh-impacted-cis.html
release: brazil
product: Incident Management
classification: incident-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Managing incidents, Incident Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Refresh impacted services and CIs for an incident

Refresh the Impacted Services or CIs related list of an incident to update its records and the records in the Service Offerings and Business Applications related lists. The records are refreshed and updated based on the affected CIs. You can then identify the impacted services and CIs and act on them.

## Before you begin

The Business Applications related list must be configured.

Role required: itil, incident\_manager, sn\_incident\_write, or admin

## About this task

When you refresh impacted services, the Impacted Services/CIs, Business Applications, and the Service Offerings related lists are updated based on the affected CIs. The records in each related list are unique even though the impact can be from a single affected CI. The following properties are responsible for this functionality:

-   **Populate Impacted Services based on Affected CIs. Note: This requires any Business Service identified to have previously been converted to an Application Service.** \(**com.snc.incident.refresh\_impacted.include\_affected\_cis**\)
-   **Impacted CIs/Services related list is generated via events. When enabled the refresh will be executed in the background and the user will be notified on completion.** \(**com.snc.incident.refresh\_impacted.event**\)
-   **Populate the Business Application related list for incidents** \(**com.snc.incident.populate\_business\_application**\)
-   **Populate the Service Offering related list for incidents** \(**com.snc.incident.populate\_service\_offering**\)
-   **Populate the Refresh impacted services has been initiated message that is displayed on the UI when the Refresh impacted services UI action is clicked.** \(**com.snc.incident.refresh\_impacted\_services.message.show**\)

    **Note:** By default, the property is set to true.

-   **Control and refresh the creation of live feed messages** \(**com.snc.incident.refresh\_impacted\_notify\_user**\)

    **Note:** By default, the property is set to true.


## Procedure

1.  Navigate to **All** &gt; **Incident** &gt; **Open**.

    **Note:** If the UI16 module link redirection feature is enabled in Service Operations Workspace \(SOW\) and the UI16 module supports the redirect configuration, navigating through UI16 paths automatically redirects you to the equivalent list or record pages in SOW instead of displaying the UI16 forms or lists. For more information, see [Redirect UI16 module links to Service Operations Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/redirect-ui16-module-links-sow.md).

2.  Open the incident record for which to refresh the related lists that are based on affected CIs.

3.  Select the Additional actions icon \[Omitted image "context-menu.png"\] Alt text: and then select **Refresh Impacted Services**.

    The records in the Impacted Services/CIs, Business Applications, and Service Offerings related lists are updated.


