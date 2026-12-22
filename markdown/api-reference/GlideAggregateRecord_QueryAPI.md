---
title: GlideAggregateRecord\_Query API
description: Returns aggregate values for records in a specified table, optionally grouped by one or more fields.Returns aggregate values, such as count or average, for records in a specified table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/api-reference/GlideAggregateRecord\_QueryAPI.html
release: australia
product: API Reference
classification: api-reference
topic_type: concept
last_updated: "2026-11-30"
reading_time_minutes: 6
breadcrumb: [GraphQL API reference, API reference, API implementation and reference]
---

# GlideAggregateRecord\_Query API

Returns aggregate values for records in a specified table, optionally grouped by one or more fields.

**Note:** This API replaces the deprecated GlideAggregate\_Query API.

\[Omitted image "acl\_agg\_api.png"\] Alt text: ACL flow chart

When the system property **glide.rest.service.stats.row.level.acl.enabled** is `true`, table read ACL is checked on the grouped fields of the aggregate operation.

**Parent Topic:**[GraphQL API reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/api-graphql.md)

## GlideAggregateRecord\_Query - GraphQL query

Returns aggregate values, such as count or average, for records in a specified table.

Use the required `tableName` argument to specify the table. Optionally filter the records, group them by one or more fields, specify the order, and paginate the groups. The following aggregate functions are supported:

-   avg
-   count
-   countDistinct
-   max
-   min
-   sum

Use GlideAggregateRecord\_Query arguments to define the aggregate query. Use fields to select which data to return. Only the fields specified in the query are included in the response.

<table id="table_gar_args" class="parameters"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

aggregateOptions

</td><td>

Option that changes how the aggregate query is run.The only supported value is `choiceType`. Use it when grouping by a choice field whose choice list differs between a parent table and its child tables, such as `state` on the Task table and the Incident table. With `choiceType`, results are grouped by both the choice value and the table class that it belongs to, so that choices that share a value but have different labels are returned as separate groups.

Default: The query runs as a standard aggregate query.

Data type: String

</td></tr><tr><td>

category

</td><td>

Name of the read replica category to use for the query. When specified, the query is routed to the database pool that is mapped to this category, which offloads the aggregate query from the primary database.To use this parameter, read replica support must be enabled on the instance and the category must be configured.

Default: Uses the default database routing.

Data type: String

</td></tr><tr><td>

groupBy

</td><td>

Names of the fields to group the aggregate results by. For example, `["state"]`.Data type: Array of Strings

</td></tr><tr><td>

groupPagination

</td><td>

Pagination settings for the aggregated data.Data type: Object

```
groupPagination: { limit: Number, offset: Number }
```

</td></tr><tr><td>

groupPagination.limit

</td><td>

Maximum number of groups to return. For queries that exceed this number of groups, use the **offset** parameter to paginate retrieval.Data type: Number

</td></tr><tr><td>

groupPagination.offset

</td><td>

Starting index at which to begin retrieving groups. Use this value to paginate retrieval.Data type: Number

</td></tr><tr><td>

having

</td><td>

Additional encoded query string that enables you to filter the data based on an aggregate operation. The value for this parameter must follow the syntax `aggregate^field^operator^value`, such as `count^priority^>^3` to obtain the number of records within the query results with a priority greater than 3. You can specify multiple queries by separating each with a comma, such `ascount^state^=^1,avg^priority^>^3`.Data type: String

</td></tr><tr><td>

orderBy

</td><td>

List of values by which to order grouped results. You can specify an order using a field or an aggregate. For example, if you specify `sysparm_order_by=AVG^state`, groups of results with lower average state values are returned first. You can also order by COUNT to arrange groups of records by the number of records in each group.When you specify an order, groups are ordered in ascending order by default. Use `^DESC` to sort in descending order, such as `sysparm_order_by=state^DESC`.

Data type: String

</td></tr><tr><td>

queryConditions

</td><td>

[Encoded query string](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-user-interface/c_EncodedQueryStrings.md) that filters the records to aggregate. For example, `active=true`.Data type: String

</td></tr><tr><td>

tableName

</td><td>

Required. Name of the table that contains the records to aggregate.Data type: String

</td></tr></tbody>
</table><table id="table_gar_aggregates" class="parameters"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

aggregates

</td><td>

Specifies the type of aggregation to include for the groups.Data type: Object

```
aggregates {
   avg  
   count
   countDistinct
   groupBy{}
   max
   min
   sum
}
```

</td></tr><tr><td>

aggregates.avg\(field\)

</td><td>

Average value for the specified field in the group. The `field` argument is required.Data type: Number

</td></tr><tr><td>

aggregates.count

</td><td>

Number of records in the group.Data type: Number

</td></tr><tr><td>

aggregates.countDistinct\(field\)

</td><td>

Number of distinct values for the specified field in the group. The `field` argument is required.Data type: Number

</td></tr><tr><td>

aggregates.groupBy

</td><td>

Details about the group.Data type: Object

```
groupBy {
   aggregateQuery
   displayValue
   field
   groupChoiceTable
   value
}
```

</td></tr><tr><td>

aggregates.groupBy.aggregateQuery

</td><td>

Only applies to queries where **aggregateOptions** is `choiceType`. Encoded query string that returns the records in this group. For example, `"state=102"`. Used to distinguish choices that share a value but belong to different tables.Data type: String

</td></tr><tr><td>

aggregates.groupBy.displayValue

</td><td>

Display value of the field that the results are grouped by.Data type: String

</td></tr><tr><td>

aggregates.groupBy.field

</td><td>

Name of the field that the results are grouped by.Data type: String

</td></tr><tr><td>

aggregates.groupBy.groupChoiceTable

</td><td>

Only applies to queries where **aggregateOptions** is `choiceType`. Name of the table whose choice list supplies the display value for this group. For example, `Incident`. Used to distinguish choices that share a value but belong to different tables. Data type: String

</td></tr><tr><td>

aggregates.groupBy.value

</td><td>

Value of the field that the results are grouped by.Data type: String

</td></tr><tr><td>

aggregates.max\(field\)

</td><td>

Maximum value for the specified field in the group. The `field` argument is required.Data type: Number

</td></tr><tr><td>

aggregates.min\(field\)

</td><td>

Minimum value for the specified field in the group. The `field` argument is required.Data type: Number

</td></tr><tr><td>

aggregates.sum\(field\)

</td><td>

Sum of the values for the specified field in the group. The `field` argument is required.Data type: Number

</td></tr><tr><td>

groupColumnLabel

</td><td>

Display value of the field that the results are grouped by.Data type: String

</td></tr><tr><td>

isChoiceAggregate

</td><td>

Flag that indicates whether the query used options for handling aggregation on choice fields.-   true: The results are grouped by both choice value and table class. Set when **aggregateOptions** is `choiceType`.
-   false: A standard aggregate query was run.

Data type: Boolean

</td></tr><tr><td>

totalCount

</td><td>

Total number of records in the result.Data type: Number

</td></tr><tr><td>

totalGroupsCount

</td><td>

Total number of groups in the result.Data type: Number

</td></tr></tbody>
</table><table id="table_gar_response" class="returns"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

GlideAggregateRecord\_Query

</td><td>

Object containing the query result. Only the fields specified in the query are included in the result.Data type: Object

</td></tr><tr><td>

GlideAggregateRecord\_Query.aggregates

</td><td>

Array of aggregate result objects, with one object per data group. Only the aggregate fields specified in the query are included.Data type: Array of objects

</td></tr><tr><td>

GlideAggregateRecord\_Query.groupColumnLabel

</td><td>

Display value of the field that the results are grouped by.Data type: String

</td></tr><tr><td>

GlideAggregateRecord\_Query.isChoiceAggregate

</td><td>

Flag that indicates whether the query used options for handling aggregation on choice fields.-   true: The results are grouped by both choice value and table class. Set when **aggregateOptions** is `choiceType`.
-   false: A standard aggregate query was run.

Data type: Boolean

</td></tr><tr><td>

GlideAggregateRecord\_Query.totalCount

</td><td>

Total number of records in the result.Data type: Number

</td></tr><tr><td>

GlideAggregateRecord\_Query.totalGroupsCount

</td><td>

Total number of groups in the result.Data type: Number

</td></tr></tbody>
</table>The response is wrapped in a top-level **data** key.

### GraphQL query

Counts the number of active records in each state in the Problem table, with a group limit of 5.

```
query {
  GlideAggregateRecord_Query(
    tableName: "problem"
    queryConditions: "active=true"
    groupBy: ["state"]
    orderBy: "state"
    groupPagination: { limit: 5, offset: 0 }
  ) {
    aggregates {
      count
      groupBy {
        field
        value
        displayValue
      }
    }
    groupColumnLabel
    totalCount
  }
}
```

Result:

```
{
  "data": {
    "GlideAggregateRecord_Query": {
      "aggregates": [
        {
          "count": 4,
          "groupBy": [
            {
              "field": "state",
              "value": "101",
              "displayValue": "New"
            }
          ]
        },
        {
          "count": 6,
          "groupBy": [
            {
              "field": "state",
              "value": "102",
              "displayValue": "Assess"
            }
          ]
        },
        {
          "count": 2,
          "groupBy": [
            {
              "field": "state",
              "value": "103",
              "displayValue": "Root Cause Analysis"
            }
          ]
        }
      ],
      "groupColumnLabel": "State",
      "totalCount": 15
    }
  }
}
```

### GraphQL query

Counts the number of active records in each state in the Problem table, with a group limit of 3 and using options for handling aggregation on choice fields.

```
query {
  GlideAggregateRecord_Query(
    tableName: "problem"
    queryConditions: "active=true"
    groupBy: ["state"]
    orderBy: "state"
    aggregateOptions:"choiceType"
    groupPagination: {
      limit: 3
      offset:0
    }
  ) {
    aggregates {
      count
      groupBy {
        field
        value
        displayValue
        aggregateQuery
        groupChoiceTable
      }
    }
    groupColumnLabel
    isChoiceAggregate
    totalCount
  }
}
```

Result:

```
{
  "data": {
    "GlideAggregateRecord_Query": {
      "aggregates": [
        {
          "count": 4,
          "groupBy": [
            {
              "field": "state",
              "value": "101",
              "displayValue": "New",
              "aggregateQuery": "state=101",
              "groupChoiceTable": "problem"
            }
          ]
        },
        {
          "count": 6,
          "groupBy": [
            {
              "field": "state",
              "value": "102",
              "displayValue": "Assess",
              "aggregateQuery": "state=102",
              "groupChoiceTable": "problem"
            }
          ]
        },
        {
          "count": 2,
          "groupBy": [
            {
              "field": "state",
              "value": "103",
              "displayValue": "Root Cause Analysis",
              "aggregateQuery": "state=103",
              "groupChoiceTable": "problem"
            }
          ]
        }
      ],
      "groupColumnLabel": "State",
      "isChoiceAggregate": true,
      "totalCount": 15
    }
  }
}
```

