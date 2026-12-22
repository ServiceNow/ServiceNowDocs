---
title: Create an entity
description: Create an entity for your enterprise. In Governance, Risk, and Compliance, entities can be people, processes, departments, applications, or objects. These entities have controls that are defined to mitigate their exposure, and their audits must be completed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/create-new-entity-ws.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 3
breadcrumb: [Entities in workspace view, Entities, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create an entity

Create an entity for your enterprise. In Governance, Risk, and Compliance, entities can be people, processes, departments, applications, or objects. These entities have controls that are defined to mitigate their exposure, and their audits must be completed.

## Before you begin

Roles required: sn\_grc.manager or sn\_grc.library\_manager

## About this task

An entity is an object for an action. The entities have controls to mitigate their risk exposure. Follow this procedure to create new entities for your organization and view the downstream hierarchy, entity types, policies, and so on, related to the entity.

## Procedure

1.  Navigate to the desired workspace, go to the List view, and select **Entities**.

2.  To create a new entity, select **New**.

3.  Navigate to the **Details** tab and fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Refers to existing record|Option that links the entity to an existing record.|
    |Table|Table that contains the source record that the entity represents. This field is displayed only when **Refers to existing record** is selected.|
    |Applies to record|Source record that the entity represents, from the table that you selected. This field is displayed only when **Refers to existing record** is selected.|
    |Name|Name of the entity. If you select a record in **Applies to record** and leave this field empty, the name is filled in from the source record.|
    |Auto sync entity name|Option that keeps the entity name the same as the name of the source record. This option is displayed and selected automatically after you fill the **Applies to record** field. When this option is selected, the **Name** field is read-only. Each record can have only one entity. If an entity already exists for the record, the system doesn't save the new one.|
    |Active|Option that indicates whether the entity is active.|
    |Owner|Details of the owner of the entity.|
    |Class|Entity class associated with the entity, such as Application or Business Process.|
    |Location|Location record of the entity with details such as address, city, state, and country.|
    |Department|Department that the entity belongs to.|
    |Description|Description of the entity.|
    |**Compliance**|
    |Attestation frequency|Option for attestation frequency such as daily or weekly.|
    |**Settings**|
    |Functional domain|Functional domains that the entity belongs to. The domains determine which workspaces display the entity and its related records.|

4.  Under the Compliance section, add the attestation frequency such as **Weekly** or **Annually**.

5.  View attachments for the entity in the side panel.

6.  To save the entity, select **Save**.

    **Note:** When you create a new entity, only the **Details** tab is displayed. After the new entity is created, the **Overview** tab, **Details** tab, and other related lists are displayed.

    After saving the entity, a new entity form is displayed with the Details tab, Hierarchy tab, and the following related lists:

    -   Entity types
    -   Downstream risks
    -   Downstream controls
    -   Downstream engagements
    -   Downstream issues
    -   Downstream tasks
    -   Policy exceptions
    -   Privacy assessments
    -   CRI Tiering assessments
    -   CRI assessments
    For information on the fields in these related lists, see [An entity in the workspace view](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/entities-in-risk-ws.md).

7.  View the highlighted details side-panel for information such as the downstream hierarchy, entity types, and policies related to the entity.

8.  To save the updates to the entity, select **Save**.


**Parent Topic:**[An entity in the workspace view](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/entities-in-risk-ws.md)

