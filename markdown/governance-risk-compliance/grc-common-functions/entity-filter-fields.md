---
title: Entity filter form
description: Descriptions of the fields displayed in the Entity filters related list under Entity type.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/entity-filter-fields.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: reference
last_updated: "2026-12-07"
reading_time_minutes: 3
breadcrumb: [Create entity filter in workspace, Entity filters, Entities, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Entity filter form

Descriptions of the fields displayed in the Entity filters related list under Entity type.

<table id="table_kv1_tx3_jqb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td class="sub-head" colspan="2">

**Filter for**

</td></tr><tr><td>

Entity type

</td><td>

Name of the entity type under which the new entity filter is created.

</td></tr><tr><td class="sub-head" colspan="2">

**Filter conditions**

</td></tr><tr><td>

Entity filter type

</td><td>

Type of the entity filter that is used for filtering the data. Use the Configuration Management Database \(CMDB\) Query Builder to build your own query.The Configuration Management Database \(CMDB\) is used to search the database for the entities. It provides the following methods for filtering:

-   **Build your own conditions**

Complete the following steps:

    1.  In the **Entity filter type** field, select the entity filter type as **Build your own conditions**.
    2.  In the **Table** field, select a table from the populated list.
    3.  In the **Filter condition** field, select **Set conditions**, build a filter condition, select **Set**, and view the matching results.
-   **Select from predefined queries**

Predefined query to scope the entity. Complete the following steps:

    1.  In the **Query** field, select a predefined query such as **Business Apps using Information Object** that is applicable for the selected entity.

In the **Table** field, the table associated with the entity is automatically populated.

    2.  In the **Information objects** field, select only the applications and processes that have information objects associated with them. To add more information objects, select **Information objects** and type information objects, such as `Email`.
**Note:** To use a predefined CMDB query for entity scoping, GRC administrators must assign the **GRC Scoping** tag to the selected CMDB query.

As a sn\_grc.admin user, navigate to **Policy and Compliance &gt; Administration &gt; GRC Properties** or navigate to **Risk Administration &gt; GRC Properties** in an instance, set the **Enable entity scoping for CMDB query** property as **Yes** and select **Save**.


</td></tr><tr><td class="sub-head" colspan="2">

**Assignment**

</td></tr><tr><td>

Entity class

</td><td>

Entity class to be associated with the entity type. You can now assign an entity class to an entity filter under entity type. When a new entity gets created using an entity filter, an entity class gets assigned to it automatically.

</td></tr><tr><td>

Default owner

</td><td>

User to be specified as owner for entities created from this filter when no source field is configured.

</td></tr><tr><td>

Derive owner from source field

</td><td>

Option to use a field on the source record as the entity owner instead of the default owner.

</td></tr><tr><td>

Source field for owner

</td><td>

Source record field used to derive the entity owner.

</td></tr><tr><td>

Auto update owner and class

</td><td>

Automatically update the entity owner and class when the source record changes or the entity moves between filters. When you select this option, the **Preferred for owner and class derivation** option is displayed.

</td></tr><tr><td>

Preferred for owner and class derivation

</td><td>

Option that gives this filter priority for deriving the entity owner and class when multiple filters apply to the same entity. If you select this option on more than one filter, the order in which the filters were created determines which filter applies. This option is displayed only when **Auto update owner and class** is selected.

</td></tr><tr><td>

Empty owner

</td><td>

Action to take when the source field returns no owner. Select **Use Default** to assign the default owner. Select **Do Not Create** to skip creating the entity.

</td></tr><tr><td>

Attachments

</td><td>

Attachments associated with the entity that are displayed in the side panel.

</td></tr></tbody>
</table>**Parent Topic:**[Create an entity filter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/create-new-entity-filter-ws.md)

**Related topics**  


[Create an entity filter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/create-new-entity-filter-ws.md)

[Create an entity filter in the Core UI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/create-entity-filter-in-classic-user-interface.md)

[Configure automatic updates for entity owner and class](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/configure-automatic-updates-for-entity-owner-and-entity-class.md)

