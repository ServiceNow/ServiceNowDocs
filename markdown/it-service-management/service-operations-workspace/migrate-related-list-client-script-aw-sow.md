---
title: Migrate the client script from ITSM Agent Workspace to Service Operations Workspace
description: Configure the client script to migrate the related list declarative actions from ITSM Agent Workspace to Service Operations Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/service-operations-workspace/migrate-related-list-client-script-aw-sow.html
release: brazil
product: Service Operations Workspace
classification: service-operations-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Migration of Related list declarative actions from ITSM Agent Workspace to Service Operations Workspace for ITSM, Configure and customize the migration to SOW, Migrate from ITSM Agent Workspace to Service Operations Workspace for ITSM, Migration from ITSM Agent Workspace to Service Operations Workspace for ITSM, Configuring Service Operations Workspace for ITSM, Service Operations Workspace for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Migrate the client script from ITSM Agent Workspace to Service Operations Workspace

Configure the client script to migrate the related list declarative actions from ITSM Agent Workspace to Service Operations Workspace.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **Now Experience Framework** &gt; **Declarative Actions** &gt; **Related List actions**.

2.  Filter the records where **Implemented As** is set as **Client script**.

3.  View the log in the failed record in the migration process and find the sys\_id of the record from the list of **Related List Actions**.

4.  Select the failed record with the corresponding sys\_id.

5.  Select and hold \(or right-click\) the header, and then select **Insert and Stay**.

6.  Clear the **Workspace** and **View** fields.

7.  Select the **Experience Restricted** check box.

8.  In the **Action configuration** related list, select **Edit**, and then select **SOW Actions** from **Collection** to **Action configurations** list.

9.  Select **Save** to save the **Action configurations** related list.

10. Select **Update**.


**Parent Topic:**[Migration of Related list declarative actions from ITSM Agent Workspace to Service Operations Workspace for ITSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/related-list-declarative-actions-aw-sow.md)

