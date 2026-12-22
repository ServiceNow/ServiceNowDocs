---
title: Configure a page layout
description: Change the presentation and layout of cards in Super Intelligence Control Tower pages by moving, resizing, removing, and adding cards.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-configure-page-layout.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configuring pages, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Configure a page layout

Change the presentation and layout of cards in Super Intelligence Control Tower pages by moving, resizing, removing, and adding cards.

## Before you begin

Role required: sn\_ai\_governance.workspace\_admin

## About this task

A saved layout applies to every user on the instance. Card settings are saved separately from the layout, so you can change either one without affecting the other.

You can arrange the cards on these pages and tabs:

-   The Monitor page, including the chart on the Evaluated sessions tab and the session details page
-   The Risk and compliance page
-   The Strategize, Prioritize, and Execute pages
-   The Overview, Details, Monitor, Risk and compliance, Security, Value &amp; engagement, and Templates tabs of an asset record

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home**.

2.  Navigate to the page that you want to arrange.

3.  Select the edit icon \(\[Omitted image "aict-edit-widget.png"\] Alt text:\) to enter editor mode.

    Each area of the page that you can arrange is labeled **Region**.

4.  Make one or more changes to the layout.

    Layout changes can't be undone. To return an area of the page to its default layout, restore its defaults.

<table><thead><tr><th align="left" id="d118201e153">

Change

</th><th align="left" id="d118201e156">

Action

</th></tr></thead><tbody><tr><td id="d118201e162">

**Move a card**

</td><td>

Drag the card to a new position in the same area of the page.

 To move a card to a different area, remove it and then add it in the new area.

</td></tr><tr><td id="d118201e177">

**Change the width of a card**

</td><td>

Drag the resize handle on the edge of the card.

</td></tr><tr><td id="d118201e186">

**Remove a card**

</td><td>

Open the card menu and then select **Remove widget**.

</td></tr><tr><td id="d118201e198">

**Add a card**

</td><td>

1.  Select the add icon \(+\) where you want the card to appear.
2.  In the **Add widget to page** dialog, search for the card.
3.  Select the add icon \(+\) next to the card.
 To add the card in a new row that spans the full width of an area, select the add icon \(+\) at the top or bottom edge of the area.

 The **My widgets** tab lists every custom widget created on the instance, by any user.

 An added card retrieves its own data. A card that reports on a single asset shows the current asset on asset record tabs. On other pages, select the asset in the card settings. Without an asset, the card stays empty. For more information, see [Configure a page card](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configure-widget.md).

 To build a new card, see [Create a custom widget](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configure-custom-widget.md).

</td></tr><tr><td id="d118201e258">

**Restore the default layout**

</td><td>

Select **Region** and then select **Restore defaults**.

 The cards in that area return to their default positions and sizes, and card settings stay as they are. The restored layout is kept after you select **Save**. If you select **Exit** without saving, the saved layout stays.

</td></tr></tbody>
</table>5.  Select **Save**.

    **Save** saves every unsaved change on the page, including card settings. If you select **Exit** before you save, your unsaved changes are discarded.

6.  Select **Exit**.


## Result

Control Tower users see the new layout the next time the page loads.

**Parent Topic:**[Configuring pages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-page-widgets.md)

