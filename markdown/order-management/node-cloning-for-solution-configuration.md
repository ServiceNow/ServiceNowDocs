---
title: Node cloning for solution configuration
description: Node cloning lets you duplicate an existing solution configuration node, producing an independent copy that you can modify without affecting the source node.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/node-cloning-for-solution-configuration.html
release: brazil
topic_type: concept
last_updated: "2026-12-05"
reading_time_minutes: 2
keywords: [node cloning, clone configuration, child configuration, node hierarchy, sidebar options, copy configuration, recursive cloning]
breadcrumb: [Using solutions: the buyer workflow, Using ServiceNow CPQ, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Node cloning for solution configuration

Node cloning lets you duplicate an existing solution configuration node, producing an independent copy that you can modify without affecting the source node.

In solution configuration, a node represents an individual child configuration within your solution. Each node holds its own configuration values and can have nested child configurations beneath it.

When you need a new node that resembles an existing one, cloning that node is faster and less error-prone than building a new one from scratch. The cloned node starts as an exact copy of the source, then diverges as you edit it.

Cloning is available from the solution configuration navigation sidebar. You can clone any node in the set that is in a valid state. Nodes in an invalid state can't be cloned.

When you clone a node, the following are copied to the new node:

-   All field values, including set-based fields, boolean fields, number fields, picklists, product fields, and text fields.
-   Child configurations associated with the source node, preserving their structure and field values.
-   Nested child configurations, so that the full hierarchy of the source node is reproduced in the clone.

The cloned node is independent of the source. Changes you make to the clone don't affect the source node, and changes to the source do not affect the clone.

## Solution navigation sidebar controls and operations

Depending on your solution design, buyers may see various controls in the sidebar to manage configuration nodes. The table below summarizes each control, where it appears, and its scope:

|Control|Applies to|Scope|
|:------|:---------|:----|
|Add|All solutions|Creates a new blank configuration node.|
|Clone|Set-based configurations|Duplicates an existing configuration node and all its child configurations. The clone is independent of the source.|
|Delete|All solutions|Removes a configuration node from the solution.|
|Copy \(set repeater\)|Set-based configurations|Copies a set row within a configuration. Available on the set element itself, not in the sidebar.|
|Remove \(set repeater\)|Set-based configurations|Removes a set row. Available on the set element itself, not in the sidebar.|

**Important:** The set repeater controls \(Copy Row, Remove Row\) are distinct from sidebar node management controls. They appear on the set element itself in the UI and manage individual rows within a set, not entire configuration nodes. Clone and Add are sidebar operations that manage independent child configurations.

## Node hierarchy and recursive cloning

A cloned node can itself be the parent of child and grandchild configurations. When you clone a parent node, the full hierarchy beneath it is reproduced in the new node. This means you don't need to rebuild nested configurations manually after cloning. Solution configuration supports cloning hierarchies up to four levels deep.

**Parent Topic:**[Using solutions: the buyer workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/solution-configuration-using.md)

**Related topics**  


[Using solutions: the buyer workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/solution-configuration-using.md)

[Understand Solution navigation and layout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/solution-navigation-layout.md)

