---
title: Recalculate sprint story points to exclude scrum tasks
description: Run the Recalculate story point excluding scrum task scheduled job after you upgrade Collaborative Work Management to remove scrum task story points from the story point totals of existing sprints.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/collaborative-work-management/cwm-recalculate-sprint-story-points-job.html
release: brazil
product: Collaborative Work Management
classification: collaborative-work-management
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 1
keywords: [scheduled job, story points, scrum tasks, sprint, upgrade]
breadcrumb: [Configure, Collaborative Work Management \(CWM\), Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Recalculate sprint story points to exclude scrum tasks

Run the Recalculate story point excluding scrum task scheduled job after you upgrade Collaborative Work Management to remove scrum task story points from the story point totals of existing sprints.

## Before you begin

Role required: admin

## About this task

In earlier versions, the story points of scrum tasks were added to the parent story's points in the **Estimated story points** and **Actual story points** fields of the CWM Sprint \[sn\_cwm\_sprint\] record. Scrum task story points are no longer counted. Sprints that existed before the upgrade keep their earlier totals until you run this job.

The job updates these values:

-   For sprints in the Planning state, **Estimated story points** is set to the total story points of the items in the sprint, without scrum tasks.
-   For sprints in the Current or Completed state, **Actual story points** is set to the same total.

The job ships inactive and runs only when you run it manually. Only Boards that have scrum tasks with story points are processed, and only sprints whose value differs are updated, so you can run the job more than once.

**Note:** The job doesn't change estimated story points for sprints that are already started or completed. The value committed when the sprint started can't be reconstructed, so these sprints' estimated story points keep their earlier value.

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Scheduled Jobs**.

2.  Filter the **Name** field to locate and open **Recalculate story point excluding scrum task**.

3.  In the message regarding the application scope, select **Edit this record in Collaborative Work Management**.

4.  Select the **Active** check box.

5.  Select **Execute Now**.

    The job runs once.


## Result

The sprint story point totals no longer include scrum task story points. The job writes the number of sprints processed and updated to the system log.

**Related topics**  


[Team sprint tracker dashboard in Collaborative Work Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/cwm-team-sprint-tracker-dashboard.md)

[Activate the sprint data job for burnup and burndown widgets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/cwm-activate-daily-sprint-data-collection-job.md)

