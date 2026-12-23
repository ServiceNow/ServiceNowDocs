---
title: Lookup utility
description: Use the Lookup utility in a Virtual Agent topic to return a ServiceNow record query.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/conversational-interfaces/virtual-agent/va-lookup.html
release: zurich
product: Virtual Agent
classification: virtual-agent
topic_type: reference
last_updated: "2026-10-24"
reading_time_minutes: 1
breadcrumb: [Assistant Designer Asset library utilities, Assistant Designer Asset library interface reference, Virtual Agent reference, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Lookup utility

Use the Lookup utility in a Virtual Agent topic to return a ServiceNow record query.

## Lookup utility properties

<table id="table_nff_y1b_3db"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Node name

</td><td>

The name that identifies this Lookup utility node in the topic flow.

</td></tr><tr><td>

Variable name

</td><td>

The variable that stores the record returned by the script. The variable name is automatically created from the **Node name** property.

</td></tr><tr><td>

Table

</td><td>

The table used for the query.

</td></tr><tr><td>

Filter this table by using

</td><td>

The query to retrieve the record. Use the condition builder or a script to specify a query condition.

</td></tr><tr><td class="sub-head" colspan="2">

Advanced

</td></tr><tr><td class="sub-head" colspan="2">

Hide this node

</td></tr><tr><td>

Conditionally show this node if

</td><td>

No-code condition statement or low-code script that specifies a condition for presenting this node in the conversation. The condition must evaluate to true.

</td></tr></tbody>
</table>## Example Lookup utility

\[Omitted image "LookupExample.png"\] Alt text: Lookup utility properties include a node name, the table to query, and conditions to filter the results of the lookup.

## Example Lookup script

```
(function execute(table) {

       var gr = new GlideRecord(table);
       gr.addEncodedQuery('active=true');
       gr.setLimit(1);
       gr.query();
       if(gr.next()) {
          return gr;
    }
})(table)

```

In this example, a table is queried for the first active record. The table to be queried is defined in the **Table** property found in the lookup utility control. The `setLimit()` method limits the query so that only a single record is returned from the database. If a record is found, it is returned. For more information on GlideRecord queries, see [Querying tables in script](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/api-reference/scripts/c_UsingGlideRecordToQueryTables.md).

The Lookup utility stores the record it finds in the variable named in the **Variable name** property.

**Parent Topic:**[Assistant Designer Asset library utilities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/va-utilities.md)

