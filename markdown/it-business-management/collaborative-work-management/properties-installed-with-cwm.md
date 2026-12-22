---
title: Properties installed with Collaborative Work Management
description: System properties that you can configure to include other ServiceNow AI Platform records in CWM Docs and modify the way non-CWM users request access to the workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/collaborative-work-management/properties-installed-with-cwm.html
release: brazil
product: Collaborative Work Management
classification: collaborative-work-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Reference, Collaborative Work Management \(CWM\), Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Properties installed with Collaborative Work Management

System properties that you can configure to include other ServiceNow AI Platform records in CWM Docs and modify the way non-CWM users request access to the workspace.

These properties are available for Collaborative Work Management.

**Note:** To open the System Properties \[sys\_properties\] table, enter `sys_properties.list` in the navigation filter.

<table id="table_tc2_1xr_b1c"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_cwm.request\_role\_access

</td><td>

Property to show or hide the **Request Access** button for non-CWM users in the workspace.By default, the button is hidden. When this property is set to true, an event **sn\_cwm.REQUEST\_ROLE\_ACCESS** is raised.

-   Type: true \| false
-   Default value: false
-   Location: System Property \[sys\_properties\] table
-   Role needed: sn\_cwm.cwm\_admin

</td></tr><tr><td>

sn\_cwm.record\_mention\_config

</td><td>

Property to configure mentioning any ServiceNow AI Platform record within Docs pages of CWM workspace.

 -   Type: string
-   Default value: `[{"sourceTable":"sn_cwm_task","label":"CWM Task","fields":["short_description","number"]}]`

By default, this property is configured to include CWM task records.

-   Location: System Property \[sys\_properties\] table
-   Role needed: sn\_cwm.cwm\_admin

 To include any other ServiceNow AI Platform record, update the property.

 For example, to reference the Incident records in the Docs pages, update the **Value** field of this property to include the Incident table.

 The updated **Value** field would include the configuration for CWM task records and Incident records:

```
[{"sourceTable":"sn_cwm_task","label":"CWM Task","fields":["short_description","number"]},
{"sourceTable":"incident","label":"Incident","fields":["short_description","number"]}]
```

</td></tr><tr><td>

sn\_cwm.include\_additional\_assignee

</td><td>

Property to display tasks assigned to the user in My Work, when the user is added to the **Additional assignee** field.By default, My Work displays only tasks where the user is listed in the **Assigned to** field. When this property is set to true, it includes all tasks assigned to the user through either the **Assigned to** field or the **Additional assignee** field.

-   Type: true \| false
-   Default value: false
-   Location: System Property \[sys\_properties\] table
-   Role needed: sn\_cwm.cwm\_admin

</td></tr><tr><td>

sn\_cwm.connect\_work\_import\_limit

</td><td>

Property to configure the maximum number of items that can be imported to a CWM Board for the first time when using the Connected work feature.

 -   Type: integer
-   Default value: 100
-   Location: System Property \[sys\_properties\] table
-   Role needed: sn\_cwm.cwm\_admin

</td></tr><tr><td>

sn\_cwm.agile\_enabled

</td><td>

Property to control Agile-related features for CWM. If set to true, then agile items like Story and Epic can be created in a CWM Board and Sprint planning feature will be enabled.

 -   Type: true \| false
-   Default value: true
-   Location: System Property \[sys\_properties\] table
-   Role needed: sn\_cwm.cwm\_admin

</td></tr><tr><td>

sn\_docs.is\_live\_presence\_enabled

</td><td>

Property to enable live presence indicators of users on a Doc page.

 When set to false, the **Hide Live Presence** and **Show Live Presence** options aren't available in the three-dot menu of a Doc page.

 -   Type: true \| false
-   Default value: true
-   Location: System Property \[sys\_properties\] table
-   Role needed: sn\_docs.docs\_admin

</td></tr><tr><td>

sn\_cwm.enable\_granular\_security

</td><td>

Property to enforce field-level access control on native CWM tables when data is loaded on a Board. The property applies to the `sn_cwm_task`, `rm_story`, and `rm_scrum_task` tables.

 When set to true, per-row field write access is evaluated for each work item on a Board, based on the accessibility configured for the fields for that user.

 When set to false, the cells on the CWM Board still appear editable, but edits to read-only fields are not saved.

 -   Type: true \| false
-   Default value: false
-   Location: System Property \[sys\_properties\] table
-   Role needed: sn\_cwm.cwm\_user

</td></tr><tr><td>

sn\_cwm.cwm\_board\_batch\_size

</td><td>

Property to determine the number of tasks to be fetched per request when loading a board. This property controls the batch size only.-   Type: string
-   Default value: 200
-   Location: System Property \[sys\_properties\] table
-   Role needed: sn\_cwm.cwm\_admin

</td></tr><tr><td>

sn\_cwm.honorRecordMentionConfig

</td><td>

Property to honor the record mention configuration to determine which records can be mentioned in CWM Docs and doc templates. When set to true, only the tables and fields defined in the `sn_cwm.record_mention_config` property can be mentioned. When set to false, the `sn_cwm.record_mention_config` property is ignored.-   Type: true \| false
-   Default value: true
-   Location: System Property \[sys\_properties\] table
-   Role needed: sn\_cwm.cwm\_admin

</td></tr></tbody>
</table>**Parent Topic:**[Collaborative Work Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/reference-cwm.md)

