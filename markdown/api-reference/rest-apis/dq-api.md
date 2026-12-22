---
title: Data Quality API
description: The Data Quality Scripted REST API lets data quality tools send their results to ServiceNow Data Catalog. Use it to publish check results, health badges, and check deletions for catalog resources such as databases, tables, and columns.Returns the log entries for a batch of data quality items, so that you can find out why items in the batch failed.Queues a batch of data quality health badges for asynchronous processing, to set the overall quality rating of resources in ServiceNow Data Catalog.Queues a batch of check deletions for asynchronous processing, to remove checks and their results from ServiceNow Data Catalog.Queues a batch of data quality check runs for asynchronous processing, to publish their results to ServiceNow Data Catalog.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/api-reference/rest-apis/dq-api.html
release: brazil
product: REST APIs
classification: rest-apis
topic_type: concept
last_updated: "2026-12-08"
reading_time_minutes: 38
keywords: [data quality, Data Catalog, Workflow Data Fabric, health badge, data quality check]
breadcrumb: [REST API reference, API reference, API implementation and reference]
---

# Data Quality API

The Data Quality Scripted REST API lets data quality tools send their results to ServiceNow Data Catalog. Use it to publish check results, health badges, and check deletions for catalog resources such as databases, tables, and columns.

ServiceNow Data Catalog, a module of Workflow Data Fabric, can show the results of data quality checks that run in other tools. The Data Quality API is vendor-agnostic: any tool that can call a REST endpoint can send its results to the catalog. ServiceNow doesn't run the checks itself.

Data Catalog shows the data that it receives as health badges, check counts, rule failure details, and a Data Quality tab on the resource page. It also carries health indicators into lineage. Data that tools send is read-only in the catalog.

Use the API to:

-   Show the results of checks that run in tools such as Snowflake, Databricks, dbt, and Monte Carlo on the catalog asset that each check covers, so that data consumers can judge how far to trust the data.
-   Publish an overall quality rating of High, Medium, or Low for a resource as a health badge.
-   Remove a check from the catalog when it's retired in the source tool, so that its results no longer appear.
-   Send results for resources that aren't in the catalog yet. The API holds them and applies them when the resource is added.

The API provides the following endpoints:

-   [Data Quality - POST /catalog/data-quality/badges](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md): Adds health badges.
-   [Data Quality - POST /catalog/data-quality/checks/delete](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md): Deletes checks.
-   [Data Quality - POST /catalog/data-quality/checks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md): Adds check runs.
-   [Data Quality - GET /catalog/data-quality/logs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md): Returns the log entries for a batch, to find out why items failed.

The endpoints don't need to be called in a particular order. Deleting a check only affects checks that were added earlier with the Add check runs endpoint, matched on source and check ID.

## Access and setup

This API is provided in the sn\_dcg\_app scope and requires the ServiceNow Data Catalog application \(sn\_dcg\_app\). It isn't available by default.

Callers need the dq\_api\_public role. A REST endpoint ACL checks the role before the request runs. Admin override is turned off on these ACLs, so users with the admin role also need the dq\_api\_public role.

No other setup is needed. Queued items are processed by the DCG Core - DQ process Check Queue scheduled job, which is active by default.

## Asynchronous processing

Each endpoint accepts a batch of 1 through 100 items. The API validates every item on its own, queues the valid ones, and returns status code 202 with the number of items queued and rejected. A 202 response means that items were queued, not that they were applied.

The DCG Core - DQ process Check Queue scheduled job processes the queue about every 2 minutes, so results don't appear in Data Catalog immediately. Each run works for up to 100 seconds, so a large batch can take several runs.

An item that doesn't match the request format isn't queued. It's counted in the **failed** value of the response, and the reason is logged. An item can also fail later, during processing, for example when a delete finds no matching check. In either case, to find out why, pass the **requestId** value from the response to [Data Quality - GET /catalog/data-quality/logs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md).

## Resources that aren't in the catalog yet

When an item refers to a database, table, or column that isn't in the catalog yet, the API holds the item and applies it when the resource is added. A scheduled job retries held items about every 5 hours. Items are kept for 7 days by default, so results for a resource that's added after that are dropped.

To change how long held items and log entries are kept, set the sn\_dcg\_app.dq.purge\_retention\_days system property to a number of days from 1 through 90. A missing or invalid value uses the default of 7 days. A daily scheduled job deletes held items and log entries that are older than this period.

## Rate limits

Each endpoint is limited to 100 requests per hour, shared by all users. A request over the limit returns status code 429. To enforce the limit, the Rate Limit for REST API plugin \(com.glide.rest.rate\_limit\) must be active.

## Response format

The platform wraps every response body from the API in a **result** object, including error responses from the API. Errors that the platform returns before a request reaches the API, such as a missing role or an exceeded rate limit, use the standard ServiceNow error format instead.

**Parent Topic:**[REST API reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/api-rest.md)

## Data Quality - GET /catalog/data-quality/logs

Returns the log entries for a batch of data quality items, so that you can find out why items in the batch failed.

Call this endpoint with the request ID that the [Data Quality - POST /catalog/data-quality/checks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md), [Data Quality - POST /catalog/data-quality/checks/delete](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md), or [Data Quality - POST /catalog/data-quality/badges](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md) endpoint returned for a batch. Each log entry describes one item that failed. Entries are returned newest first.

Log entries are created only for failures. An item can fail when the batch is received, because it doesn't match the request format, or later, during processing. For example, a delete for a check that doesn't exist is counted as queued in the 202 response, and the failure appears in the log about 2 minutes later, when the queue is processed.

A batch in which every item succeeded has no log entries, so this endpoint returns status code 404 for its request ID.

A daily scheduled job deletes log entries after 7 days by default. To change the period, set the sn\_dcg\_app.dq.purge\_retention\_days system property to a number of days from 1 through 90. A missing or invalid value uses the default of 7 days.

### URL format

Versioned URL: `/api/sn_dcg_app/{api_version}/catalog/data-quality/logs`

### Supported request parameters

<table class="rest_api_path_parameters"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

api\_version

</td><td>

Version of the endpoint to access. The only version is `v1`.This API has no default version, so always include the version in the URL. A URL without the version returns status code 400 with the message `Requested URI does not represent any resource`.

Data type: String

</td></tr></tbody>
</table><table class="rest_api_query_parameters"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

requestId

</td><td>

Required. Unique identifier of the batch, as returned in **result.requestId** by the Add check runs, Delete checks, or Add badges endpoint.Data type: String

</td></tr></tbody>
</table>|Name|Description|
|----|-----------|
|None| |

### Headers

The following request and response headers apply to this HTTP action only, or apply to this action in a distinct way. For a list of general headers used in the REST API, see [Supported REST API headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Header|Description|
|------|-----------|
|Accept|Data format of the response body. Only supports **application/json**.|
|Authorization|Credentials of the calling user, who must have the dq\_api\_public role. Supports basic authentication and OAuth.|

|Header|Description|
|------|-----------|
|Content-Type|Data format of the response body. Only supports **application/json**.|
|Retry-After|Number of seconds to wait before you send another request. Returned with status code 429 only.|
|X-RateLimit-Limit|Maximum number of requests allowed for the endpoint per hour.|
|X-RateLimit-Reset|Time at which the rate limit resets, in Unix time.|
|X-RateLimit-Rule|Sys\_id of the rate limit rule that applies to the endpoint. Each endpoint has its own rule.|

### Status codes

The following status codes apply to this HTTP action. For a list of possible status codes used in the REST API, see [REST API HTTP response codes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

<table><thead><tr><th>

Status code

</th><th>

Description

</th></tr></thead><tbody><tr><td>

200

</td><td id="entry-200-status-code">

Successful. The request was successfully processed.

</td></tr><tr><td>

400

</td><td>

Bad Request. The **requestId** query parameter is missing. The response body contains a `ValidationError` with the validation issues in **result.error.issues**.

</td></tr><tr><td>

401

</td><td id="entry-401-status-code">

Unauthorized. The user credentials are incorrect or have not been passed.

</td></tr><tr><td>

403

</td><td>

Forbidden. The calling user doesn't have the dq\_api\_public role.The platform returns this response before the request reaches the API, so the response body uses the standard ServiceNow error format instead of the **result** object:

`{"error": {"message": "User Not Authorized", "detail": "Failed API level ACL Validation"}, "status": "failure"}`

</td></tr><tr><td>

404

</td><td>

Not found. No log entries exist for the request ID. The response body contains an `ApiError`.This response is expected in these cases:

-   Every item in the batch succeeded, so no log entries were created. This case isn't an error.
-   The request ID is wrong.
-   The log entries for the batch were deleted because they were older than the retention period, which is 7 days by default.

</td></tr><tr><td>

429

</td><td>

Too Many Requests. The endpoint exceeded its rate limit of 100 requests per hour. The limit applies to all users together and resets at the start of each hour.Wait for the number of seconds in the Retry-After response header before you retry. The response body uses the standard ServiceNow error format:

`{"error": {"message": "Rate limit exceeded", "detail": "Rate limit of 100 requests per hour for Data Quality API exceeded"}, "status": "failure"}`

</td></tr><tr><td>

500

</td><td>

Internal server error. An unexpected error occurred before the batch was queued. The response body contains an `ApiError` with the error message in **result.error.details**.

</td></tr></tbody>
</table>### Response body parameters \(JSON\)

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

result

</td><td>

Object that the platform places around the response body. Error responses from the API are wrapped in the same object. Errors that the platform returns, with status codes 401, 403, and 429, use the standard ServiceNow error format instead.Data type: Object

```
"result": {
  "count": Number,
  "entries": [Array],
  "error": {Object},
  "_type": "String"
}
```

</td></tr><tr><td>

result.count

</td><td>

Number of log entries returned.Data type: Number \(integer\)

</td></tr><tr><td>

result.entries

</td><td>

List of the log entries for the batch, newest first.Data type: Array of Objects

```
"entries": [
  {
    "auditType": "String",
    "createdBy": "String",
    "createdOn": "String",
    "message": "String",
    "requestId": "String",
    "updatedBy": "String",
    "updatedOn": "String"
  }
]
```

</td></tr><tr><td>

result.entries.auditType

</td><td>

Endpoint that the failed item was sent to.Possible values:

-   `ADD_CHECK_RUNS`: Add check runs.
-   `DELETE_CHECKS`: Delete checks.
-   `ADD_BADGE`: Add badges.

Data type: String

</td></tr><tr><td>

result.entries.createdBy

</td><td>

User or process that created the log entry.Data type: String

</td></tr><tr><td>

result.entries.createdOn

</td><td>

Date and time that the log entry was created, in UTC.Data type: String

Format: yyyy-MM-dd HH:mm:ss

</td></tr><tr><td>

result.entries.message

</td><td>

Reason that the item failed, such as `No check records found to delete`.Data type: String

</td></tr><tr><td>

result.entries.requestId

</td><td>

Unique identifier of the batch that the item was sent in.Data type: String

</td></tr><tr><td>

result.entries.updatedBy

</td><td>

User or process that last updated the log entry.Data type: String

</td></tr><tr><td>

result.entries.updatedOn

</td><td>

Date and time that the log entry was last updated, in UTC.Data type: String

Format: yyyy-MM-dd HH:mm:ss

</td></tr><tr><td>

result.error

</td><td>

Details of the error. Returned for error responses only.Data type: Object

```
"error": {
  "details": "String",
  "issues": [Array],
  "message": "String"
}
```

</td></tr><tr><td>

result.error.details

</td><td>

Description of the error. Returned with an `ApiError` only.Data type: String

</td></tr><tr><td>

result.error.issues

</td><td>

List of the validation problems found. Returned with a `ValidationError` only.Data type: Array of Objects

```
"issues": [
  {
    "code": "String",
    "message": "String",
    "path": [Array]
  }
]
```

Other keys, such as **expected** or **received**, can appear depending on the type of problem.

</td></tr><tr><td>

result.error.issues.code

</td><td>

Type of validation problem, such as `too_small`.Data type: String

</td></tr><tr><td>

result.error.issues.message

</td><td>

Description of the validation problem.Data type: String

</td></tr><tr><td>

result.error.issues.path

</td><td>

Location of the invalid field in the request body.Data type: Array

</td></tr><tr><td>

result.error.message

</td><td>

Short summary of the error.Possible values:

-   `Invalid request`: Returned with a `ValidationError`.
-   `Internal server error`: Returned with an `ApiError`.

Data type: String

</td></tr><tr><td>

result.\_type

</td><td>

Type of error. Returned for error responses only.Possible values:

-   `ValidationError`: Returned with status code 400 when the request doesn't match the expected format.
-   `ApiError`: Returned for other API errors, such as status code 500.

Data type: String

</td></tr></tbody>
</table>### cURL request

The following example returns the log entries for a Delete checks batch in which one delete found no matching check. The delete was counted as queued in the 202 response, and the failure was logged when the queue was processed.

```
curl "https://instance.servicenow.com/api/sn_dcg_app/v1/catalog/data-quality/logs?requestId=9b2c3d4e-5f6a-4b2c-8d3e-4f5a6b7c8d9e" \
--request GET \
--header "Accept: application/json" \
--user 'username':'password'
```

Response body.

```
{
  "result": {
    "entries": [
      {
        "requestId": "9b2c3d4e-5f6a-4b2c-8d3e-4f5a6b7c8d9e",
        "createdOn": "2026-07-24 09:02:10",
        "createdBy": "system",
        "auditType": "DELETE_CHECKS",
        "updatedOn": "2026-07-24 09:02:10",
        "updatedBy": "system",
        "message": "No check records found to delete"
      }
    ],
    "count": 1
  }
}
```

## Data Quality - POST /catalog/data-quality/badges

Queues a batch of data quality health badges for asynchronous processing, to set the overall quality rating of resources in ServiceNow Data Catalog.

A badge is an overall data quality label of High, Medium, or Low for a database, table, or column. Data Catalog shows it as a health indicator on the resource. Call this endpoint to publish an overall quality rating for a resource.

Each call accepts 1 through 100 badges. A badge that doesn't match the request format isn't queued, but it doesn't fail the request. It's counted in **result.failed**, and the reason is logged. To see why, pass **result.requestId** to [Data Quality - GET /catalog/data-quality/logs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md). Queued badges are applied by the same scheduled job that processes check runs, which runs about every 2 minutes.

### URL format

Versioned URL: `/api/sn_dcg_app/{api_version}/catalog/data-quality/badges`

### Supported request parameters

<table class="rest_api_path_parameters"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

api\_version

</td><td>

Version of the endpoint to access. The only version is `v1`.This API has no default version, so always include the version in the URL. A URL without the version returns status code 400 with the message `Requested URI does not represent any resource`.

Data type: String

</td></tr></tbody>
</table>|Name|Description|
|----|-----------|
|None| |

<table class="rest_api_request_body"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

badges

</td><td>

Required. List of badges to queue. Each item is validated on its own.Minimum: 1 item

Maximum: 100 items

Data type: Array of Objects

```
"badges": [
  {
    "badgeLabel": "String",
    "resource": {Object}
  }
]
```

</td></tr><tr><td>

badges.badgeLabel

</td><td>

Required. Overall data quality label for the resource. The value is matched without regard to case, so `high` is stored as `High`.Valid values:

-   `High`: Shown in green.
-   `Medium`: Shown in amber.
-   `Low`: Shown in red.

The legacy labels Good, Moderate, and Poor are also accepted. They're converted to High, Medium, and Low, so logs and error messages show only the current labels.

Only a badges request sets the badge of a resource. Check runs don't change it. A newer badges request replaces the previous badge.

Data type: String

</td></tr><tr><td>

badges.resource

</td><td>

Required. Resource that the item applies to.Data type: Object

```
"resource": {
  "column": "String",
  "context": "String",
  "database": "String",
  "databaseLocation": "String",
  "iri": "String",
  "schema": "String",
  "table": "String",
  "type": "String"
}
```

</td></tr><tr><td>

badges.resource.column

</td><td>

Required when **type** is `COLUMN`. Name of the column.Data type: String

</td></tr><tr><td>

badges.resource.context

</td><td>

Context that the resource was collected into. Used when **type** is `DATABASE`, `TABLE`, or `COLUMN`.The value is part of how the resource is matched \(via the IRI calculation\), so send the same value that was used when the resource was ingested. If no context was used, leave this parameter out.

Data type: String

Default: None

</td></tr><tr><td>

badges.resource.database

</td><td>

Required when **type** is `DATABASE`, `TABLE`, or `COLUMN`. Name of the database.Data type: String

</td></tr><tr><td>

badges.resource.databaseLocation

</td><td>

Required when **type** is `DATABASE`, `TABLE`, or `COLUMN`. Network address of the database server that hosts the resource. This is usually the host name, with the port if the catalog records one, such as `acme.snowflakecomputing.com` or `postgres.acme.com:5432`. Don't use a display name.Send the same value that the catalog has for the database. The value is part of how the resource is matched, so a different value doesn't match and the item waits in the unmatched queue, where it's retried every 5 hours and removed after 7 days.

BigQuery has no host or port. For a BigQuery asset, set **type** to `IRI` and send the IRI of the asset instead.

Data type: String

</td></tr><tr><td>

badges.resource.iri

</td><td>

Required when **type** is `IRI`. IRI of an existing catalog resource.To find the IRI, open the resource in ServiceNow Data Catalog and copy the value of the Subject URI field. Copy the value as it is. Don't build it by hand.

Data type: String

Format: URI

</td></tr><tr><td>

badges.resource.schema

</td><td>

Name of the database schema. Used when **type** is `TABLE` or `COLUMN`.Data type: String

Default: None

</td></tr><tr><td>

badges.resource.table

</td><td>

Required when **type** is `TABLE` or `COLUMN`. Name of the table.Data type: String

</td></tr><tr><td>

badges.resource.type

</td><td>

Required. Type of resource that the item applies to. The value determines which of the other resource parameters apply.Valid values:

-   `IRI`: A resource that already exists in the catalog, identified by its IRI.
-   `DATABASE`: A database that isn't a catalog resource yet.
-   `TABLE`: A table that isn't a catalog resource yet.
-   `COLUMN`: A column that isn't a catalog resource yet.

Data type: String

</td></tr></tbody>
</table>### Headers

The following request and response headers apply to this HTTP action only, or apply to this action in a distinct way. For a list of general headers used in the REST API, see [Supported REST API headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Header|Description|
|------|-----------|
|Accept|Data format of the response body. Only supports **application/json**.|
|Content-Type|Data format of the request body. Only supports **application/json**.|
|Authorization|Credentials of the calling user, who must have the dq\_api\_public role. Supports basic authentication and OAuth.|

|Header|Description|
|------|-----------|
|Content-Type|Data format of the response body. Only supports **application/json**.|
|Retry-After|Number of seconds to wait before you send another request. Returned with status code 429 only.|
|X-RateLimit-Limit|Maximum number of requests allowed for the endpoint per hour.|
|X-RateLimit-Reset|Time at which the rate limit resets, in Unix time.|
|X-RateLimit-Rule|Sys\_id of the rate limit rule that applies to the endpoint. Each endpoint has its own rule.|

### Status codes

The following status codes apply to this HTTP action. For a list of possible status codes used in the REST API, see [REST API HTTP response codes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

<table><thead><tr><th>

Status code

</th><th>

Description

</th></tr></thead><tbody><tr><td>

202

</td><td>

Accepted. The request was valid and the batch was queued for asynchronous processing.A 202 response doesn't mean that every item was accepted. Each item is validated on its own, and an invalid item is counted in **result.failed** without failing the request. Check the **result.failed** value in the response.

</td></tr><tr><td>

400

</td><td>

Bad Request. **badges** is missing, isn't an array, is empty, or contains more than 100 items. The response body contains a `ValidationError` with the validation issues in **result.error.issues**.

</td></tr><tr><td>

401

</td><td id="entry-401-status-code">

Unauthorized. The user credentials are incorrect or have not been passed.

</td></tr><tr><td>

403

</td><td>

Forbidden. The calling user doesn't have the dq\_api\_public role.The platform returns this response before the request reaches the API, so the response body uses the standard ServiceNow error format instead of the **result** object:

`{"error": {"message": "User Not Authorized", "detail": "Failed API level ACL Validation"}, "status": "failure"}`

</td></tr><tr><td>

429

</td><td>

Too Many Requests. The endpoint exceeded its rate limit of 100 requests per hour. The limit applies to all users together and resets at the start of each hour.Wait for the number of seconds in the Retry-After response header before you retry. The response body uses the standard ServiceNow error format:

`{"error": {"message": "Rate limit exceeded", "detail": "Rate limit of 100 requests per hour for Data Quality API exceeded"}, "status": "failure"}`

</td></tr><tr><td>

500

</td><td>

Internal server error. An unexpected error occurred before the batch was queued. The response body contains an `ApiError` with the error message in **result.error.details**.

</td></tr></tbody>
</table>### Response body parameters \(JSON\)

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

result

</td><td>

Object that the platform places around the response body. Error responses from the API are wrapped in the same object. Errors that the platform returns, with status codes 401, 403, and 429, use the standard ServiceNow error format instead.Data type: Object

```
"result": {
  "error": {Object},
  "failed": Number,
  "requestId": "String",
  "success": Number,
  "_type": "String"
}
```

</td></tr><tr><td>

result.error

</td><td>

Details of the error. Returned for error responses only.Data type: Object

```
"error": {
  "details": "String",
  "issues": [Array],
  "message": "String"
}
```

</td></tr><tr><td>

result.error.details

</td><td>

Description of the error. Returned with an `ApiError` only.Data type: String

</td></tr><tr><td>

result.error.issues

</td><td>

List of the validation problems found. Returned with a `ValidationError` only.Data type: Array of Objects

```
"issues": [
  {
    "code": "String",
    "message": "String",
    "path": [Array]
  }
]
```

Other keys, such as **expected** or **received**, can appear depending on the type of problem.

</td></tr><tr><td>

result.error.issues.code

</td><td>

Type of validation problem, such as `too_small`.Data type: String

</td></tr><tr><td>

result.error.issues.message

</td><td>

Description of the validation problem.Data type: String

</td></tr><tr><td>

result.error.issues.path

</td><td>

Location of the invalid field in the request body.Data type: Array

</td></tr><tr><td>

result.error.message

</td><td>

Short summary of the error.Possible values:

-   `Invalid request`: Returned with a `ValidationError`.
-   `Internal server error`: Returned with an `ApiError`.

Data type: String

</td></tr><tr><td>

result.failed

</td><td>

Number of items that were rejected because they failed validation or couldn't be written to the queue. To find out why an item failed, pass **result.requestId** to [Data Quality - GET /catalog/data-quality/logs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md).Data type: Number \(integer\)

</td></tr><tr><td>

result.requestId

</td><td>

Unique identifier of the batch. Pass it to [Data Quality - GET /catalog/data-quality/logs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md) to find out why individual items failed.A batch in which every item succeeded has no log entries, so the logs endpoint returns status code 404 for its request ID.

Data type: String

</td></tr><tr><td>

result.success

</td><td>

Number of items that passed validation and were written to the processing queue.Data type: Number \(integer\)

</td></tr><tr><td>

result.\_type

</td><td>

Type of error. Returned for error responses only.Possible values:

-   `ValidationError`: Returned with status code 400 when the request doesn't match the expected format.
-   `ApiError`: Returned for other API errors, such as status code 500.

Data type: String

</td></tr></tbody>
</table>### cURL request

The following example queues two badges: a High badge for a table and a Medium badge for one of its columns. The label of the second badge is lowercase, which the API accepts and stores as Medium. Both badges are accepted, so **success** is 2 and **failed** is 0.

```
curl "https://instance.servicenow.com/api/sn_dcg_app/v1/catalog/data-quality/badges" \
--request POST \
--header "Accept: application/json" \
--header "Content-Type: application/json" \
--user 'username':'password' \
--data '{
  "badges": [
    {
      "resource": {
        "type": "TABLE",
        "databaseLocation": "acme.snowflakecomputing.com",
        "database": "analytics",
        "schema": "public",
        "table": "customer_orders"
      },
      "badgeLabel": "High"
    },
    {
      "resource": {
        "type": "COLUMN",
        "databaseLocation": "acme.snowflakecomputing.com",
        "database": "analytics",
        "schema": "public",
        "table": "customer_orders",
        "column": "email"
      },
      "badgeLabel": "medium"
    }
  ]
}'
```

Response body.

```
{
  "result": {
    "success": 2,
    "failed": 0,
    "requestId": "a1b2c3d4-5e6f-4a1b-9c2d-3e4f5a6b7c8e"
  }
}
```

## Data Quality - POST /catalog/data-quality/checks/delete

Queues a batch of check deletions for asynchronous processing, to remove checks and their results from ServiceNow Data Catalog.

Call this endpoint when a check is retired or removed in the source tool, so that the check and its results no longer appear in Data Catalog. A check is identified by its source and check ID, which are the **config.source** and **config.id** values that were sent with the Add check runs endpoint. When the queue is processed, the check, its versions, its runs, and their relationships are soft deleted.

Each call accepts 1 through 100 items. An item that doesn't match the request format isn't queued, but it doesn't fail the request. It's counted in **result.failed**, and the reason is logged. To see why, pass **result.requestId** to [Data Quality - GET /catalog/data-quality/logs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md).

A 202 response only confirms that the request was queued. If no check matches the source and check ID, nothing is deleted, and the outcome is recorded in the log for the request ID rather than in the response. To check the outcome, wait about 2 minutes, then pass **result.requestId** to [Data Quality - GET /catalog/data-quality/logs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md). A delete that matched nothing shows `No check records found to delete`. If the delete worked, there's no log entry, and the logs endpoint returns status code 404.

### URL format

Versioned URL: `/api/sn_dcg_app/{api_version}/catalog/data-quality/checks/delete`

### Supported request parameters

<table class="rest_api_path_parameters"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

api\_version

</td><td>

Version of the endpoint to access. The only version is `v1`.This API has no default version, so always include the version in the URL. A URL without the version returns status code 400 with the message `Requested URI does not represent any resource`.

Data type: String

</td></tr></tbody>
</table>|Name|Description|
|----|-----------|
|None| |

<table class="rest_api_request_body"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

deleteChecks

</td><td>

Required. List of checks to delete. Each item is validated on its own. The API reads only **source** and **checkId** and ignores other fields, so you don't need to send a resource object.Minimum: 1 item

Maximum: 100 items

Data type: Array of Objects

```
"deleteChecks": [
  {
    "checkId": "String",
    "source": "String"
  }
]
```

</td></tr><tr><td>

deleteChecks.checkId

</td><td>

Required. Identifier of the check in the source system. Must match the **config.id** value that was sent with the Add check runs endpoint, exactly as it was sent.Data type: String

Minimum length: 1

</td></tr><tr><td>

deleteChecks.source

</td><td>

Required. Data quality provider that the check comes from, such as `snowflake` or `databricks`. Must match the **config.source** value that was sent with the Add check runs endpoint, exactly as it was sent.Data type: String

Minimum length: 1

</td></tr></tbody>
</table>### Headers

The following request and response headers apply to this HTTP action only, or apply to this action in a distinct way. For a list of general headers used in the REST API, see [Supported REST API headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Header|Description|
|------|-----------|
|Accept|Data format of the response body. Only supports **application/json**.|
|Content-Type|Data format of the request body. Only supports **application/json**.|
|Authorization|Credentials of the calling user, who must have the dq\_api\_public role. Supports basic authentication and OAuth.|

|Header|Description|
|------|-----------|
|Content-Type|Data format of the response body. Only supports **application/json**.|
|Retry-After|Number of seconds to wait before you send another request. Returned with status code 429 only.|
|X-RateLimit-Limit|Maximum number of requests allowed for the endpoint per hour.|
|X-RateLimit-Reset|Time at which the rate limit resets, in Unix time.|
|X-RateLimit-Rule|Sys\_id of the rate limit rule that applies to the endpoint. Each endpoint has its own rule.|

### Status codes

The following status codes apply to this HTTP action. For a list of possible status codes used in the REST API, see [REST API HTTP response codes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

<table><thead><tr><th>

Status code

</th><th>

Description

</th></tr></thead><tbody><tr><td>

202

</td><td>

Accepted. The request was valid and the batch was queued for asynchronous processing.A 202 response doesn't mean that every item was accepted. Each item is validated on its own, and an invalid item is counted in **result.failed** without failing the request. Check the **result.failed** value in the response.

</td></tr><tr><td>

400

</td><td>

Bad Request. **deleteChecks** is missing, isn't an array, is empty, or contains more than 100 items. The response body contains a `ValidationError` with the validation issues in **result.error.issues**.

</td></tr><tr><td>

401

</td><td id="entry-401-status-code">

Unauthorized. The user credentials are incorrect or have not been passed.

</td></tr><tr><td>

403

</td><td>

Forbidden. The calling user doesn't have the dq\_api\_public role.The platform returns this response before the request reaches the API, so the response body uses the standard ServiceNow error format instead of the **result** object:

`{"error": {"message": "User Not Authorized", "detail": "Failed API level ACL Validation"}, "status": "failure"}`

</td></tr><tr><td>

429

</td><td>

Too Many Requests. The endpoint exceeded its rate limit of 100 requests per hour. The limit applies to all users together and resets at the start of each hour.Wait for the number of seconds in the Retry-After response header before you retry. The response body uses the standard ServiceNow error format:

`{"error": {"message": "Rate limit exceeded", "detail": "Rate limit of 100 requests per hour for Data Quality API exceeded"}, "status": "failure"}`

</td></tr><tr><td>

500

</td><td>

Internal server error. An unexpected error occurred before the batch was queued. The response body contains an `ApiError` with the error message in **result.error.details**.

</td></tr></tbody>
</table>### Response body parameters \(JSON\)

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

result

</td><td>

Object that the platform places around the response body. Error responses from the API are wrapped in the same object. Errors that the platform returns, with status codes 401, 403, and 429, use the standard ServiceNow error format instead.Data type: Object

```
"result": {
  "error": {Object},
  "failed": Number,
  "requestId": "String",
  "success": Number,
  "_type": "String"
}
```

</td></tr><tr><td>

result.error

</td><td>

Details of the error. Returned for error responses only.Data type: Object

```
"error": {
  "details": "String",
  "issues": [Array],
  "message": "String"
}
```

</td></tr><tr><td>

result.error.details

</td><td>

Description of the error. Returned with an `ApiError` only.Data type: String

</td></tr><tr><td>

result.error.issues

</td><td>

List of the validation problems found. Returned with a `ValidationError` only.Data type: Array of Objects

```
"issues": [
  {
    "code": "String",
    "message": "String",
    "path": [Array]
  }
]
```

Other keys, such as **expected** or **received**, can appear depending on the type of problem.

</td></tr><tr><td>

result.error.issues.code

</td><td>

Type of validation problem, such as `too_small`.Data type: String

</td></tr><tr><td>

result.error.issues.message

</td><td>

Description of the validation problem.Data type: String

</td></tr><tr><td>

result.error.issues.path

</td><td>

Location of the invalid field in the request body.Data type: Array

</td></tr><tr><td>

result.error.message

</td><td>

Short summary of the error.Possible values:

-   `Invalid request`: Returned with a `ValidationError`.
-   `Internal server error`: Returned with an `ApiError`.

Data type: String

</td></tr><tr><td>

result.failed

</td><td>

Number of items that were rejected because they failed validation or couldn't be written to the queue. To find out why an item failed, pass **result.requestId** to [Data Quality - GET /catalog/data-quality/logs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md).Data type: Number \(integer\)

</td></tr><tr><td>

result.requestId

</td><td>

Unique identifier of the batch. Pass it to [Data Quality - GET /catalog/data-quality/logs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md) to find out why individual items failed.A batch in which every item succeeded has no log entries, so the logs endpoint returns status code 404 for its request ID.

Data type: String

</td></tr><tr><td>

result.success

</td><td>

Number of items that passed validation and were written to the processing queue.Data type: Number \(integer\)

</td></tr><tr><td>

result.\_type

</td><td>

Type of error. Returned for error responses only.Possible values:

-   `ValidationError`: Returned with status code 400 when the request doesn't match the expected format.
-   `ApiError`: Returned for other API errors, such as status code 500.

Data type: String

</td></tr></tbody>
</table>### cURL request

The following example queues the deletion of two checks that were added earlier with the Add check runs endpoint. Both items are valid, so **success** is 2 and **failed** is 0.

```
curl "https://instance.servicenow.com/api/sn_dcg_app/v1/catalog/data-quality/checks/delete" \
--request POST \
--header "Accept: application/json" \
--header "Content-Type: application/json" \
--user 'username':'password' \
--data '{
  "deleteChecks": [
    {
      "source": "snowflake",
      "checkId": "snowflake-null-check"
    },
    {
      "source": "snowflake",
      "checkId": "orders-row-count"
    }
  ]
}'
```

Response body.

```
{
  "result": {
    "success": 2,
    "failed": 0,
    "requestId": "9b2c3d4e-5f6a-4b2c-8d3e-4f5a6b7c8d9e"
  }
}
```

## Data Quality - POST /catalog/data-quality/checks

Queues a batch of data quality check runs for asynchronous processing, to publish their results to ServiceNow Data Catalog.

Call this endpoint from your data quality tool after checks run, to publish their results to Data Catalog. Each check run carries the definition of its check in **config**. When the queue is processed, Data Catalog records the check, its version, and the run, and links the run to the resource.

Each call accepts 1 through 100 check runs. A check run that doesn't match the request format isn't queued, but it doesn't fail the request. It's counted in **result.failed**, and the reason is logged. To see why, pass **result.requestId** to [Data Quality - GET /catalog/data-quality/logs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md).

### URL format

Versioned URL: `/api/sn_dcg_app/{api_version}/catalog/data-quality/checks`

### Supported request parameters

<table class="rest_api_path_parameters"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

api\_version

</td><td>

Version of the endpoint to access. The only version is `v1`.This API has no default version, so always include the version in the URL. A URL without the version returns status code 400 with the message `Requested URI does not represent any resource`.

Data type: String

</td></tr></tbody>
</table>|Name|Description|
|----|-----------|
|None| |

<table class="rest_api_request_body"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

checkRuns

</td><td>

Required. List of check runs to queue. A check run is one execution of a data quality check, such as a SQL query or validation rule, against a database, table, or column. Each item is validated on its own.Minimum: 1 item

Maximum: 100 items

Data type: Array of Objects

```
"checkRuns": [
  {
    "config": {Object},
    "end": "String",
    "evaluatedMessage": "String",
    "result": "String",
    "runSuccessful": Boolean,
    "score": Number,
    "start": "String",
    "url": "String"
  }
]
```

</td></tr><tr><td>

checkRuns.config

</td><td>

Required. Configuration of the check that the run belongs to.Data type: Object

```
"config": {
  "description": "String",
  "dimension": "String",
  "id": "String",
  "lastUpdated": "String",
  "priorityLevel": "String",
  "query": "String",
  "resource": {Object},
  "source": "String",
  "title": "String",
  "url": "String",
  "weight": Number
}
```

</td></tr><tr><td>

checkRuns.config.description

</td><td>

Description of the check.Data type: String

Default: None

</td></tr><tr><td>

checkRuns.config.dimension

</td><td>

Quality dimension that the check measures, such as completeness, uniqueness, or validity. Data Catalog stores the value as sent and doesn't change its case. Filtering by category matches the exact string.Data type: String

Default: None

</td></tr><tr><td>

checkRuns.config.id

</td><td>

Required. Identifier of the check in the source system. Together with **config.source**, it identifies the check. To delete the check, pass this value as **checkId** to the Delete checks endpoint.Data type: String

Minimum length: 1

</td></tr><tr><td>

checkRuns.config.lastUpdated

</td><td>

Required. Date and time that the check configuration was created or last updated.Data type: String

Format: ISO 8601 date and time in UTC, ending with Z. For example, `2026-07-24T09:00:05Z`.

</td></tr><tr><td>

checkRuns.config.priorityLevel

</td><td>

Priority of the check, such as `HIGH`, `MEDIUM`, or `LOW`. The API accepts any string.Data type: String

Default: None

</td></tr><tr><td>

checkRuns.config.query

</td><td>

Required. SQL query of the check, or the name of an internal function of the source tool, such as `TableExistsBasic`.Data type: String

Minimum length: 1

Recommended maximum length: 4000

</td></tr><tr><td>

checkRuns.config.resource

</td><td>

Required. Resource that the item applies to.Data type: Object

```
"resource": {
  "column": "String",
  "context": "String",
  "database": "String",
  "databaseLocation": "String",
  "iri": "String",
  "schema": "String",
  "table": "String",
  "type": "String"
}
```

</td></tr><tr><td>

checkRuns.config.resource.column

</td><td>

Required when **type** is `COLUMN`. Name of the column.Data type: String

</td></tr><tr><td>

checkRuns.config.resource.context

</td><td>

Context that the resource was collected into. Used when **type** is `DATABASE`, `TABLE`, or `COLUMN`.The value is part of how the resource is matched \(via the IRI calculation\), so send the same value that was used when the resource was ingested. If no context was used, leave this parameter out.

Data type: String

Default: None

</td></tr><tr><td>

checkRuns.config.resource.database

</td><td>

Required when **type** is `DATABASE`, `TABLE`, or `COLUMN`. Name of the database.Data type: String

</td></tr><tr><td>

checkRuns.config.resource.databaseLocation

</td><td>

Required when **type** is `DATABASE`, `TABLE`, or `COLUMN`. Network address of the database server that hosts the resource. This is usually the host name, with the port if the catalog records one, such as `acme.snowflakecomputing.com` or `postgres.acme.com:5432`. Don't use a display name.Send the same value that the catalog has for the database. The value is part of how the resource is matched, so a different value doesn't match and the item waits in the unmatched queue, where it's retried every 5 hours and removed after 7 days.

BigQuery has no host or port. For a BigQuery asset, set **type** to `IRI` and send the IRI of the asset instead.

Data type: String

</td></tr><tr><td>

checkRuns.config.resource.iri

</td><td>

Required when **type** is `IRI`. IRI of an existing catalog resource.To find the IRI, open the resource in ServiceNow Data Catalog and copy the value of the Subject URI field. Copy the value as it is. Don't build it by hand.

Data type: String

Format: URI

</td></tr><tr><td>

checkRuns.config.resource.schema

</td><td>

Name of the database schema. Used when **type** is `TABLE` or `COLUMN`.Data type: String

Default: None

</td></tr><tr><td>

checkRuns.config.resource.table

</td><td>

Required when **type** is `TABLE` or `COLUMN`. Name of the table.Data type: String

</td></tr><tr><td>

checkRuns.config.resource.type

</td><td>

Required. Type of resource that the item applies to. The value determines which of the other resource parameters apply.Valid values:

-   `IRI`: A resource that already exists in the catalog, identified by its IRI.
-   `DATABASE`: A database that isn't a catalog resource yet.
-   `TABLE`: A table that isn't a catalog resource yet.
-   `COLUMN`: A column that isn't a catalog resource yet.

Data type: String

</td></tr><tr><td>

checkRuns.config.source

</td><td>

Required. Data quality provider that the check comes from, such as `snowflake`, `databricks`, `monte-carlo`, or `dbt`.Data type: String

Minimum length: 1

</td></tr><tr><td>

checkRuns.config.title

</td><td>

Required. Title of the check. Data Catalog stores it as the name of the check.Data type: String

Minimum length: 1

</td></tr><tr><td>

checkRuns.config.url

</td><td>

URL of the check definition in the source system.Data type: String

Format: URL

Default: None

</td></tr><tr><td>

checkRuns.config.weight

</td><td>

Multiplier applied to the score of a check run. For example, if a check run produces a score of 10 and the check has a weight of 1.5, the score is treated as 15.Data type: Number \(floating point\)

Default: 1

</td></tr><tr><td>

checkRuns.end

</td><td>

Required. Date and time that the check run ended.Data type: String

Format: ISO 8601 date and time in UTC, ending with Z. For example, `2026-07-24T09:00:05Z`.

</td></tr><tr><td>

checkRuns.evaluatedMessage

</td><td>

Message that describes the outcome of the check run.Data type: String

Default: None

</td></tr><tr><td>

checkRuns.result

</td><td>

Required. Outcome of the check run.Valid values:

-   `PASS`: The check passed.
-   `FAIL`: The check failed.
-   `WARNING`: The check completed with a warning.
-   `PENDING`: The result isn't available yet.

Each result is shown on the rule and counted separately in the rule summary. Results don't change the health badge of the resource. The badge changes only when you send a badge with the Add badges endpoint.

Data type: String

</td></tr><tr><td>

checkRuns.runSuccessful

</td><td>

Required. Flag that indicates whether the check executed without error.Possible values:

-   true: The check executed without error.
-   false: The check didn't execute without error.

Data type: Boolean

</td></tr><tr><td>

checkRuns.score

</td><td>

Quality score that the check run produced. Use a value from 0 through 100, where 100 is the best quality. The API doesn't check the range, so a value outside 0 through 100 is accepted and stored as sent.Data type: Number \(floating point\)

Default: None

</td></tr><tr><td>

checkRuns.start

</td><td>

Required. Date and time that the check run started.Data type: String

Format: ISO 8601 date and time in UTC, ending with Z. For example, `2026-07-24T09:00:00Z`. Time zone offsets such as +05:00 aren't accepted, and neither is a value without a time zone.

</td></tr><tr><td>

checkRuns.url

</td><td>

URL of the check run in the source system.Data type: String

Format: URL

Default: None

</td></tr></tbody>
</table>### Headers

The following request and response headers apply to this HTTP action only, or apply to this action in a distinct way. For a list of general headers used in the REST API, see [Supported REST API headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Header|Description|
|------|-----------|
|Accept|Data format of the response body. Only supports **application/json**.|
|Content-Type|Data format of the request body. Only supports **application/json**.|
|Authorization|Credentials of the calling user, who must have the dq\_api\_public role. Supports basic authentication and OAuth.|

|Header|Description|
|------|-----------|
|Content-Type|Data format of the response body. Only supports **application/json**.|
|Retry-After|Number of seconds to wait before you send another request. Returned with status code 429 only.|
|X-RateLimit-Limit|Maximum number of requests allowed for the endpoint per hour.|
|X-RateLimit-Reset|Time at which the rate limit resets, in Unix time.|
|X-RateLimit-Rule|Sys\_id of the rate limit rule that applies to the endpoint. Each endpoint has its own rule.|

### Status codes

The following status codes apply to this HTTP action. For a list of possible status codes used in the REST API, see [REST API HTTP response codes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

<table><thead><tr><th>

Status code

</th><th>

Description

</th></tr></thead><tbody><tr><td>

202

</td><td>

Accepted. The request was valid and the batch was queued for asynchronous processing.A 202 response doesn't mean that every item was accepted. Each item is validated on its own, and an invalid item is counted in **result.failed** without failing the request. Check the **result.failed** value in the response.

</td></tr><tr><td>

400

</td><td>

Bad Request. **checkRuns** is missing, isn't an array, is empty, or contains more than 100 items. The response body contains a `ValidationError` with the validation issues in **result.error.issues**.

</td></tr><tr><td>

401

</td><td id="entry-401-status-code">

Unauthorized. The user credentials are incorrect or have not been passed.

</td></tr><tr><td>

403

</td><td>

Forbidden. The calling user doesn't have the dq\_api\_public role.The platform returns this response before the request reaches the API, so the response body uses the standard ServiceNow error format instead of the **result** object:

`{"error": {"message": "User Not Authorized", "detail": "Failed API level ACL Validation"}, "status": "failure"}`

</td></tr><tr><td>

429

</td><td>

Too Many Requests. The endpoint exceeded its rate limit of 100 requests per hour. The limit applies to all users together and resets at the start of each hour.Wait for the number of seconds in the Retry-After response header before you retry. The response body uses the standard ServiceNow error format:

`{"error": {"message": "Rate limit exceeded", "detail": "Rate limit of 100 requests per hour for Data Quality API exceeded"}, "status": "failure"}`

</td></tr><tr><td>

500

</td><td>

Internal server error. An unexpected error occurred before the batch was queued. The response body contains an `ApiError` with the error message in **result.error.details**.

</td></tr></tbody>
</table>### Response body parameters \(JSON\)

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

result

</td><td>

Object that the platform places around the response body. Error responses from the API are wrapped in the same object. Errors that the platform returns, with status codes 401, 403, and 429, use the standard ServiceNow error format instead.Data type: Object

```
"result": {
  "error": {Object},
  "failed": Number,
  "requestId": "String",
  "success": Number,
  "_type": "String"
}
```

</td></tr><tr><td>

result.error

</td><td>

Details of the error. Returned for error responses only.Data type: Object

```
"error": {
  "details": "String",
  "issues": [Array],
  "message": "String"
}
```

</td></tr><tr><td>

result.error.details

</td><td>

Description of the error. Returned with an `ApiError` only.Data type: String

</td></tr><tr><td>

result.error.issues

</td><td>

List of the validation problems found. Returned with a `ValidationError` only.Data type: Array of Objects

```
"issues": [
  {
    "code": "String",
    "message": "String",
    "path": [Array]
  }
]
```

Other keys, such as **expected** or **received**, can appear depending on the type of problem.

</td></tr><tr><td>

result.error.issues.code

</td><td>

Type of validation problem, such as `too_small`.Data type: String

</td></tr><tr><td>

result.error.issues.message

</td><td>

Description of the validation problem.Data type: String

</td></tr><tr><td>

result.error.issues.path

</td><td>

Location of the invalid field in the request body.Data type: Array

</td></tr><tr><td>

result.error.message

</td><td>

Short summary of the error.Possible values:

-   `Invalid request`: Returned with a `ValidationError`.
-   `Internal server error`: Returned with an `ApiError`.

Data type: String

</td></tr><tr><td>

result.failed

</td><td>

Number of items that were rejected because they failed validation or couldn't be written to the queue. To find out why an item failed, pass **result.requestId** to [Data Quality - GET /catalog/data-quality/logs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md).Data type: Number \(integer\)

</td></tr><tr><td>

result.requestId

</td><td>

Unique identifier of the batch. Pass it to [Data Quality - GET /catalog/data-quality/logs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dq-api.md) to find out why individual items failed.A batch in which every item succeeded has no log entries, so the logs endpoint returns status code 404 for its request ID.

Data type: String

</td></tr><tr><td>

result.success

</td><td>

Number of items that passed validation and were written to the processing queue.Data type: Number \(integer\)

</td></tr><tr><td>

result.\_type

</td><td>

Type of error. Returned for error responses only.Possible values:

-   `ValidationError`: Returned with status code 400 when the request doesn't match the expected format.
-   `ApiError`: Returned for other API errors, such as status code 500.

Data type: String

</td></tr></tbody>
</table>### cURL request

The following example queues two check runs in one request. The first check run reports a failed null check on a column that's identified by its database coordinates. The second reports a passed check on a resource that's identified by its IRI. Both are accepted, so **success** is 2 and **failed** is 0.

```
curl "https://instance.servicenow.com/api/sn_dcg_app/v1/catalog/data-quality/checks" \
--request POST \
--header "Accept: application/json" \
--header "Content-Type: application/json" \
--user 'username':'password' \
--data '{
  "checkRuns": [
    {
      "start": "2026-07-24T09:00:00Z",
      "end": "2026-07-24T09:00:05Z",
      "result": "FAIL",
      "score": 40,
      "runSuccessful": true,
      "evaluatedMessage": "12 rows contain a null email",
      "url": "https://dq.example.com/runs/8841",
      "config": {
        "id": "snowflake-null-check",
        "source": "snowflake",
        "title": "Email column has no nulls",
        "description": "Checks that the email column has no null values",
        "resource": {
          "type": "COLUMN",
          "databaseLocation": "acme.snowflakecomputing.com",
          "database": "analytics",
          "schema": "public",
          "table": "customer_orders",
          "column": "email"
        },
        "query": "SELECT COUNT(*) FROM customer_orders WHERE email IS NULL",
        "url": "https://dq.example.com/checks/snowflake-null-check",
        "dimension": "completeness",
        "priorityLevel": "HIGH",
        "weight": 1,
        "lastUpdated": "2026-07-24T09:00:05Z"
      }
    },
    {
      "start": "2026-07-24T09:00:00Z",
      "end": "2026-07-24T09:00:03Z",
      "result": "PASS",
      "runSuccessful": true,
      "config": {
        "id": "orders-row-count",
        "source": "snowflake",
        "title": "Orders table is not empty",
        "resource": {
          "type": "IRI",
          "iri": "https://linked.instance.service-now.com/tbl.9f86d081884c7d659a2feaa0c55ad015"
        },
        "query": "SELECT COUNT(*) FROM customer_orders",
        "lastUpdated": "2026-07-24T09:00:03Z"
      }
    }
  ]
}'
```

Response body.

```
{
  "result": {
    "success": 2,
    "failed": 0,
    "requestId": "8a1b2c3d-4e5f-4a1b-9c2d-3e4f5a6b7c8d"
  }
}
```

