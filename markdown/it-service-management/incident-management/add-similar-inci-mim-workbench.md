---
title: Add similar incidents from the major incident workbench
description: Add similar incidents to a major incident so that the support teams can work on the parent record for a coordinated response process.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/incident-management/add-similar-inci-mim-workbench.html
release: brazil
product: Incident Management
classification: incident-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Major incident workbench, Managing major incidents, Incident Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Add similar incidents from the major incident workbench

Add similar incidents to a major incident so that the support teams can work on the parent record for a coordinated response process.

## Before you begin

Role required: itil, major\_incident\_manager, communication\_manager, incident\_manager, or admin

-   The Predictive Intelligence plugin \(com.glide.platform\_ml\) must be active.
    -   Configure Predictive Intelligence and train the solution definition with the name **ml\_sn\_global\_similar\_incidents\_mim**. For more information on how to train a solution definition, see [Create and train a similarity solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-similarity-solution.md).
-   Ensure that there is an active ML solution at **Predictive Intelligence** &gt; **Similarity** &gt; **Solutions** with the solution name **ml\_sn\_global\_similar\_incidents\_mim**.

## Procedure

1.  Navigate to [Major incident workbench](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/incident-management/major-incident-workbench.md).

2.  Select the **Summary** tab.

3.  In the Child Incidents section, select the **Additional actions** icon \[Omitted image "mim-ellipses.png"\] Alt text: Additional actions icon and then select **Find Similar**.

4.  From the Add Similar Incidents dialog box, select the similar incidents from the list that you want to relate to the major incident and then select **Add Selected**.

    **Note:** An incident that is already accepted as major incident can't be added as a child incident and is excluded from the similar incident list.

    The similar child incidents appear under the Child Incidents section.


**Parent Topic:**[Major incident workbench](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/incident-management/major-incident-workbench.md)

