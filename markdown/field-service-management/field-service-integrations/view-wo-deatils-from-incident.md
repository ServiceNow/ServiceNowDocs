---
title: View work order details from the incident record using the CRM Workspace
description: View or track the progress of work order in the associated incident record from CRM Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/field-service-integrations/view-wo-deatils-from-incident.html
release: brazil
product: Field Service Integrations
classification: field-service-integrations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Integration with Incident Management, Integrating Field Service Management with other applications, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# View work order details from the incident record using the CRM Workspace

View or track the progress of work order in the associated incident record from CRM Workspace.

## Before you begin

Enable the activity function using the IncidentWorkOrderIntegration extension point. For more information, see [Using extension point for incident management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/field-service-integrations/using-extension-point-for-incident-mngmnt.md).

Role required: itil, wm\_admin, and sn\_change\_read

## About this task

ITIL agents can view the progress of a work order directly from a related incident record. The incident record tracking is updated whenever the following updates are made to the work order or related work order tasks:

-   Work notes added to the task
-   State of the task updated

## Procedure

1.  Log in to CRM Workspace.

2.  Click the **List** icon \(\[Omitted image "list-icon-black.png"\] Alt text: List icon\).

3.  In the Lists panel, navigate to **Incident** &gt; **All**

4.  Open a incident record for which you want to track the progress.

5.  Click the Details related list.

6.  View the work order progress in the **Activity** section.


**Parent Topic:**[Integration with Incident Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/field-service-integrations/incident-for-fsm.md)

