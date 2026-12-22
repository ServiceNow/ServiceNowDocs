---
title: Relate entities to each other
description: Create relationships between entities to understand how controls and risks affect each other and how they affect the enterprise.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/relate-profiles-to-each-other.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 1
breadcrumb: [Entity scoping, Entities, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Relate entities to each other

Create relationships between entities to understand how controls and risks affect each other and how they affect the enterprise.

## Before you begin

Role required:

-   sn\_compliance.admin or sn\_compliance.manager
-   sn\_risk.admin or sn\_risk.manager
-   sn\_audit.admin or sn\_audit.manager

## About this task

A relationship between two entities is a single record that both entities share. When you add an upstream or downstream entity, the current entity automatically appears in the **Downstream entities** or **Upstream entities** related list of the related entity.

## Procedure

1.  To open the list of entities in Core UI, use any of these navigation paths.

    -   **Policy and Compliance** &gt; **Scoping** &gt; **All Entities**.
    -   **Risk** &gt; **Scoping** &gt; **All Entities**.
    -   **Audit** &gt; **Scoping** &gt; **All Entities**.
2.  Open the entity record from the list.

3.  Perform one of the following actions.

<table id="choicetable_cyx_ljg_lw"><tbody><tr><td id="d400663e157">

**To specify that the current entity is downstream of another entity**

</td><td>

1.  In the **Upstream entities** tab, select **Add**.
2.  In the Entity hierarchy dialog, select the desired entities upstream of the current entity.
3.  Select **Create Relationship**.


</td></tr><tr><td id="d400663e193">

**To specify that the current entity is upstream of another entity**

</td><td>

1.  In the **Downstream entities** tab, select **Add**.
2.  In the Entity hierarchy dialog, select the desired entities downstream of the current entity.
3.  Select **Create Relationship**.


</td></tr></tbody>
</table>
## Result

The entities displayed on the **Upstream entities** or **Downstream entities** tabs are limited based on the current entity's class and the tier it belongs to.

**Note:** If there are no eligible entities which can be related to the current entity, then the **Add** button is not displayed on the **Upstream entities** or **Downstream entities** related lists.

**Parent Topic:**[Entity scoping in GRC](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/c_Scoping.md)

