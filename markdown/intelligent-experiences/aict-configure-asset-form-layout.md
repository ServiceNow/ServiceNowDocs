---
title: Configure an asset form layout
description: Show the asset fields and sections that your governance process uses, in the order your teams work through them, by arranging the asset forms in the Super Intelligence Control Tower inventory.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-configure-asset-form-layout.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 3
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configuring pages, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Configure an asset form layout

Show the asset fields and sections that your governance process uses, in the order your teams work through them, by arranging the asset forms in the Super Intelligence Control Tower inventory.

## Before you begin

Role required: sn\_ai\_governance.workspace\_admin

## About this task

Form layouts apply to every user who opens the form. A form keeps its editing, validation, and access control behavior when you change its layout.

You can arrange these forms:

-   The Key details form on the Overview tab of an asset record
-   The Use &amp; purpose form on the Overview tab of an asset record
-   The Asset details form and the Use and purpose form on the Details tab of an asset record
-   The selected asset details on the review duplicates page
-   The device details on the Shadow AI pages

**Important:** A form layout belongs to the platform form view that the form uses, not to the card that shows it. Changing a form changes every form that uses the same view.

-   The Asset details form on an AI asset's **Details** tab and the selected asset details on the review duplicates page share a view.
-   Key details on the **Overview** tab uses one view for every asset type except prompts, which have their own view.
-   The Use and purpose form on an AI asset's **Details** tab uses the default view of its table, so changing it changes that table's default form across the instance.
-   The device details on the Shadow AI pages use the form for the device's CMDB class, which is also used outside Control Tower.

Card settings, such as whether section headers appear, are saved separately from the form layout. Restoring a card's default settings leaves its form layout unchanged, and changing the form layout leaves the card settings unchanged.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home**.

2.  Navigate to the page that has the form that you want to arrange.

3.  Select the edit icon \(\[Omitted image "aict-edit-widget.png"\] Alt text:\) to enter editor mode.

    Each form card that you can arrange has a **Configure form layout** button and a **Configure** button.

4.  Arrange the form by using one of these methods.

<table><thead><tr><th align="left" id="d180682e188">

Method

</th><th align="left" id="d180682e191">

Steps

</th></tr></thead><tbody><tr><td id="d180682e197">

**Form Editor on the page**

</td><td>

Use this method to change the form without leaving the page.

 1.  On the form card, select **Configure**.
2.  Add, remove, and reorder the fields and sections of the form.
3.  Select **Exit configuration**.


</td></tr><tr><td id="d180682e227">

**Configure form layout dialog**

</td><td>

Use this method to work on the whole form at once.

 1.  On the form card, select **Configure form layout**.
2.  In the **Configure form layout** dialog, add, remove, and reorder the fields and sections of the form.
3.  Select **Save** in the dialog and then close the dialog.


</td></tr></tbody>
</table>    Section names appear on the form only when **Show section headers** is turned on in the settings for the form card. For more information, see [Configure a page card](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configure-widget.md).

    \[Omitted image "aict-configure-form-layout.png"\] Alt text: Key details card in editor mode with the Configure form layout and Configure buttons, and the Form Editor showing the Key details section with its fields.

5.  Select **Save**.

    Changes that you make in the Form Editor are saved with the page. The dialog saves its own changes.

6.  Select **Exit**.


## Result

The form shows the new layout the next time the page loads.

**Parent Topic:**[Configuring pages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-page-widgets.md)

