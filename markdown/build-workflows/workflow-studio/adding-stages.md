---
title: Adding stages
description: A stage groups the activities that make up one phase of your process. Add stages to a playbook and order them to match the way the work actually happens.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/build-workflows/workflow-studio/adding-stages.html
release: australia
product: Workflow Studio
classification: workflow-studio
topic_type: concept
last_updated: "2026-10-22"
reading_time_minutes: 1
breadcrumb: [Design playbooks, Playbooks, Workflow Studio, Build workflows]
---

# Adding stages

A stage groups the activities that make up one phase of your process. Add stages to a playbook and order them to match the way the work actually happens.

Every playbook is divided into stages, and each stage holds the activities for that part of the process. Ordering the stages correctly matters. A user working through the playbook moves from one to the next and sees where they are in the process as they go.

Begin by adding a stage and setting its properties. If parts of your process don’t happen one after another, use parallel branches so more than one path can run at the same time.

## Stage details

When you select a stage, the side panel opens. Under the **Details** tab of the side panel, you can add names, descriptions, and start rules to the stages in your playbook. Select the show or hide additional options button to show or hide additional properties for your currently selected stage. The basic details for each stage include:

-   **Label**

    You can enter a display name for your stage. This name appears during playbook runtime.

    **Note:** Keep your stage names brief, as the system truncates long names.

-   **Description**

    Optionally, enter a description for your stage. This description only appears within Playbooks and isn't visible during playbook runtime.

-   **Start Rule**

    Under **Schedule** &gt; **Start Rule**, select a start rule for when your stage should start running:

    -   **When process starts**: Your stage starts running as soon as the playbook starts.
    -   **After specific stages**: Your stage starts running after specified stages have finished running.
-   **Run condition**

    Conditions that must be met to run a stage. You can use data from prior activities to build conditions.


-   **[Add and configure a stage in a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/build-workflows/workflow-studio/add-configure-stage.md)**  
Add and configure a stage in your playbook.
-   **[Parallel branches](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/build-workflows/workflow-studio/create-parallel-activity.md)**  
Add branches for activities and stages that run in parallel to another branch of activities and stages.

**Parent Topic:**[Designing playbooks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/build-workflows/workflow-studio/building-a-process.md)

