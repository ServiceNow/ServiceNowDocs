---
title: Configure an on-demand trigger
description: Configure an on-demand launcher so that users can start a playbook when they decide the work begins, instead of waiting for a record change or a schedule.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/build-workflows/workflow-studio/configure-on-demand-trigger.html
release: brazil
product: Workflow Studio
classification: workflow-studio
topic_type: task
last_updated: "2026-11-13"
reading_time_minutes: 3
breadcrumb: [Defining triggers, Design playbooks, Playbooks, Workflow Studio, Build workflows]
solution_area: Platform
solution_area_id: SOLU014
---

# Configure an on-demand trigger

Configure an on-demand launcher so that users can start a playbook when they decide the work begins, instead of waiting for a record change or a schedule.

## Before you begin

Role required: playbook.admin or pd\_author

If the playbook needs input values at launch, define them first in the **Playbook properties** panel. The Inputs tab on the on-demand properties appears only after at least one input is defined. Inputs you mark as mandatory are shown as required fields on the welcome page.

## About this task

Some work doesn’t start with a record. An agent decides when the process begins, and there’s no record creation or schedule for a trigger to react to.

On-demand properties control the playbook launcher. The launcher is an entry point for starting a playbook whenever it's needed, instead of waiting for a trigger to start it automatically. It names the playbook and can describe what the user is about to work through. If the playbook runs against a parent record that doesn't exist yet, the launcher can create that record first.

## Procedure

1.  Navigate to **All** &gt; **Process Automation** &gt; **Workflow Studio** &gt; **Playbooks**.

2.  Open the playbook that you want to configure or create a playbook.

3.  On the left sidebar, select **Triggers** \(\[Omitted image "triggers-icon.png"\] Alt text: Icon to open the triggers.\)\).

    **Note:** For a record-driven playbook, you can't open triggers until the parent table is specified for the playbook. To specify a parent table, edit **Start** in the diagram view, or open the **More actions menu** \(\[Omitted image "icon-horizontal-menu.png"\] Alt text: More actions menu\) and select **Properties**. A standalone playbook uses an execution table that's set automatically, so no parent table is required.

4.  Under **On-demand triggers**, select **On-demand properties**.

    The on-demand properties open on the UI Layout tab.

5.  On the **UI Layout** tab of the on-demand properties, accept or change the **Title**.

    The title is required and names the process on the launcher \(welcome page\).

6.  Add a **Description** to explain what the playbook does and what the user is about to work through.

7.  Include the generate new record form on the launcher \(welcome page\) to create a record if one doesn't exist on the parent table.

    1.  Turn on **Include a create new record form**.

    2.  In **Form View**, specify the form view that the record form presents.

        The list shows the form views defined on the parent table. To inspect or edit a view before selecting it, select the open icon beside the field. The view opens in the Forms builder. You can change the parent table only for a record-driven playbook.

    3.  In **Template Fields**, select a field to include default text for the record form.

        The list shows the fields from the form view.

    4.  To add another field, select **Add Field**.

8.  If the playbook has inputs, select the **Inputs** tab and enter the values to pass to the playbook when it's started on demand.

    Inputs reach the playbook only through the on-demand launch path. If a record-based or scheduled trigger starts the playbook instead, these values aren't used.

9.  Select **Save and close**.


## Result

When a user starts the playbook, a launcher \(welcome page\) presents the title and description that you entered, along with the record form if you included one.

**Note:** A nested playbook starts when its parent reaches it, so it never shows a welcome page.

## What to do next

Set who can start the playbook at runtime. In the **Playbook properties** panel, on the **Runtime permissions** tab, select the launch permission for the roles or user criteria that you want to permit.

**Parent Topic:**[Defining triggers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/workflow-studio/process-automation-designer-triggers.md)

**Related topics**  


[Defining triggers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/workflow-studio/process-automation-designer-triggers.md)

