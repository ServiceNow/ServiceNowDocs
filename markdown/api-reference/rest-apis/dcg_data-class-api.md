---
title: Data Catalog Classification API
description: The Data Catalog Classification Scripted REST API lets data security tools send their sensitive-data scan results to ServiceNow Data Catalog. Use it to classify catalog resources such as databases, schemas, tables, and columns.Returns the log entries for a batch of scan results, so that you can find out why scan results in the batch failed.Queues a batch of sensitive-data scan results for asynchronous processing, to classify resources in ServiceNow Data Catalog.Returns the classifications of a catalog resource and a page of its child resources, such as the columns of a table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/api-reference/rest-apis/dcg\_data-class-api.html
release: brazil
product: REST APIs
classification: rest-apis
topic_type: concept
last_updated: "2026-12-08"
reading_time_minutes: 28
keywords: [data classification, sensitive data, Data Catalog, Workflow Data Fabric, classification ingestion]
breadcrumb: [REST API reference, API reference, API implementation and reference]
---

# Data Catalog Classification API

The Data Catalog Classification Scripted REST API lets data security tools send their sensitive-data scan results to ServiceNow Data Catalog. Use it to classify catalog resources such as databases, schemas, tables, and columns.

ServiceNow Data Catalog, a module of Workflow Data Fabric, can show the sensitive-data classifications that tools such as BigID, Varonis, ALTR, and Immuta find when they scan your data. The Data Catalog Classification API is vendor-agnostic: any tool that can call a REST endpoint can send its scan results to the catalog. ServiceNow doesn't run the scans itself.

Each scan result names a catalog resource and the classification types that the tool detected on it, such as `EMAIL` or `PII`. Data Catalog stores the types as the tool sends them and shows the classifications on the Sensitivity tab of the resource page. When a tool sends a new result for a resource, it replaces that tool's earlier result.

Use the API to:

-   Show the results of sensitive-data scans on the catalog asset that each scan covers, so that data consumers know which data needs protection.
-   Send results for resources that aren't in the catalog yet. The API holds them and applies them when the resource is added.
-   Find out why items in a batch failed, so that you can fix and resend them.

**Note:** This API is different from the [Data Classification API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/data-classification-api.md), which assigns data classes to fields in your instance's own tables. Use the Data Catalog Classification API to classify external data assets in Data Catalog. In the instance, this API's Scripted REST API record is named Data Classification API, in the sn\_dcg\_app scope.

The API provides the following endpoints:

-   [Data Catalog Classification - GET /catalog/data-classification/logs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dcg_data-class-api.md): Returns the log entries for a batch of scan results.
-   [Data Catalog Classification - POST /catalog/data-classification/ingestion](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dcg_data-class-api.md): Adds scan results.
-   [Data Catalog Classification - POST /catalog/data-classification/\{sysClassName\}/\{sys\_id\}/classifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dcg_data-class-api.md): Returns the classifications of a resource and its child resources.

Scan results are processed asynchronously. The Add scan results endpoint queues each batch and returns a request ID right away. To find out why items in the batch failed, pass the request ID to the Get logs endpoint.

## Access Requirements

This API is provided in the sn\_dcg\_app scope and requires the ServiceNow Data Catalog application \(sn\_dcg\_app\). It isn't available by default. To call the Add scan results and Get logs endpoints, users need the dc\_api\_public role. Admin override is turned off on the ACLs that check the role, so users with the admin role also need the dc\_api\_public role.

The platform wraps every response body from the API in a **result** object, including error responses from the API. Errors that the platform returns before a request reaches the API, such as a missing role or an exceeded rate limit, use the standard ServiceNow error format instead.

**Parent Topic:**[REST API reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/api-rest.md)

## Data Catalog Classification - GET /catalog/data-classification/logs

Returns the log entries for a batch of scan results, so that you can find out why scan results in the batch failed.

Call this endpoint with the request ID that the [Data Catalog Classification - POST /catalog/data-classification/ingestion](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dcg_data-class-api.md) endpoint returned for a batch. Each log entry describes one failure and includes the payload of the scan result that failed, so that you can fix the scan result and send it again. Entries are returned newest first.

Log entries are created only for failures, both for scan results that were rejected when the batch was received and for scan results that failed later, during processing. A batch in which every scan result succeeded has no log entries, so this endpoint returns status code 404 for its request ID.

A scan result that refers to a resource that isn't in the catalog yet also gets a log entry, with the message `No matching catalog resource found`. This entry means that the scan result is held until the resource is added, not that it was dropped. For details, see [Processing and resources that aren't in the catalog yet](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dcg_data-class-api.md).

### URL format

Versioned URL: `/api/sn_dcg_app/{api_version}/catalog/data-classification/logs`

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

Required. Unique identifier of the batch, as returned in **result.requestId** by the Add scan results endpoint.Data type: String

Minimum length: 1

</td></tr></tbody>
</table>|Name|Description|
|----|-----------|
|None| |

### Headers

The following request and response headers apply to this HTTP action only, or apply to this action in a distinct way. For a list of general headers used in the REST API, see [Supported REST API headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Header|Description|
|------|-----------|
|Accept|Data format of the response body. Only supports **application/json**.|
|Authorization|Credentials of the calling user, who must have the dc\_api\_public role. Supports basic authentication and OAuth.|

|Header|Description|
|------|-----------|
|Content-Type|Data format of the response body. Only supports **application/json**.|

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

Bad Request. **requestId** is missing or empty. The response body contains a `ValidationError` with the validation issues in **result.error.issues**.

</td></tr><tr><td>

401

</td><td id="entry-401-status-code">

Unauthorized. The user credentials are incorrect or have not been passed.

</td></tr><tr><td>

403

</td><td>

Forbidden. The calling user doesn't have the dc\_api\_public role.The platform returns this response before the request reaches the API, so the response body uses the standard ServiceNow error format instead of the **result** object.

</td></tr><tr><td>

404

</td><td>

Not found. No log entries exist for the request ID, or the calling user can't read them. The response body contains an `ApiError` with **result.error.message** set to `Not found`.A batch in which every scan result succeeded has no log entries, so a 404 response for its request ID isn't an error. Log entries are also deleted by the DCG Core - DC Daily Maintenance scheduled job after 7 days by default, so a request ID for an older batch also returns 404. To change the period, set the sn\_dcg\_app.dc.purge\_retention\_days system property to a number of days from 1 through 90.

</td></tr><tr><td>

500

</td><td>

Internal server error. An unexpected error occurred. The response body contains an `ApiError` with the error message in **result.error.details**.

</td></tr></tbody>
</table>### Response body parameters \(JSON\)

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

result

</td><td>

Object that the platform places around the response body. Error responses from the API are wrapped in the same object. Errors that the platform returns, with status codes 401 and 403, use the standard ServiceNow error format instead.Data type: Object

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
    "createdBy": "String",
    "createdOn": "String",
    "message": "String",
    "payload": "String",
    "requestId": "String",
    "source": "String",
    "updatedBy": "String",
    "updatedOn": "String"
  }
]
```

</td></tr><tr><td>

result.entries.createdBy

</td><td>

User who created the log entry.Data type: String

</td></tr><tr><td>

result.entries.createdOn

</td><td>

Date and time that the log entry was created, in UTC.Data type: String

Format: yyyy-MM-dd HH:mm:ss

</td></tr><tr><td>

result.entries.message

</td><td>

Description of the failure.Data type: String

</td></tr><tr><td>

result.entries.payload

</td><td>

Scan result that the entry is about, as a JSON-encoded string. Parse the string to read it. For a scan result that failed validation, this is the whole scan result as sent, including any fields that the API ignores.Data type: String

</td></tr><tr><td>

result.entries.requestId

</td><td>

Unique identifier of the batch that the scan result was sent in.Data type: String

</td></tr><tr><td>

result.entries.source

</td><td>

Stage at which the scan result failed.Possible values:

-   `ingestion_api`: The scan result was rejected when the batch was received, because it didn't match the request format or couldn't be written to the queue.
-   `queue_processor`: The scan result was accepted but couldn't be applied during processing. If the message is `No matching catalog resource found`, the scan result is held until the resource is added.

Data type: String

</td></tr><tr><td>

result.entries.updatedBy

</td><td>

User who last updated the log entry.Data type: String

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

Location of the invalid field in the request.Data type: Array

</td></tr><tr><td>

result.error.message

</td><td>

Short summary of the error.Possible values:

-   `Invalid request`: Returned with a `ValidationError`.
-   `Forbidden`: Returned with an `ApiError` when the API's own role check fails.
-   `Not found`: Returned with an `ApiError` when nothing matches the request.
-   `Internal server error`: Returned with an `ApiError`.

Data type: String

</td></tr><tr><td>

result.\_type

</td><td>

Type of error. Returned for error responses only.Possible values:

-   `ValidationError`: Returned with status code 400 when the request doesn't match the expected format.
-   `ApiError`: Returned for other API errors, such as status codes 404 and 500.

Data type: String

</td></tr></tbody>
</table>### cURL request

The following example returns the log entries for a batch in which one scan result refers to a resource that isn't in the catalog yet. The scan result is held, not dropped.

```
curl "https://instance.servicenow.com/api/sn_dcg_app/v1/catalog/data-classification/logs?requestId=3f2a9c1e7b4d4e0f9a8b6c5d4e3f2a1b" \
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
        "requestId": "3f2a9c1e7b4d4e0f9a8b6c5d4e3f2a1b",
        "createdOn": "2026-01-15 10:31:02",
        "createdBy": "system",
        "updatedOn": "2026-01-15 10:31:02",
        "updatedBy": "system",
        "message": "success=0 failed=1: No matching catalog resource found",
        "source": "queue_processor",
        "payload": "{\"source_vendor\":\"Varonis\"}"
      }
    ],
    "count": 1
  }
}
```

## Data Catalog Classification - POST /catalog/data-classification/ingestion

Queues a batch of sensitive-data scan results for asynchronous processing, to classify resources in ServiceNow Data Catalog.

Call this endpoint from your data security tool after a scan, to publish the classification types that the scan detected to Data Catalog. Each scan result names one resource and the types found on it.

Each call accepts 1 through 100 scan results. A scan result that doesn't match the request format isn't queued, but it doesn't fail the request. It's counted in **result.failed**, and the reason is logged. To see why, pass **result.requestId** to the [Data Catalog Classification - GET /catalog/data-classification/logs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/dcg_data-class-api.md) endpoint.

### URL format

Versioned URL: `/api/sn_dcg_app/{api_version}/catalog/data-classification/ingestion`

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

classifications

</td><td>

Required. List of scan results to queue. Each scan result is validated on its own.Minimum: 1 item

Maximum: 100 items

Data type: Array of Objects

```
"classifications": [
  {
    "asset_identifier": {Object},
    "detected_types": [Array],
    "scan_timestamp": "String",
    "source_vendor": "String"
  }
]
```

Other fields in a scan result are ignored and aren't stored. If a scan result fails validation, though, the whole scan result as sent, including any other fields, is saved in its log entry.

</td></tr><tr><td>

classifications.asset\_identifier

</td><td>

Required. Resource that the scan result applies to.Data type: Object

```
"asset_identifier": {
  "columnName": "String",
  "context": "String",
  "databaseLocation": "String",
  "databaseName": "String",
  "iri": "String",
  "schemaName": "String",
  "tableName": "String",
  "type": "String"
}
```

</td></tr><tr><td>

classifications.asset\_identifier.columnName

</td><td>

Required when **type** is `COLUMN`. Name of the column.Data type: String

Minimum length: 1

</td></tr><tr><td>

classifications.asset\_identifier.context

</td><td>

Context that the resource was collected into, which separates databases that have the same name in different environments, such as production and development. Used when **type** is `DATABASE`, `SCHEMA`, `TABLE`, or `COLUMN`.The value is part of how the resource is matched, so send the same value that was used when the resource was collected. If no context was used, leave this parameter out.

Data type: String

Minimum length: 1

Default: None

</td></tr><tr><td>

classifications.asset\_identifier.databaseLocation

</td><td>

Required when **type** is `DATABASE`, `SCHEMA`, `TABLE`, or `COLUMN`. Network address of the database server that hosts the resource. This is usually the host name, with the port if the catalog records one, such as `acme.snowflakecomputing.com`. Don't use a display name.Send the same value that the catalog has for the database. The value is part of how the resource is matched, so a different value doesn't match and the scan result is held.

Data type: String

Minimum length: 1

</td></tr><tr><td>

classifications.asset\_identifier.databaseName

</td><td>

Required when **type** is `DATABASE`, `SCHEMA`, `TABLE`, or `COLUMN`. Name of the database.Data type: String

Minimum length: 1

</td></tr><tr><td>

classifications.asset\_identifier.iri

</td><td>

Required when **type** is `IRI`. IRI of an existing catalog resource.To find the IRI, open the resource in ServiceNow Data Catalog and copy the value of the Subject URI field. Copy the value as it is. Don't build it by hand.

Data type: String

Format: URI

</td></tr><tr><td>

classifications.asset\_identifier.schemaName

</td><td>

Name of the database schema. Required when **type** is `SCHEMA`. Optional when **type** is `TABLE` or `COLUMN`.Data type: String

Default: None

</td></tr><tr><td>

classifications.asset\_identifier.tableName

</td><td>

Required when **type** is `TABLE` or `COLUMN`. Name of the table.Data type: String

Minimum length: 1

</td></tr><tr><td>

classifications.asset\_identifier.type

</td><td>

Required. Type of resource that the scan result applies to. The value determines which of the other **asset\_identifier** parameters apply.Valid values:

-   `IRI`: A resource that already exists in the catalog, identified by its IRI.
-   `DATABASE`: A database, identified by its location and name.
-   `SCHEMA`: A schema, identified by its database and name.
-   `TABLE`: A table, identified by its database, optional schema, and name.
-   `COLUMN`: A column, identified by its database, optional schema, table, and name.

Data type: String

</td></tr><tr><td>

classifications.detected\_types

</td><td>

Required. Classification types that the scan detected on the resource, such as `EMAIL`, `SSN`, or `PII`. Send the type names that your tool uses. Data Catalog stores them as sent and doesn't map them to other names.Data type: Array of Strings

Minimum: 1 item

Minimum length of each item: 1

</td></tr><tr><td>

classifications.scan\_timestamp

</td><td>

Required. Date and time of the scan.Data type: String

Format: ISO 8601 date and time in UTC, ending with Z. For example, `2026-01-15T10:30:00Z`. Time zone offsets such as +05:00 aren't accepted.

</td></tr><tr><td>

classifications.source\_vendor

</td><td>

Required. Name of the tool that ran the scan, such as `BigID`, `Varonis`, `ALTR`, or `Immuta`. Data Catalog shows results by this name, and a new result from the same tool replaces the tool's earlier result for the resource, so send the same name every time.The name is case-sensitive. For example, `BigID` and `bigid` are treated as two tools, so the same resource shows two separate results.

Data type: String

Minimum length: 1

</td></tr></tbody>
</table>### Headers

The following request and response headers apply to this HTTP action only, or apply to this action in a distinct way. For a list of general headers used in the REST API, see [Supported REST API headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Header|Description|
|------|-----------|
|Accept|Data format of the response body. Only supports **application/json**.|
|Content-Type|Data format of the request body. Only supports **application/json**.|
|Authorization|Credentials of the calling user, who must have the dc\_api\_public role. Supports basic authentication and OAuth.|

|Header|Description|
|------|-----------|
|Content-Type|Data format of the response body. Only supports **application/json**.|
|Retry-After|Number of seconds to wait before you send another request. Returned with status code 429 only.|
|X-RateLimit-Limit|Maximum number of requests allowed for the endpoint per hour.|
|X-RateLimit-Reset|Time at which the rate limit resets, in Unix time.|
|X-RateLimit-Rule|Sys\_id of the rate limit rule that applies to the endpoint, Data Classification API - Ingestion.|

### Status codes

The following status codes apply to this HTTP action. For a list of possible status codes used in the REST API, see [REST API HTTP response codes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

<table><thead><tr><th>

Status code

</th><th>

Description

</th></tr></thead><tbody><tr><td>

202

</td><td>

Accepted. The request was valid and the batch was queued for asynchronous processing.A 202 response doesn't mean that every scan result was accepted. Each one is validated on its own, and an invalid one is counted in **result.failed** without failing the request. Check the **result.failed** value in the response.

</td></tr><tr><td>

400

</td><td>

Bad Request. **classifications** is missing, isn't an array, is empty, or contains more than 100 items. The response body contains a `ValidationError` with the validation issues in **result.error.issues**.Possible issue messages include `classifications array cannot be empty` and `classifications array exceeds maximum limit of 100`.

</td></tr><tr><td>

401

</td><td id="entry-401-status-code">

Unauthorized. The user credentials are incorrect or have not been passed.

</td></tr><tr><td>

403

</td><td>

Forbidden. The calling user doesn't have the dc\_api\_public role.The platform usually returns this response before the request reaches the API, so the response body uses the standard ServiceNow error format instead of the **result** object. On instances that don't enforce the REST endpoint ACL, the API's own role check returns an `ApiError` instead:

`{"result": {"_type": "ApiError", "error": {"message": "Forbidden", "details": "Requires 'dc_api_public' role"}}}`

</td></tr><tr><td>

429

</td><td>

Too Many Requests. The endpoint exceeded its rate limit of 100 requests per hour. The limit applies to all users together and resets at the start of each hour.Wait for the number of seconds in the Retry-After response header before you retry. The response body uses the standard ServiceNow error format.

</td></tr><tr><td>

500

</td><td>

Internal server error. An unexpected error occurred. The response body contains an `ApiError` with the error message in **result.error.details**.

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

Location of the invalid field in the request.Data type: Array

</td></tr><tr><td>

result.error.message

</td><td>

Short summary of the error.Possible values:

-   `Invalid request`: Returned with a `ValidationError`.
-   `Forbidden`: Returned with an `ApiError` when the API's own role check fails.
-   `Not found`: Returned with an `ApiError` when nothing matches the request.
-   `Internal server error`: Returned with an `ApiError`.

Data type: String

</td></tr><tr><td>

result.failed

</td><td>

Number of scan results that were rejected because they failed validation or couldn't be written to the queue. To find out why a scan result failed, pass **result.requestId** to the Get logs endpoint.Data type: Number \(integer\)

</td></tr><tr><td>

result.requestId

</td><td>

Unique identifier of the batch. Pass it to the Get logs endpoint to find out why individual scan results failed.Log entries are created only for failures. A batch in which every scan result succeeded has no log entries, so the Get logs endpoint returns status code 404 for its request ID.

Data type: String

</td></tr><tr><td>

result.success

</td><td>

Number of scan results that passed validation and were written to the processing queue.Data type: Number \(integer\)

</td></tr><tr><td>

result.\_type

</td><td>

Type of error. Returned for error responses only.Possible values:

-   `ValidationError`: Returned with status code 400 when the request doesn't match the expected format.
-   `ApiError`: Returned for other API errors, such as status codes 404 and 500.

Data type: String

</td></tr></tbody>
</table>### Processing and resources that aren't in the catalog yet

The DCG Core - DC process Classification Queue scheduled job processes the queue about every 2 minutes, so results don't appear in Data Catalog immediately. The job is active by default. Each run works for up to 100 seconds, so a large batch can take several runs. Scan results that fail during processing are logged under the same request ID as the batch.

When a scan result refers to a resource that isn't in the catalog yet, the API holds the scan result and applies it when the resource is added. The DCG Core - DC process Classification Backlog scheduled job, which is active by default, retries held scan results every 5 hours. Held scan results are kept for 7 days by default, so results for a resource that's added after that are dropped.

A held scan result gets a log entry with the message `No matching catalog resource found`. The message means that the scan result is waiting for its resource, not that it was dropped.

To change how long held scan results and log entries are kept, set the sn\_dcg\_app.dc.purge\_retention\_days system property to a number of days from 1 through 90. A missing or invalid value uses the default of 7 days.

This endpoint is limited to 100 requests per hour, shared by all users. To enforce the limit, the Rate Limit for REST API plugin \(com.glide.rest.rate\_limit\) must be active.

### cURL request

The following example queues two scan results in one request. The first reports email and personal data in a column. The second reports personal data in a table that's identified without a schema. Both are accepted, so **success** is 2 and **failed** is 0.

```
curl "https://instance.servicenow.com/api/sn_dcg_app/v1/catalog/data-classification/ingestion" \
--request POST \
--header "Accept: application/json" \
--header "Content-Type: application/json" \
--user 'username':'password' \
--data '{
  "classifications": [
    {
      "asset_identifier": {
        "type": "COLUMN",
        "databaseLocation": "acme.snowflakecomputing.com",
        "databaseName": "SALES",
        "schemaName": "PUBLIC",
        "tableName": "CUSTOMERS",
        "columnName": "EMAIL"
      },
      "source_vendor": "Varonis",
      "scan_timestamp": "2026-01-15T10:30:00Z",
      "detected_types": ["PII", "EMAIL"]
    },
    {
      "asset_identifier": {
        "type": "TABLE",
        "databaseLocation": "acme.snowflakecomputing.com",
        "databaseName": "SALES",
        "tableName": "ORDERS"
      },
      "source_vendor": "Varonis",
      "scan_timestamp": "2026-01-15T10:30:00Z",
      "detected_types": ["PII"]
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
    "requestId": "3f2a9c1e7b4d4e0f9a8b6c5d4e3f2a1b"
  }
}
```

## Data Catalog Classification - POST /catalog/data-classification/\{sysClassName\}/\{sys\_id\}/classifications

Returns the classifications of a catalog resource and a page of its child resources, such as the columns of a table.

Call this endpoint to read the classifications that tools have sent for a resource and its immediate child resources, grouped by the tool that sent them. The endpoint uses POST because it takes a filter in the request body. It doesn't change any data.

Only the latest scan from each tool counts for a resource. Classifications from every source are returned, including those that Data Catalog collects itself, which are returned with the source names `Vault` and `Collector Scan`.

### URL format

Versioned URL: `/api/sn_dcg_app/{api_version}/catalog/data-classification/{sysClassName}/{sys_id}/classifications`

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

</td></tr><tr><td>

sys\_id

</td><td>

Sys\_id of the parent resource.Data type: String

Format: 32-character lowercase hexadecimal string

</td></tr><tr><td>

sysClassName

</td><td>

Name of the table that the parent resource is stored in, such as `sn_dcg_app_sf_database_table`. The value must match the Class field of the resource record.Data type: String

</td></tr></tbody>
</table>|Name|Description|
|----|-----------|
|None| |

<table class="rest_api_request_body"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

classifier

</td><td>

Classification type to filter the child resources by, such as `PII`. Only child resources with this type are returned.Data type: String

Default: None. Child resources aren't filtered by type.

</td></tr><tr><td>

limit

</td><td>

Maximum number of child resources to return.Data type: Number \(integer\)

Range: 1 through 100

Default: 30

</td></tr><tr><td>

offset

</td><td>

Number of child resources to skip, for pagination.Data type: Number \(integer\)

Minimum value: 0

Default: 0

</td></tr><tr><td>

relType

</td><td>

Required. Relationships to follow from the parent resource to its child resources. Each item names one relationship by its predicate IRI, such as `https://open-kos.org/schema/hasColumn`.Data type: Array of Objects

Minimum: 1 item

```
"relType": [
  {
    "relationshipType": "String"
  }
]
```

</td></tr><tr><td>

relType.relationshipType

</td><td>

Required. Predicate IRI of the relationship. The value to use depends on the type of the parent resource. The standard values are:-   `https://open-kos.org/schema/hasSchema`: From a database to its schemas.
-   `https://open-kos.org/schema/hasTable`: From a schema to its tables.
-   `https://open-kos.org/schema/hasColumn`: From a table to its columns.
-   `https://open-kos.org/ext/kos-servicenow/hasField`: From a ServiceNow table to its fields.

Some sources define their own relationships. The API accepts any valid URI and doesn't check it against a list.

Data type: String

Format: URI

</td></tr><tr><td>

source

</td><td>

Tool whose classifications to return for the child resources, such as `Varonis`.A value that matches no tool returns an empty page.

Data type: String

Default: The first tool in alphabetical order.

</td></tr></tbody>
</table>### Headers

The following request and response headers apply to this HTTP action only, or apply to this action in a distinct way. For a list of general headers used in the REST API, see [Supported REST API headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Header|Description|
|------|-----------|
|Accept|Data format of the response body. Only supports **application/json**.|
|Content-Type|Data format of the request body. Only supports **application/json**.|
|Authorization|Credentials of the calling user. Supports basic authentication and OAuth.|

|Header|Description|
|------|-----------|
|Content-Type|Data format of the response body. Only supports **application/json**.|

### Status codes

The following status codes apply to this HTTP action. For a list of possible status codes used in the REST API, see [REST API HTTP response codes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Status code|Description|
|-----------|-----------|
|200|Successful. The request was successfully processed.|
|400|Bad Request. **sysClassName** is empty, **sys\_id** isn't a valid sys\_id, **relType** is missing or empty, or **limit** or **offset** is out of range. The response body contains a `ValidationError` with the validation issues in **result.error.issues**.|
|401|Unauthorized. The user credentials are incorrect or have not been passed.|
|404|Not found. No resource matches **sys\_id**, or the resource isn't stored in the table named by **sysClassName**. The response body contains an `ApiError` with **result.error.message** set to `Not found`. **result.error.details** says which of the two applies.|
|500|Internal server error. An unexpected error occurred. The response body contains an `ApiError` with the error message in **result.error.details**.|

### Response body parameters \(JSON\)

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

result

</td><td>

Object that the platform places around the response body. Error responses from the API are wrapped in the same object. Errors that the platform returns, with status code 401, use the standard ServiceNow error format instead.Data type: Object

```
"result": {
  "childAssets": [Array],
  "error": {Object},
  "filterChildOptions": {Object},
  "_meta": {Object},
  "resource": {Object},
  "summary": {Object},
  "_type": "String"
}
```

</td></tr><tr><td>

result.childAssets

</td><td>

List of the child resources on this page, with their classifications from the tool in **filterChildOptions.selectedSource**.Data type: Array of Objects

```
"childAssets": [
  {
    "classifiers": [Array],
    "lastUpdated": "String",
    "name": "String",
    "source": "String",
    "sysClassName": "String",
    "sysId": "String",
    "typeLabel": "String"
  }
]
```

</td></tr><tr><td>

result.childAssets.classifiers

</td><td>

List of the classification types on the child resource.Data type: Array of Objects

```
"classifiers": [
  {
    "classifiedBy": "String",
    "classifiedOn": "String",
    "name": "String"
  }
]
```

</td></tr><tr><td>

result.childAssets.classifiers.classifiedBy

</td><td>

Who classified the resource with this type. Returned only when a value is recorded.Data type: String

</td></tr><tr><td>

result.childAssets.classifiers.classifiedOn

</td><td>

Date and time that the resource was classified with this type, or null for classifications that Data Catalog collects itself, such as from Vault.Data type: String

Format: ISO 8601 date and time in UTC, such as `2026-01-15T10:30:00Z`

</td></tr><tr><td>

result.childAssets.classifiers.name

</td><td>

Name of the classification type, such as `PII`.Data type: String

</td></tr><tr><td>

result.childAssets.lastUpdated

</td><td>

Date and time that the classifications of the child resource were last updated, in UTC.For results sent through the API, this value is the latest **classifiedOn** value of the resource's classifiers, or the scan time if none is recorded.

Data type: String

Format: ISO 8601 date and time

</td></tr><tr><td>

result.childAssets.name

</td><td>

Name of the child resource, such as `EMAIL`.Data type: String

</td></tr><tr><td>

result.childAssets.source

</td><td>

Tool that the classifications came from.Data type: String

</td></tr><tr><td>

result.childAssets.sysClassName

</td><td>

Name of the table that the child resource is stored in.Data type: String

</td></tr><tr><td>

result.childAssets.sysId

</td><td>

Sys\_id of the child resource.Data type: String

</td></tr><tr><td>

result.childAssets.typeLabel

</td><td>

Display name of the child resource's type, such as `Database Column`.Data type: String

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

Location of the invalid field in the request.Data type: Array

</td></tr><tr><td>

result.error.message

</td><td>

Short summary of the error.Possible values:

-   `Invalid request`: Returned with a `ValidationError`.
-   `Forbidden`: Returned with an `ApiError` when the API's own role check fails.
-   `Not found`: Returned with an `ApiError` when nothing matches the request.
-   `Internal server error`: Returned with an `ApiError`.

Data type: String

</td></tr><tr><td>

result.filterChildOptions

</td><td>

Filter values that apply to the child resources.Data type: Object

```
"filterChildOptions": {
  "classifiers": [Array],
  "selectedClassifier": "String",
  "selectedSource": "String",
  "sources": [Array]
}
```

</td></tr><tr><td>

result.filterChildOptions.classifiers

</td><td>

Classification types found on the child resources, which you can pass as **classifier**.Data type: Array of Strings

</td></tr><tr><td>

result.filterChildOptions.selectedClassifier

</td><td>

Classification type that the child resources were filtered by. Returned only when the **classifier** value in the request matches one of **filterChildOptions.classifiers**.Data type: String

</td></tr><tr><td>

result.filterChildOptions.selectedSource

</td><td>

Tool whose classifications are returned for the child resources.Data type: String

</td></tr><tr><td>

result.filterChildOptions.sources

</td><td>

Tools that have classifications for the child resources, in alphabetical order. You can pass any of them as **source**.Data type: Array of Strings

</td></tr><tr><td>

result.\_meta

</td><td>

Parent resource and pagination details.Data type: Object

```
"_meta": {
  "limit": Number,
  "nextPage": Number,
  "offset": Number,
  "returnedCount": Number,
  "sysId": "String",
  "table": "String",
  "totalCount": Number
}
```

</td></tr><tr><td>

result.\_meta.limit

</td><td>

Page size used for the request.Data type: Number \(integer\)

</td></tr><tr><td>

result.\_meta.nextPage

</td><td>

Value to pass as **offset** to get the next page, or null if there are no more child resources.Data type: Number \(integer\)

</td></tr><tr><td>

result.\_meta.offset

</td><td>

Number of child resources skipped.Data type: Number \(integer\)

</td></tr><tr><td>

result.\_meta.returnedCount

</td><td>

Number of child resources returned on this page.Data type: Number \(integer\)

</td></tr><tr><td>

result.\_meta.sysId

</td><td>

Sys\_id of the parent resource, from the request path.Data type: String

</td></tr><tr><td>

result.\_meta.table

</td><td>

Table name of the parent resource, from the request path.Data type: String

</td></tr><tr><td>

result.\_meta.totalCount

</td><td>

Total number of child resources that match the request.Data type: Number \(integer\)

</td></tr><tr><td>

result.resource

</td><td>

Parent resource.Data type: Object

```
"resource": {
  "name": "String",
  "sysClassName": "String",
  "sysId": "String",
  "type": "String"
}
```

</td></tr><tr><td>

result.resource.name

</td><td>

Name of the parent resource.Data type: String

</td></tr><tr><td>

result.resource.sysClassName

</td><td>

Name of the table that the parent resource is stored in.Data type: String

</td></tr><tr><td>

result.resource.sysId

</td><td>

Sys\_id of the parent resource.Data type: String

</td></tr><tr><td>

result.resource.type

</td><td>

Type of the parent resource.Possible values:

-   `DATABASE`
-   `SCHEMA`
-   `TABLE`
-   `COLUMN`

Data type: String

</td></tr><tr><td>

result.summary

</td><td>

Classifications of the parent resource itself, grouped by tool.Data type: Object

```
"summary": {
  "availableSources": [Array],
  "classifiersBySource": {Object},
  "selectedSource": "String"
}
```

</td></tr><tr><td>

result.summary.availableSources

</td><td>

Tools that have classifications for the parent resource.Data type: Array of Strings

</td></tr><tr><td>

result.summary.classifiersBySource

</td><td>

Classification types on the parent resource, keyed by tool name. Each value is an array of type names from the tool's latest scan.Data type: Object

</td></tr><tr><td>

result.summary.selectedSource

</td><td>

Tool selected for the parent resource.Data type: String

</td></tr><tr><td>

result.\_type

</td><td>

Type of error. Returned for error responses only.Possible values:

-   `ValidationError`: Returned with status code 400 when the request doesn't match the expected format.
-   `ApiError`: Returned for other API errors, such as status codes 404 and 500.

Data type: String

</td></tr></tbody>
</table>### cURL request

The following example returns the Varonis classifications of a table and its columns.

```
curl "https://instance.servicenow.com/api/sn_dcg_app/v1/catalog/data-classification/sn_dcg_app_sf_database_table/0123456789abcdef0123456789abcdef/classifications" \
--request POST \
--header "Accept: application/json" \
--header "Content-Type: application/json" \
--user 'username':'password' \
--data '{
  "relType": [
    { "relationshipType": "https://open-kos.org/schema/hasColumn" }
  ],
  "source": "Varonis",
  "limit": 30
}'
```

Response body.

```
{
  "result": {
    "_meta": {
      "table": "sn_dcg_app_sf_database_table",
      "sysId": "0123456789abcdef0123456789abcdef",
      "totalCount": 1,
      "returnedCount": 1,
      "offset": 0,
      "limit": 30,
      "nextPage": null
    },
    "resource": {
      "sysId": "0123456789abcdef0123456789abcdef",
      "name": "CUSTOMERS",
      "type": "TABLE",
      "sysClassName": "sn_dcg_app_sf_database_table"
    },
    "summary": {
      "selectedSource": "Varonis",
      "availableSources": ["Varonis"],
      "classifiersBySource": { "Varonis": ["PII"] }
    },
    "filterChildOptions": {
      "selectedSource": "Varonis",
      "sources": ["Snowflake", "Varonis"],
      "classifiers": ["EMAIL", "PII"]
    },
    "childAssets": [
      {
        "sysId": "456789abcdef0123456789abcdef0123",
        "sysClassName": "sn_dcg_app_kos_database_column",
        "name": "EMAIL",
        "typeLabel": "Database Column",
        "classifiers": [
          { "name": "PII", "classifiedOn": "2026-01-15T10:30:00Z" },
          { "name": "EMAIL", "classifiedOn": "2026-01-15T10:30:00Z" }
        ],
        "source": "Varonis",
        "lastUpdated": "2026-01-15T10:30:00Z"
      }
    ]
  }
}
```

