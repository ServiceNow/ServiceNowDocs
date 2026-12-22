---
title: Configure a page card
description: Change how a card on a Super Intelligence Control Tower page presents its data so that the page matches the terminology, level of detail, and reporting focus your organization works with.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-configure-widget.html
release: brazil
topic_type: task
last_updated: "2026-09-21"
reading_time_minutes: 4
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configuring pages, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Configure a page card

Change how a card on a Super Intelligence Control Tower page presents its data so that the page matches the terminology, level of detail, and reporting focus your organization works with.

## Before you begin

Role required: sn\_ai\_governance.workspace\_admin

## About this task

The settings available for a card depend on how that card gets its data. Cards that read directly from tables on your instance provide a condition builder in addition to their presentation settings. Cards that retrieve their data from an API provide presentation settings only. Saved changes apply to every user on the instance.

You can configure cards on all pages and tabs except Activity Center, the Inventory list views, the Policies tab, and Settings.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home**.

2.  Navigate to the page that you want to configure.

3.  Select the edit icon \(\[Omitted image "aict-edit-widget.png"\] Alt text:\) to enter editor mode.

    A configuration control appears on each card that you can change.

4.  Select the configuration control on the card that you want to change.

5.  Change the settings for one or more cards.

    Leave a text field empty to keep the value that the card ships with. The names of the settings vary by card.

<table><thead><tr><th align="left" id="d42353e141">

Common configuration options

</th><th align="left" id="d42353e144">

Description

</th></tr></thead><tbody><tr><td id="d42353e150">

**Card title**

</td><td>

Enter the text that you want to display in the title of the card.

</td></tr><tr><td id="d42353e159">

**Card subtitle**

</td><td>

Enter the text that you want to display in the subtitle of the card.

</td></tr><tr><td id="d42353e168">

**Empty-state message**

</td><td>

Enter the message that you want users to read when the card has no data to display.

</td></tr><tr><td id="d42353e180">

**Chart type**

</td><td>

Select the chart type that presents the data most clearly for your organization. For example, change a donut chart to a pie chart or a semi-donut chart, change a dial to a gauge, or show a trend chart as an area chart.

</td></tr><tr><td id="d42353e193">

**Data labels**

</td><td>

Adjust the label text to match the terms your organization uses.

</td></tr><tr><td id="d42353e202">

**Show category legend**

</td><td>

Show or hide the legend, depending on whether the labels repeat information that the chart already conveys.

</td></tr><tr><td id="d42353e211">

**Poor score threshold and Good score boundary**

</td><td>

Set the score ranges that rate a result as poor, fair, or good. Scores below the poor score threshold rate poor, and scores at or above the good score boundary rate good. For example, with the poor score threshold set to 70 and the good score boundary set to 90, a score of 78 percent rates fair. These settings are available only for cards that show a rating.

</td></tr><tr><td id="d42353e220">

**Chart center content and Chart center size**

</td><td>

Choose what the center of the chart shows, and set its size. For example, show the score and its label at a larger size. These settings are available only for cards that show a rating.

</td></tr><tr><td id="d42353e229">

**Number of rows and sort order**

</td><td>

1.  Set the number of rows that you want a ranked list to display.
2.  Select the sort order so that the list opens on the records you want to review first, such as the lowest scores rather than the highest.


</td></tr><tr><td id="d42353e247">

**Additional filter**

</td><td>

1.  In the condition builder, select the field, operator, and value that limit the card to the records you want it to report on.
2.  Add more conditions as needed.
 The condition builder is available only for cards that read directly from tables on your instance. The condition also applies to the page that the card navigates to.

</td></tr><tr><td id="d42353e269">

**Show view-all arrow**

</td><td>

Show or hide the arrow icon to view all items.

</td></tr><tr><td id="d42353e278">

**View-all URL**

</td><td>

Enter the URL that you want the arrow icon to open, so that users move to the list or page your organization works from.

 This setting is available only for cards that already include an icon for navigating to another page.

</td></tr><tr><td id="d42353e293">

**Asset**

</td><td>

Select the AI asset whose data the card shows. This setting is required when you place a card that reports on a single asset outside its asset page. Without an asset, the card stays empty.

</td></tr><tr><td id="d42353e302">

**Optional card elements**

</td><td>

Turn off the elements that your organization doesn't track, to reduce the amount of information on a page. For example, you might hide token statistics, trend lines, a filter dropdown, or the chart in a card that also displays a total.

</td></tr></tbody>
</table>    \[Omitted image "aict-edit-widget-example.png"\] Alt text: Configuration options shown when editing the Inventory card on the Home page.

6.  Return a card to the settings it ships with.

    You can restore a card whether or not you have already saved your changes to it. Restoring a saved configuration removes it for every user and leaves the page layout unchanged.

    1.  Open the card menu.

    2.  Select **Restore defaults**.

7.  Restrict which users can see the card.

    To create or change a card's access roles, elevate to the security\_admin role. Users with only the admin role can view the access roles but can't change them. The card is hidden on every page for users who don't meet the access control that you add.

    1.  Open the card menu.

    2.  Select **Access roles**.

    3.  Create or edit the read access control for the card.

8.  Close the edit card panel.

9.  Save the configuration changes that you made for all cards in the current session by selecting **Save**.

    **Save** saves every unsaved change on the page, including layout changes. If you select **Exit** before you save, your unsaved changes are discarded.


## Result

Control Tower users see the configured cards the next time the page loads.

**Parent Topic:**[Configuring pages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-page-widgets.md)

