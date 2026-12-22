---
title: Task outages
description: An outage is the actual downtime of a configuration item \(CI\). The Outage \[cmdb\_ci\_outage\] table stores outage records, and the Task-Outage \[task\_outage\] table maps tasks in the Task \[task\] table to those outages.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/task-outage/task-outage.html
release: brazil
product: Task Outage
classification: task-outage
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Task outages

An outage is the actual downtime of a configuration item \(CI\). The Outage \[cmdb\_ci\_outage\] table stores outage records, and the Task-Outage \[task\_outage\] table maps tasks in the Task \[task\] table to those outages.

Use the Outage records to capture when a configuration item is down, degraded, or in planned maintenance. You can link the Outage record, to related incidents, problems, and change requests records. One outage can be linked to several tasks, which helps you correlate related incidents during a major incident.

Outage records support availability reporting, such as how often a service goes down or how many outages a change caused. They don't control Event Management alert suppression. The planned start and end dates of a change request determine its maintenance window. You can start or end task outage notification during major incident to keep the stakeholders informed about the downtime of the CI.

-   **[Activate Task-Outage Relationship](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/task-outage/activate-task-outage.md)**  
Activate the Task-Outage Relationship plugin \(com.snc.task\_outage\) to track outage duration.
-   **[Add the Create Outage UI action to another task form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/task-outage/t_AddTheUIActionToAnotherTaskForm.md)**  
Add the **Create Outage** UI action to other task forms so that users can create outages from those records. By default, the UI action is available on the incident, change request and problem forms.
-   **[Associate a task with an outage](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/task-outage/t_AssociateATaskToAnOutage.md)**  
Associate one or more tasks, such as incident and problem tasks, with an existing outage to track the work related to that outage.
-   **[Create an outage from a task](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/task-outage/t_CreateAnOutageFromATask.md)**  
Create an outage from a task record to understand the downtime of a configuration item.
-   **[Domain separation and task outage](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/task-outage/domain-separation-task-outage.md)**  
Task outage supports domain separation, which enables you to separate data, processes, and administrative tasks into logical groupings called domains. You can then control several aspects of this separation, including which users can see and access data.
-   **[Task Outage glossary](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/task-outage/glossary-landing-itsm-task-outage.md)**  
Definitions of the terms and concepts used in Task Outage, grouped alphabetically.

**Parent Topic:**[IT Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/r_ITServiceManagement.md)

