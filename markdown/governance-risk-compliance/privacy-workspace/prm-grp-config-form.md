---
title: Group configuration form for vertical layouts
description: Each group configuration defines one related list in the vertical layout on a record page. Use these fields to name the item, position it, and choose whether it holds several related lists and pages or opens just one.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/privacy-workspace/prm-grp-config-form.html
release: brazil
product: Privacy Workspace
classification: privacy-workspace
topic_type: reference
last_updated: "2026-11-25"
reading_time_minutes: 2
breadcrumb: [Configure vertical layout in processing activities, Configure, Privacy Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Group configuration form for vertical layouts

Each group configuration defines one related list in the vertical layout on a record page. Use these fields to name the item, position it, and choose whether it holds several related lists and pages or opens just one.

<table id="table_grp_cfg_vrt"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Table configuration

</td><td>

Table configuration that this group belongs to. This field is automatically set to the table configuration that you opened.

</td></tr><tr><td>

Application

</td><td>

Application scope that this group belongs to. This field is automatically set and is read-only.

</td></tr><tr><td>

Name

</td><td>

Label of the group in the vertical layout. Long names are shortened in the layout, so keep the name brief. For example, `Assessments`.

</td></tr><tr><td>

Group type

</td><td>

Whether the group holds other items or opens one item directly. The default is Group. The choices are:-   **Group**: The group is a container that a reader expands. You add the contents as group entries. For example, an `Assessments` group holds `Privacy assessments` and `Risk assessments`.
-   **Single**: The group opens one related list or page directly, with nothing nested inside it. This group type doesn't require group entries.

</td></tr><tr><td>

Active

</td><td>

Option to activate the group.

</td></tr><tr><td>

Order

</td><td>

Position of the group in the vertical layout. The default is `100`, which is also the order of the **Details** related list. **Note:** Groups with an order of `100` or less appear before **Details**, and groups with a higher order appear after it. A group that keeps the default order appears before **Details**.

</td></tr><tr><td>

Icon

</td><td>

Icon for the group in the vertical layout.

</td></tr><tr><td>

Type

</td><td>

Kind of content that the group opens. The choices are:-   **UX page**: Select **UX page** to show a page that was built for a specific purpose in UI Builder, such as an overview, a form, or data lineages. For example, the Overview tab in a processing activity record is a UX page.
-   **Related list**: Select **Related list** to show records that are linked to the current record. For example, the Assessments and Issues tabs in a processing activity record are related lists.

This field appears only when the **Group type** is **Single**.

</td></tr><tr><td>

Screen

</td><td>

Screen that holds the page to open. For example, `Overview`.Select the screen before you select the route.

This field appears only when **Type** is **UX page**.

</td></tr><tr><td>

Route

</td><td>

Page to open within the selected screen. The choices are the routes defined for that screen, so this field stays empty until you select a screen. For example, the `Overview` screen has an `Overview` route. This field appears only when **Type** is **UX page**.

**Note:** For a UX page to render in the vertical layout, you must set its **Extension Point** to `Record Vertical Page Collection` in the UX App Routes \[sys\_ux\_app\_route\] table.

</td></tr><tr><td>

Related list

</td><td>

Related list to open. The choices are the related lists on the view named in the table configuration. This field appears only when **Type** is **Related list**.

</td></tr><tr><td>

Params

</td><td>

Name-value pairs to pass to the page when it opens. This field has no effect unless **Type** is **UX page**.

</td></tr><tr><td>

Condition

</td><td>

Conditions to define specific records that the configured groups should apply to. If you leave this field empty, the groups appear on every processing activity record in the table. Alternatively, you could define a condition to show the group only for processing activities that have a compliance score below 50.

</td></tr></tbody>
</table>**Parent Topic:**[Configure vertical layout for related lists in processing activities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/prm-config-vertical-layout-rl.md)

