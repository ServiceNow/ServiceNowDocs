---
title: Relate entities to form a hierarchy
description: Add upstream and downstream entities to an entity to show how the entities depend on each other and how they affect the enterprise.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/relate-entities-in-workspace.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 1
keywords: [entity hierarchy, upstream entities, downstream entities]
breadcrumb: [Entity scoping, Entities, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Relate entities to form a hierarchy

Add upstream and downstream entities to an entity to show how the entities depend on each other and how they affect the enterprise.

## Before you begin

Roles required: sn\_grc.manager or sn\_grc.library\_manager

## About this task

A relationship between two entities is a single record that both entities share. When you add an upstream or downstream entity, the current entity automatically appears in the **Downstream entities** or **Upstream entities** list of the related entity.

## Procedure

1.  Navigate to **Workspaces** and select your desired workspace.

2.  Select the List icon \[Omitted image "ListsIcon.jpg"\] Alt text:.

3.  In the **Lists** tab, select **Entities**.

4.  Open the desired entity record.

5.  In the **Hierarchy** tab, perform one of the following actions.

<table id="choicetable_relate_ws"><tbody><tr><td id="d125519e128">

**To specify that the current entity is downstream of another entity**

</td><td>

1.  In the **Upstream entities** section, select **Add**.
2.  In the Entities dialog, select the entities that are upstream of the current entity.
3.  Select **Add**.


</td></tr><tr><td id="d125519e158">

**To specify that the current entity is upstream of another entity**

</td><td>

1.  In the **Downstream entities** section, select **Add**.
2.  In the Entities dialog, select the entities that are downstream of the current entity.
3.  Select **Add**.


</td></tr></tbody>
</table>6.  To list the upstream entities that are directly related to the current entity, select **Show directly related upstream entities**.

7.  To list the downstream entities that are directly related to the current entity, select **Show directly related downstream entities**.

    For example, if Entity A is upstream of Entity B and Entity B is upstream of Entity C, only Entity B is directly related to Entity C.

8.  To list all upstream or downstream entities again, select **Show all upstream entities** or **Show all downstream entities**.


## Result

The relationships are saved immediately, and the lists on the **Hierarchy** tab refresh to show the new entities.

**Parent Topic:**[Entity scoping in GRC](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/c_Scoping.md)

