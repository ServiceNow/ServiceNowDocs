---
title: Create a Slack channel for your project
description: Create a Slack channel for your project to start collaborating with your team and receive timely updates of the project.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/project-management/create-collab-channel-from-project.html
release: brazil
product: Project Management
classification: project-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Collaborate with your project teams using PPM Collaboration application, Using Project Management, Project Management, Project Portfolio Management, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create a Slack channel for your project

Create a Slack channel for your project to start collaborating with your team and receive timely updates of the project.

## Before you begin

Ensure that the project for which you want to create a Slack channel is active and not in a closed state.

Role required: it\_project\_manager

**Important:** You must be the designated project manager for this project in addition to having the it\_project\_manager role.

## Procedure

1.  Navigate to **All** &gt; **Project** &gt; **Projects** &gt; **All**.

2.  Open the project for which you want to create a Slack channel.

    Ensure that you are the project manager for the project you open.

3.  Enable collaboration for the project by selecting the **Enable Slack Collaboration** related link.


## Result

-   A channel in Slack is created for this project. You can see the channel's name in the success message on your project form. You can also view a link in the project form to access your Slack channel, selecting on the link will navigate you to the Slack channel for your project.
-   You and any existing assignees and additional assignees of active project tasks for this project are added as members to this channel.

    Assignees and additional assignees of project tasks that you create later will be automatically added as members to this channel if you enable the Add Assigned Users To Channel flow. However, new or existing stakeholders added to the project are not added as members to this channel.

    **Note:** Users assigned to the tasks \(assignee and additional assignee\) from Planning Console will not be added automatically to the Slack channel.

-   Once a channel is successfully created for a project, the **Enable Slack Collaboration** related link is removed from that project. Collaboration cannot be enabled for both Slack and Microsoft Teams for the same project. If you have selected on the **Enable Slack Collaboration** related link for a project, and you select the **Enable MS Teams Collaboration** related link before the Slack channel is created, a message will be displayed specifying that Slack channel creation is in progress.

If you are unable to create a channel, retry the procedure after sometime. If the issue persists, contact your system administrator.

**Parent Topic:**[Using Project Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-management/using-project-management.md)

**Related topics**  


[Collaborate with your project teams using PPM Collaboration application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-management/ppm-collab-overview.md)

