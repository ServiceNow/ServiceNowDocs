---
title: Create an activity action
description: Create an activity action to add a button, header icon, or drop-down item to an activity's playbook card.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/build-workflows/workflow-studio/create-activity-action.html
release: zurich
product: Workflow Studio
classification: workflow-studio
topic_type: task
last_updated: "2026-12-02"
reading_time_minutes: 3
breadcrumb: [Customize Playbook Experience, Use, Workflow Studio, Build workflows]
---

# Create an activity action

Create an activity action to add a button, header icon, or drop-down item to an activity's playbook card.

## Before you begin

Role required: playbook.admin

## About this task

An activity action operates on the record associated with a single activity. This makes it the level to use for completing an activity, skipping it, saving a form embedded in its card, or opening a related record. To act on the record that the playbook runs on, create a playbook action or a stage action instead.

An action's behavior is defined separately from the way it displays. This means the same action can render as a button in the card footer, an icon in the card header, or an item in the card's drop-down menu.

## Procedure

1.  Navigate to **All** &gt; **Playbook Experience** &gt; **Actions** &gt; **Activity Actions**.

2.  Select **New**.

    The **Action Assignment New record** form opens.

    \[Omitted image "activity-action-playbooks.png"\] Alt text: Action assignment new record form.

3.  Complete the following fields.

    1.  Enter an **Action label** and an **Action name** for the action.

        The label appears on the button, in the icon tooltip, or in the drop-down item. The name identifies the action in the action assignment list, and an action overrides any other action that shares its name and has a higher order.

    2.  In the **Implemented as** field, select how the action runs.

        Your selection either adds a reference field below **Implemented as**, or adds a script tab at the bottom of the form. Nothing else on the form changes.

        -   **UI Component** renders a reusable component on the card. Specify the component in the **Specify UI component** field.
        -   **Client Action** dispatches a client action inside the playbook, specified in the **Specify client action** field. The client actions that ship with Playbook Experience signal the subflow that runs the activity. This is how an action such as Mark Complete moves the activity to a completed state.
        -   **Server Script** runs JavaScript on the server or database.
        -   **UXF Client Action** dispatches an existing UXF client action, specified in the **Specify client action** field. Use it to reuse an action already configured for a table in a workspace. A UXF client action can also fire a page-level event in UI Builder.
        -   **Client Script** runs JavaScript in the web browser.
    3.  In the **Table** field, select the table of the activity's associated record.

        An action operates against one record only. **Table** is required and defaults to Global. Select Global when the activity type has no associated record, or when the action applies to every table.

    4.  In the **Tooltip** field, enter text that appears for the action.

    5.  Select an **Icon** from the platform's icon set.

    6.  Select the **Order** in which the action appears relative to other actions.

    7.  Select the **Render Mode**.

        **Button type** and **Button Position** apply when the render mode is **Button**. **Overflow Menu** doesn't have a **Tooltip** or **Icon**.

    8.  Select **Form Fields Required** if the action needs data that the user enters on the card.

        This option submits the form, runs client scripts and business rule validations, and runs the action when the record saves. When the activity's form is too large to fit on the card, the form opens in a modal and the action's label gains an ellipsis.

    9.  Enter a **Description** for internal reference.

4.  Select the **Conditions** tab and set the conditions under which the action renders.

    An action renders only when every one of its conditions is satisfied for the card, the user, and the record. Conditions that query several tables slow down every card that evaluates them. The access options require the user to hold create, read, write, or delete access on the associated record. **Requires read access** is selected by default.\[Omitted image "activity-action-condition-playbook.png"\] Alt text: Action assignment new record condition form.

5.  Select **Submit**.


## Result

The action is available to map to a playbook experience. It doesn't render on a card until it's mapped to an experience, or until it's added to an activity in the Playbook Designer by overriding that activity's buttons. For more information, see [Playbook activity state mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/build-workflows/workflow-studio/playbook-activity-state-mapping.md).

## What to do next

Apply the action to a playbook experience so that it renders at runtime.

For an action implemented as a UXF client action, bind the action to a handled event in UI Builder. In a custom layout, an activity action is dispatched by the Activity Viewer component.

**Parent Topic:**[Customizing Playbook Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/build-workflows/workflow-studio/playbook-experience-admins.md)

