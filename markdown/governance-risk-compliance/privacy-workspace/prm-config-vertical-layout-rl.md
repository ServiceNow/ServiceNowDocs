---
title: Configure vertical layout for related lists in processing activities
description: Arrange the related lists and pages on a processing activity record vertically. Grouping keeps records that have many related lists readable.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/privacy-workspace/prm-config-vertical-layout-rl.html
release: brazil
product: Privacy Workspace
classification: privacy-workspace
topic_type: task
last_updated: "2026-11-25"
reading_time_minutes: 5
keywords: [vertical layout, related list group, record view configuration, processing activity]
breadcrumb: [Configure, Privacy Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Configure vertical layout for related lists in processing activities

Arrange the related lists and pages on a processing activity record vertically. Grouping keeps records that have many related lists readable.

## Before you begin

The Record - vertical \(sn\_rec\_pg\_vertical\) plugin must be installed.

You can group only the related lists that are already part of the processing activity's Workspace view. To group a related list that isn't on the view yet, add it to the view first. For more information, see [Related lists](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/c_RelatedLists.md).

Roles required: sn\_rec\_pg\_vertical.admin

## About this task

Without the vertical layout configuration, a processing activity lists every related list as a separate tab. You can instead collect those items into named groups, so that a reader opens one group rather than scanning the full list.

A configuration has three levels:

-   A record view configuration holds the table configurations for an application.
-   A table configuration pairs one table with one view.
-   A group configuration defines one item in the vertical layout. A group contains group entries, which are the related lists or pages inside it. However, a single group type points to one related list or page and therefore, needs no group entries.

## Procedure

1.  Navigate to **All** &gt; **Privacy Management** &gt; **General Administration** &gt; **Record View Configuration**.

2.  Select **Privacy Management configuration**.

3.  To add a table configuration, select **New** in the Table configurations related list.

4.  On the form, fill in the fields.

<table id="table_tbl_cfg_vrt"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Record view configuration

</td><td>

Record view configuration that this table configuration belongs to. This field is automatically set to the configuration that you opened.

</td></tr><tr><td>

Application

</td><td>

Application scope that the table configuration belongs to. This field is automatically set and is read-only.

</td></tr><tr><td>

Name

</td><td>

Name of the table configuration. For example, `Processing activity config`.

</td></tr><tr><td>

Table

</td><td>

Table whose record page uses the vertical layout. Select `Processing activity [sn_privacy_processing_activity]`.

</td></tr><tr><td>

Active

</td><td>

Option to activate the table configuration. This option is selected by default. **Note:** A record view configuration can have only one active table configuration for the same table and view. If the processing activity table already has an active configuration for its `Default view`, you can't create another one for the same view.

</td></tr><tr><td>

View

</td><td>

Record view whose related lists you want to group. The processing activity table has two:-   Default view
-   Portal view


</td></tr></tbody>
</table>5.  Select **Submit**.

    The table configuration appears in the **Table configurations** related list of the record view configuration.

6.  To define the groups, open the table configuration that you created.

    The table configuration record has the **Group configurations** and **Header configurations** tabs. In the **Group configurations** tab, define the top-level items and how to group related lists within them. In the **Header configurations** tab, define the details that appear at the top of a record page, such as the state, owner, and record number.

7.  Add a group.

    1.  Select **New** in the **Group configurations** tab.

    2.  On the form, fill in the fields.

        For a description of the fields on the group configuration form, see [Group configuration form for vertical layouts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/prm-grp-config-form.md). If a group type is **Group**, you must add active group entries to it. A group whose group type is **Single** points straight to one related list or page, so it doesn't need entries.

    3.  Select **Submit**.

        The group appears in the **Group configurations** tab.

    4.  To add more groups, repeat Step 7.

8.  Add related lists to the group.

    1.  Open the group from the **Group configurations** tab.

    2.  In the **Group entries** related list, select **New**.

    3.  On the form, fill in the fields.

        For a description of the fields on the group entry form, see [Group entry form for vertical layout configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/prm-grp-entry-form.md).

        **Note:** For a UX page to render in the vertical layout, you must set its **Extension Point** to `Record Vertical Page Collection` in the UX App Routes \[sys\_ux\_app\_route\] table.

    4.  Select **Submit**.

    5.  To add the remaining related lists and pages, repeat these sub-steps.

9.  Apply vertical layout to the activated groups in the processing activity table.

    1.  Navigate to **All** &gt; **Now Experience Framework** &gt; **UI Builder**.

    2.  In the **Experiences** tab, select **Privacy Workspace**.

    3.  Search for **Risk record vertical page**, and open it.

    4.  From the Privacy Workspace experience header, switch to the **Settings** tab.

    5.  Select **Manage conditions**.

    6.  In the **Edit variant conditions** dialog box, fill in the condition.

        The condition tells the variant which table to render the vertical layout for.

        |Field|Value|
        |-----|-----|
        |Parameter|`table`|
        |Operator|`is`|
        |Value|`Processing activity`|

        To configure vertical layout for another table later, add that table's condition with the **or** operator.

    7.  Select **Apply**.

    8.  Select **Save**.

        If you leave the variant without saving, the condition is discarded and the vertical layout doesn't appear. For more information about variant conditions, see [Edit page variant settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/edit-variant-settings.md).


## Result

The groups appear vertically on the processing activity record in the order that you set. Each related list shows the number of records it contains. To confirm, navigate to **Workspaces** &gt; **Privacy Workspace** and open a processing activity record.

-   **[Group configuration form for vertical layouts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/prm-grp-config-form.md)**  
Each group configuration defines one related list in the vertical layout on a record page. Use these fields to name the item, position it, and choose whether it holds several related lists and pages or opens just one.
-   **[Group entry form for vertical layout configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/prm-grp-entry-form.md)**  
Each group entry defines one related list or page inside a group in the vertical layout. Use these fields to choose the content, label it, and set its position within the group.

**Parent Topic:**[Configuring Privacy Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/configure-privacy-mgmt.md)

