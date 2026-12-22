---
title: Using Knowledge Graph Designer
description: Use Knowledge Graph Designer to create customized Knowledge Graph schema that consist of nodes and edges.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/knowledge-graph/using-knowledge-graph-designer.html
release: australia
product: Knowledge Graph
classification: knowledge-graph
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Knowledge Graph, Enable AI experiences]
---

# Using Knowledge Graph Designer

Use Knowledge Graph Designer to create customized Knowledge Graph schema that consist of nodes and edges.

Knowledge Graph schema are the customized Knowledge graphs that consist of nodes and edges.

Like tables, nodes also denote and store details about entities such as user, location, department. You can add nodes to the Knowledge Graph schema so that the system can reach out to all the relevant tables to fetch the data. You can also edit node properties such as data source, start node, end node, and connected nodes.

Knowledge Graph enables you to select the node columns that can be queried.

The relationship or connections between these nodes are referred to as edges. You can select and edit the connecting edges and available edges for each node.

With Knowledge Graph Designer, you can create, edit, duplicate, or delete a Knowledge Graph schema.

Apart from ServiceNow tables, you can also create Knowledge Graph schema using WorkFlow Data Fabric tables to retrieve data from different systems in real time without moving it.

There’s an option to test a Knowledge Graph schema by generating and running a query.

## View Knowledge Graph schema

By default, ServiceNow published Knowledge Graph schema is available with the product. View the prebuilt schema provided by ServiceNow, or the schema created by your organization admin. There are currently two prebuilt schema available that are read-only but can be cloned and edited:

1.  User profile schema \(User graph\)
2.  Employee schema \(NLQ user graph\)

