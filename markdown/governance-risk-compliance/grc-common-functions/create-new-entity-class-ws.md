---
title: Create an entity class
description: Create an entity class that is associated with an entity. Entity classes are used to add a conceptual information about the entity and classify the entities. They represent a collection of entities that have the same attributes such as Department, Business Unit, or Business Service. You can gather data about the entities based on the entity class.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/create-new-entity-class-ws.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 2
breadcrumb: [Entity classes, Entities, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create an entity class

Create an entity class that is associated with an entity. Entity classes are used to add a conceptual information about the entity and classify the entities. They represent a collection of entities that have the same attributes such as Department, Business Unit, or Business Service. You can gather data about the entities based on the entity class.

## Before you begin

Role required: sn\_grc.manager or sn\_grc.library\_manager

## About this task

Entity classes are used to classify and tag your entities. After tagging the entities, you can gather data about the entities based on the entity classes.

## Procedure

1.  Navigate to the desired workspace.

2.  In the List view, select **Entity classes**.

3.  To create a entity class, select **New**.

4.  In the **Details** tab, fill in the fields.

    For detailed description of the fields, see [Create Entity Class form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/create-entity-class-ws.md).

5.  Select **Save**.

    After saving, the new entity class is displayed in the Entity classes list in the List view. When you select the new entity class, the following additional related lists are displayed:

    -   Entities
    -   Child classes
6.  Navigate to the Entities related list and fill in the fields under the Entity class section.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the entity.|
    |Owned by|Owner of the entity.|
    |Compliance Score percentage|Compliance score percentage for the entity.|

7.  Navigate to the Child classes related list and fill in the fields under the Entity class section.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the entity class.|
    |Tier|Tier for the new entity class.|
    |Is root|Condition to check if the new entity class is root. Options are True or False.|

8.  To save the entity class, select **Save**.


-   **[Create Entity Class form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/create-entity-class-ws.md)**  
To create an entity class, you must fill in the fields in the Details tab of the Create new entity class form. Refer to the field descriptions to accurately fill in the details.

**Parent Topic:**[Entity classes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/entity-class-in-risk-ws.md)

