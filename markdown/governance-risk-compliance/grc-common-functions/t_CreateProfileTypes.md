---
title: Generate risks and controls from entity types
description: Create and edit entity types and map them to existing ServiceNow tables for which you must track compliance \(applications, departments, regions, processes, systems, etc.\). Entities are assigned to control objectives and risk statements, which generate controls and risks for every entity type.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/t\_CreateProfileTypes.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 3
breadcrumb: [Entity scoping, Entities, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Generate risks and controls from entity types

Create and edit entity types and map them to existing ServiceNow® tables for which you must track compliance \(applications, departments, regions, processes, systems, etc.\). Entities are assigned to control objectives and risk statements, which generate controls and risks for every entity type.

## Before you begin

Role required:

-   sn\_compliance.admin or sn\_compliance.manager
-   sn\_risk.admin or sn\_risk.manager
-   sn\_audit.admin or sn\_audit.manager

## About this task

An entity type provides you a method to group entities together. An entity type can be explained in the following example:

Assume that you want to generate a risk of earthquake for all the data centers in a particular region. You could simply create an entity type called "Data Center" and associate all the entities of that region to the risk of earthquake based on the risk statement.

When you link an entity type to a control objective, the system creates the controls in the background. The **Item generation action queue processor** scheduled job processes the request and creates a control for each entity that matches the entity type.

For more information, see [Using the item generation process to generate controls and risks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/item-generation-process.md).

## Procedure

1.  Navigate to one of the following locations.

    -   **All** &gt; **Policy and Compliance** &gt; **Scoping** &gt; **Entity Types**.
    -   **All** &gt; **Risk** &gt; **Scoping** &gt; **Entity Types**.
    -   **All** &gt; **Audit** &gt; **Scoping** &gt; **Entity Types**.
2.  Create, edit, or delete and entity type.

<table id="choicetable_wn5_ds3_4w"><tbody><tr><td id="d363730e178">

**To create a new entity type**

</td><td>

1.  Select **New**.
2.  Fill in the forms on the field.

For field descriptions, see [Create an entity type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/create-new-entity-type-ws.md).

3.  Select **Submit**


</td></tr><tr><td id="d363730e213">

**To edit an entity type**

</td><td>

1.  Open the desired entity type and edit it.
2.  Select **Update**.


</td></tr><tr><td id="d363730e234">

**To delete an entity type**

</td><td>

Open the entity type from the list and select **Delete**.The item generation process executes these actions in the background. With the legacy implementation of the item generation process \(v1\), the entity type that was marked for deletion would get deleted instantly.

With the implementation of the item generation process \(v2\), an entity type marked for deletion is not deleted instantly by the item generation process. It is only deleted when the nightly scheduled job runs.

</td></tr></tbody>
</table>3.  Once the entity type is saved, navigate to the **Entity Filters** tab.

4.  Add or update an entity filter.

    For steps, see [Create an entity filter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/create-new-entity-filter-ws.md).

5.  In the **Entity type**, select **Update entities from filters**.

    The update runs the active entity filters that you changed. It adds the entities that match the filters and removes entities that no longer match. It doesn't remove entities that you created manually.

    **Note:** **Update entities from filters** is displayed only when the entity type has entity filter changes that the system hasn't applied yet.

6.  To generate controls and risks for these entities, associate control objectives or risk statements with the entity type.

    -   To generate controls, in the **Control Objectives** tab, select **Add** and add the control objectives that apply.
    -   To generate risks, in the **Risk Statements** tab, select **Add** and add the risk statements that apply.
    A scheduled job generates the controls and risks in the background for each entity in the entity type. The generated controls and risks are displayed in the **Downstream controls** and **Downstream risks** related lists of the entity. For more information, see [Using the item generation process to generate controls and risks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/item-generation-process.md).


**Parent Topic:**[Entity scoping in GRC](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/c_Scoping.md)

