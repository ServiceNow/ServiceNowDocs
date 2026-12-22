---
title: Group entry form for vertical layout configuration
description: Each group entry defines one related list or page inside a group in the vertical layout. Use these fields to choose the content, label it, and set its position within the group.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/privacy-workspace/prm-grp-entry-form.html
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

# Group entry form for vertical layout configuration

Each group entry defines one related list or page inside a group in the vertical layout. Use these fields to choose the content, label it, and set its position within the group.

<table id="table_grp_ent_vrt"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Group configuration

</td><td>

Group that this entry belongs to. This field is automatically set to the group that you opened.

</td></tr><tr><td>

Application

</td><td>

Application scope that this entry belongs to. This field is automatically set and is read-only.

</td></tr><tr><td>

Name

</td><td>

Label of the entry in the vertical layout. If you leave this field empty, the name of the related list or route is used. **Note:** For a related list that reaches the records through a reference field, the name that is used combines the table label and the field label, such as `Action task->Parent record`. Enter a name to replace labels of this kind.

</td></tr><tr><td>

Order

</td><td>

Position of the entry within the group. The default is `100`. Entries appear in ascending order.

</td></tr><tr><td>

Active

</td><td>

Option to activate the entry. This option is selected by default. A group with no active entries doesn't appear in the vertical layout.

</td></tr><tr><td>

Icon

</td><td>

Icon for the entry in the vertical layout. If you leave this field empty, a document icon is used.

</td></tr><tr><td>

Type

</td><td>

Kind of content that the entry opens. The choices are:-   **UX page**: Select **UX page** to show a page that was built for a specific purpose in UI Builder, such as an overview, a form, or data lineages. For example, the Overview tab in a processing activity record is a UX page.
-   **Related list**: Select **Related list** to show records that are linked to the current record. For example, the Assessments and Issues tabs in a processing activity record are related lists.

</td></tr><tr><td>

Related list

</td><td>

Related list to open. The choices are the related lists on the view named in the table configuration. This field appears only when **Type** is **Related list**.

</td></tr><tr><td>

Screen

</td><td>

Screen that holds the page to open. Select the screen before you select the route. This field appears only when **Type** is **UX page**.

</td></tr><tr><td>

Route

</td><td>

Page to open within the selected screen. The choices are the routes defined for that screen, so this field stays empty until you select a screen. This field appears only when **Type** is **UX page**.**Note:** For a UX page to render in the vertical layout, you must set its **Extension Point** to `Record Vertical Page Collection` in the UX App Routes \[sys\_ux\_app\_route\] table.

</td></tr><tr><td>

Params

</td><td>

Name-value pairs to pass to the page when it opens. This field has no effect unless **Type** is **UX page**.

</td></tr></tbody>
</table>**Parent Topic:**[Configure vertical layout for related lists in processing activities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/prm-config-vertical-layout-rl.md)

