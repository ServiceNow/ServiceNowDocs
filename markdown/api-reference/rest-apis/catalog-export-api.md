---
title: Catalog Export API
description: The Catalog Export Scripted REST API exports a product catalog record, together with the records under it, as a signed JSON payload. Use it with the Catalog Import API to move catalog content between instances from a CI/CD pipeline instead of the user interface.Creates an export job for one root catalog record. The job runs asynchronously; use the returned job ID to check its status and get its data.Returns the state of an export job: Requested, In progress, or Completed. A job that failed returns an error instead of a state.Returns the exported records and their signature after an export job completes. Pass the returned payload to the Catalog Import API to load it into another instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/api-reference/rest-apis/catalog-export-api.html
release: brazil
product: REST APIs
classification: rest-apis
topic_type: concept
last_updated: "2026-12-09"
reading_time_minutes: 19
keywords: [catalog export, export entities, product catalog, CI/CD, payload signing]
breadcrumb: [REST API reference, API reference, API implementation and reference]
---

# Catalog Export API

The Catalog Export Scripted REST API exports a product catalog record, together with the records under it, as a signed JSON payload. Use it with the Catalog Import API to move catalog content between instances from a CI/CD pipeline instead of the user interface.

An export runs as a job. You create the job for one root record, poll the job until it's complete, and then get the exported data:

1.  [Catalog Export - POST /export](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/catalog-export-api.md) creates the export job and returns its ID.
2.  [Catalog Export - GET /export/job/\{job\_id\}/status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/catalog-export-api.md) returns the state of the job: Requested, In progress, or Completed.
3.  [Catalog Export - GET /export/job/\{job\_id\}/data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/catalog-export-api.md) returns the exported records and their signature after the job is complete.

To load the exported data into another instance, pass it to the [Catalog Import API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/catalog-import-api.md).

Use the versioned URL, which includes `/v1/`. The unversioned URL points to the default version, which isn't guaranteed to remain version 1.

## Access and authentication

This API is provided in the sn\_export\_entities scope. Requests must be authenticated and are subject to ACL authorization. All three endpoints require the sn\_export\_entities.export\_user role or the sn\_export\_entities.export\_import\_integrator role, which contains it.

The export runs as the calling user, never as the system. The caller's ACLs and domain rules apply to every record that the export reads, so a caller can't export data that they can't read in the user interface. A caller can check the status of and get data for only the jobs that they created, unless they have the admin role.

For an integration user that both exports and imports catalog content, assign the sn\_export\_entities.export\_import\_integrator role instead. This role contains sn\_export\_entities.export\_user and, when their applications are installed, the sn\_prd\_pm.product\_catalog\_admin, sn\_csm\_pricing.pricelist\_administrator, and sn\_csm\_ctxrul\_mgt.context\_rule\_administrator roles. Create the same integration user, with this role only, on both the source and the target instance.

## Exportable entity types

The **entityType** value in a request is the name of the table that the root record belongs to. The API exports only the entity types whose owning application has enabled API export. The following entity types are available:

-   sn\_prd\_pm\_product\_offering
-   sn\_prd\_pm\_product\_specification
-   sn\_prd\_pm\_service\_specification
-   sn\_prd\_pm\_product\_offering\_catalog
-   sn\_prd\_pm\_characteristic
-   sn\_prd\_pm\_uom
-   sn\_prd\_pm\_template
-   sn\_prd\_pm\_ra\_offering\_recommendation, when the offer recommendation plugin is active

A request for any other type, including pricing and context rule types, returns the error `UNKNOWN_ENTITY_TYPE`.

## What an export includes

Each job exports one root record and all of the records under it. The export fails as a whole, and nothing is exported, in these cases:

-   The root record and the records under it together exceed the limit set in the sn\_export\_entities.maximum\_record\_limit system property. The default limit is 25,000 records. The limit applies to every export on the instance, including exports from the user interface, so changing it affects them all. To export a hierarchy larger than the limit, find its child records through APIs that you can read, such as the Table API, and export each child as its own root. Import the children first, and then the parent.
-   The root record is a draft.

An export of one version of a record doesn't include its earlier versions. You choose which versions to export, for example only the latest published version. When you import several versions of the same record, import the lowest version first.

## Payload signing

By default, each export is signed with RS256 \(SHA256withRSA\) by using a private key held in a Key Management Framework \(KMF\) crypto module on the export instance. The import instance verifies the signature with the matching public key, which proves where the payload came from and that it didn't change in transit. The private key is never returned by any endpoint or written to the log.

Before you use the API, set up signing on the export instance and signature verification on each import instance. See [Set up signing for catalog export payloads](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/set-up-catalog-export-signing.md) and [Set up signature verification for catalog imports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/set-up-catalog-import-verification.md). If signing isn't set up when a job runs, the job fails and the status and data endpoints return the error `JOB_FAILED`.

The sn\_export\_entities.export\_import\_signature\_enabled system property controls payload signing. Depending on your instance configuration, you might be able to view and change this property. Signing is on unless the property is set to `false`:

-   When the property is `true`, which is recommended, each export is signed, and the data endpoint returns the **signature** object and signature headers.
-   When the property is `false`, the export is unsigned. The data endpoint returns only the **header** and **records** objects.

**Important:** Keep this property set to `true` in production, and set it to `false` only for testing. Set it the same way on the export instance and the import instance. If the export instance doesn't sign payloads but the import instance verifies them, every import fails with the error `SIGNATURE_REQUIRED`.

## Polling and rate limits

Each user can call each endpoint a limited number of times per hour. The limits apply to every role, including integration users.

|Endpoint|Requests per hour|
|--------|-----------------|
|POST /export|300|
|GET /export/job/\{job\_id\}/status|3,600|
|GET /export/job/\{job\_id\}/data|600|

A job usually completes in well under a minute. Poll the status endpoint about once every one to two minutes. Polling every few seconds uses up the status rate limit and returns status code 429.

Set a maximum number of polls or an overall time limit in your pipeline. A job can stay in the Requested state if the scheduler never picks it up. If the job is still Requested when the limit is reached, stop polling and handle the export as a failure.

## Job retention

Export jobs and their export files are removed automatically. Jobs in the Requested, Completed, or Error state are removed 7 days after they're created. Jobs in the In progress state are removed 1 month after they're created. After a job is removed, the status and data endpoints return the error `JOB_NOT_FOUND`, so get the export data within 7 days of creating the job. The same cleanup applies to export requests created in the user interface.

## Error responses

A 2xx status code always means success. A failed job is never reported with a 2xx status code. Errors return the following body, with a fixed, generic message for each error code:

```
{
  "error": {
    "code": "String",
    "message": "String"
  }
}
```

Authentication, role, inactive-endpoint, and rate-limit errors return the platform's own error body instead. Details such as table names, sys\_ids, and exception text are written to the server log only and are never returned to the caller.

**Parent Topic:**[REST API reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/api-rest.md)

## Catalog Export - POST /export

Creates an export job for one root catalog record. The job runs asynchronously; use the returned job ID to check its status and get its data.

The export job is created in the Requested state and runs as the calling user. Before the job is created, the endpoint checks that the caller can read the root record. Each request exports one root record and all of the records under it.

### URL format

Versioned URL: `/api/sn_export_entities/{api_version}/export`

Default URL: `/api/sn_export_entities/export`

### Supported request parameters

<table class="rest_api_path_parameters"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

api\_version

</td><td id="version-entry-RESTAPI">

Optional. Version of the endpoint to access. For example, `v1` or `v2`. Only specify this value to use an endpoint version other than the latest. Data type: String

</td></tr></tbody>
</table>|Name|Description|
|----|-----------|
|None| |

<table class="rest_api_request_body"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

entityType

</td><td>

Required. Name of the table that the root record belongs to, for example `sn_prd_pm_product_offering`. The entity type must be enabled for API export. See [Exportable entity types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/catalog-export-api.md).Data type: String

</td></tr><tr><td>

sysId

</td><td>

Required. Sys\_id of the root record to export.Data type: String

</td></tr></tbody>
</table>### Headers

The following request and response headers apply to this HTTP action only, or apply to this action in a distinct way. For a list of general headers used in the REST API, see [Supported REST API headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Header|Description|
|------|-----------|
|Content-Type|Data format of the request body. Supported value: `application/json`.|
|Accept|Data format of the response body. Only supports **application/json**.|

|Header|Description|
|------|-----------|
|None| |

### Status codes

The following status codes apply to this HTTP action. For a list of possible status codes used in the REST API, see [REST API HTTP response codes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

<table><thead><tr><th>

Status code

</th><th>

Description

</th></tr></thead><tbody><tr><td>

202

</td><td>

Accepted. The export job was created.

</td></tr><tr><td>

400

</td><td>

Bad Request. No export job was created. Possible error codes:-   `INVALID_REQUEST`: **entityType** or **sysId** is missing, the body isn't valid JSON, or the body contains the same top-level key more than once.
-   `INVALID_SYS_ID`: the **sysId** value isn't a valid sys\_id.
-   `UNKNOWN_ENTITY_TYPE`: the entity type doesn't exist or isn't enabled for API export. The response doesn't say which.

</td></tr><tr><td>

401

</td><td>

Unauthorized. Authentication is missing or invalid. The platform returns its own error body.

</td></tr><tr><td>

403

</td><td>

Forbidden. No export job was created. Possible causes:-   Error code `RECORD_NOT_READABLE`: the root record doesn't exist, or the caller can't read it. The response doesn't say which.
-   The caller doesn't have the sn\_export\_entities.export\_user role. The platform returns its own error body.

</td></tr><tr><td>

404

</td><td>

Not Found. The endpoint is inactive. The platform returns its own error body.

</td></tr><tr><td>

429

</td><td>

Too Many Requests. The caller exceeded the hourly rate limit for this endpoint. The platform returns its own error body and rate-limit headers, including `Retry-After`.

</td></tr><tr><td>

500

</td><td>

Internal Server Error. Error code `INTERNAL_ERROR`: an unexpected server exception occurred. The message includes the transaction ID.

</td></tr></tbody>
</table>### Response body parameters \(JSON\)

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

result.job\_id

</td><td>

Sys\_id of the export job. Pass this value to the status and data endpoints.Data type: String

</td></tr></tbody>
</table>### cURL request

The following example creates an export job for a product offering.

```
curl "https://instance.servicenow.com/api/sn_export_entities/v1/export" \
--request POST \
--header "Accept: application/json" \
--header "Content-Type: application/json" \
--data '{
  "entityType": "sn_prd_pm_product_offering",
  "sysId": "a1234b5678c9012d3456e7890f123456"
}' \
--user 'username':'password'
```

Response body. Use the returned job ID to poll the job status.

```
{
  "result": {
    "job_id": "b2345c6789d0123e4567f8901a234567"
  }
}
```

## Catalog Export - GET /export/job/\{job\_id\}/status

Returns the state of an export job: Requested, In progress, or Completed. A job that failed returns an error instead of a state.

Poll this endpoint about once every one to two minutes until the state is Completed, and then call [Catalog Export - GET /export/job/\{job\_id\}/status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/catalog-export-api.md). Set a maximum number of polls or a time limit, and treat a job that's still Requested at that limit as failed. For more information, see [Polling and rate limits](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/catalog-export-api.md).

Only the user who created the job, or a user with the admin role, can check its status.

### URL format

Versioned URL: `/api/sn_export_entities/{api_version}/export/job/{job_id}/status`

Default URL: `/api/sn_export_entities/export/job/{job_id}/status`

### Supported request parameters

<table class="rest_api_path_parameters"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

api\_version

</td><td id="version-entry-RESTAPI">

Optional. Version of the endpoint to access. For example, `v1` or `v2`. Only specify this value to use an endpoint version other than the latest. Data type: String

</td></tr><tr><td>

job\_id

</td><td>

Sys\_id of the export job, as returned in the **result.job\_id** parameter of the `POST /export` response.Data type: String

</td></tr></tbody>
</table>|Name|Description|
|----|-----------|
|None| |

|Name|Description|
|----|-----------|
|None| |

### Headers

The following request and response headers apply to this HTTP action only, or apply to this action in a distinct way. For a list of general headers used in the REST API, see [Supported REST API headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Header|Description|
|------|-----------|
|Accept|Data format of the response body. Supported value: `application/json`.|

|Header|Description|
|------|-----------|
|None| |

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

Bad Request. Error code `INVALID_SYS_ID`: the sys\_id or job\_id in the request isn't a valid sys\_id.

</td></tr><tr><td>

401

</td><td>

Unauthorized. Authentication is missing or invalid. The platform returns its own error body.

</td></tr><tr><td>

403

</td><td>

Forbidden. The caller doesn't have the sn\_export\_entities.export\_user role. The platform returns its own error body.

</td></tr><tr><td>

404

</td><td>

Not Found. Error code `JOB_NOT_FOUND`: the job doesn't exist, was created by another user and the caller isn't an admin, or was removed by the automatic cleanup. The response doesn't say which of these applies.The endpoint also returns a 404 in the platform's own error body when the endpoint is inactive.

</td></tr><tr><td>

422

</td><td>

Unprocessable Entity. The export job failed, and nothing was exported. Possible error codes:-   `SELECTION_TOO_LARGE`: the root record and all of the records under it exceed the export record limit. Export the child records first, each as its own root, and then the parent.
-   `DRAFT_RECORD_NOT_EXPORTABLE`: the root record is a draft.

</td></tr><tr><td>

429

</td><td>

Too Many Requests. The caller exceeded the hourly rate limit for this endpoint. The platform returns its own error body and rate-limit headers, including `Retry-After`.

</td></tr><tr><td>

500

</td><td>

Internal Server Error. A server-side fault occurred. Possible error codes:-   `JOB_FAILED`: the export job failed for a reason other than those listed for status code 422, for example because payload signing isn't set up on the instance. The cause is written to the server log only.
-   `JOB_LOOKUP_FAILED`: the job record couldn't be read.
-   `INTERNAL_ERROR`: an unexpected server exception occurred. The message includes the transaction ID.

</td></tr></tbody>
</table>### Response body parameters \(JSON\)

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

result.state

</td><td>

Current state of the export job.Possible values:

-   Requested: the job was created and is waiting to run.
-   In progress: the job is running.
-   Completed: the job finished, and its data is ready to get.

Data type: String

</td></tr></tbody>
</table>### cURL request

The following example checks the status of an export job.

```
curl "https://instance.servicenow.com/api/sn_export_entities/v1/export/job/b2345c6789d0123e4567f8901a234567/status" \
--request GET \
--header "Accept: application/json" \
--user 'username':'password'
```

Response body. The job is complete, so its data is ready.

```
{
  "result": {
    "state": "Completed"
  }
}
```

## Catalog Export - GET /export/job/\{job\_id\}/data

Returns the exported records and their signature after an export job completes. Pass the returned payload to the Catalog Import API to load it into another instance.

Call this endpoint after [Catalog Export - GET /export/job/\{job\_id\}/status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/catalog-export-api.md) returns Completed. If the job isn't complete yet, the endpoint returns status code 409.

Before returning data, the endpoint checks that every record in the export is in a domain that the caller can see. If any record is outside those domains, the endpoint returns no data. Records aren't filtered out, because a partial hierarchy would import as a broken one.

The signature covers the **header** and **records** objects exactly as returned. Send the response body unchanged to [Catalog Import - POST /catalog\_import/import](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/catalog-import-api.md), or the import instance rejects the signature. To set up signing, see [Set up signing for catalog export payloads](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/set-up-catalog-export-signing.md).

Get the data within 7 days of creating the job. After that, the job is removed and this endpoint returns status code 404.

### URL format

Versioned URL: `/api/sn_export_entities/{api_version}/export/job/{job_id}/data`

Default URL: `/api/sn_export_entities/export/job/{job_id}/data`

### Supported request parameters

<table class="rest_api_path_parameters"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

api\_version

</td><td id="version-entry-RESTAPI">

Optional. Version of the endpoint to access. For example, `v1` or `v2`. Only specify this value to use an endpoint version other than the latest. Data type: String

</td></tr><tr><td>

job\_id

</td><td>

Sys\_id of the export job, as returned in the **result.job\_id** parameter of the `POST /export` response.Data type: String

</td></tr></tbody>
</table>|Name|Description|
|----|-----------|
|None| |

|Name|Description|
|----|-----------|
|None| |

### Headers

The following request and response headers apply to this HTTP action only, or apply to this action in a distinct way. For a list of general headers used in the REST API, see [Supported REST API headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Header|Description|
|------|-----------|
|Accept|Data format of the response body. Supported value: `application/json`.|

|Header|Description|
|------|-----------|
|X-Signature|Base64-encoded signature of the payload. Same value as **signature.value** in the response body. Not returned when payload signing is turned off.|
|X-Signature-Alg|Signing algorithm. Same value as **signature.alg** in the response body. Not returned when payload signing is turned off.|
|X-Signature-Kid|Key ID of the signing key. Same value as **signature.kid** in the response body. Not returned when payload signing is turned off.|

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

Bad Request. Error code `INVALID_SYS_ID`: the sys\_id or job\_id in the request isn't a valid sys\_id.

</td></tr><tr><td>

401

</td><td>

Unauthorized. Authentication is missing or invalid. The platform returns its own error body.

</td></tr><tr><td>

403

</td><td>

Forbidden. Possible causes:-   Error code `DOMAIN_SCOPE_VIOLATION`: the export contains a record outside the domains that the caller can see. No data is returned. The status endpoint still reports the job as Completed.
-   The caller doesn't have the sn\_export\_entities.export\_user role. The platform returns its own error body.

</td></tr><tr><td>

404

</td><td>

Not Found. Error code `JOB_NOT_FOUND`: the job doesn't exist, was created by another user and the caller isn't an admin, or was removed by the automatic cleanup. The response doesn't say which of these applies.The endpoint also returns a 404 in the platform's own error body when the endpoint is inactive.

</td></tr><tr><td>

409

</td><td>

Conflict. Error code `JOB_IN_PROGRESS`: the job hasn't completed yet. Check the job status, and try again when it's Completed.

</td></tr><tr><td>

422

</td><td>

Unprocessable Entity. The export job failed, and nothing was exported. Possible error codes:-   `SELECTION_TOO_LARGE`: the root record and all of the records under it exceed the export record limit. Export the child records first, each as its own root, and then the parent.
-   `DRAFT_RECORD_NOT_EXPORTABLE`: the root record is a draft.

</td></tr><tr><td>

429

</td><td>

Too Many Requests. The caller exceeded the hourly rate limit for this endpoint. The platform returns its own error body and rate-limit headers, including `Retry-After`.

</td></tr><tr><td>

500

</td><td>

Internal Server Error. A server-side fault occurred. Possible error codes:-   `JOB_FAILED`: the export job failed for a reason other than those listed for status code 422, for example because payload signing isn't set up on the instance. The cause is written to the server log only.
-   `JOB_LOOKUP_FAILED`: the job record couldn't be read.
-   `INTERNAL_ERROR`: an unexpected server exception occurred. The message includes the transaction ID.

</td></tr><tr><td>

500

</td><td>

Internal Server Error. Error code `NO_EXPORT_FILE`: the job is Completed but has no export file.

</td></tr></tbody>
</table>### Response body parameters \(JSON\)

Unlike the other Catalog Export API endpoints, this endpoint returns the payload at the top level of the response body, without a **result** wrapper.

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

header

</td><td>

Metadata about the export.Data type: Object

```
"header": {
  "entity_type": "String",
  "exported_at": "String",
  "exported_by": "String",
  "format_version": "String",
  "job_id": "String",
  "record_count": Number,
  "root": {Object},
  "source_instance": "String"
}
```

</td></tr><tr><td>

header.entity\_type

</td><td>

Name of the table that the root record belongs to.Data type: String

</td></tr><tr><td>

header.exported\_at

</td><td>

Date and time that the export ran.Data type: String

</td></tr><tr><td>

header.exported\_by

</td><td>

Sys\_id of the user who ran the export.Data type: String

</td></tr><tr><td>

header.format\_version

</td><td>

Version of the payload format. Currently `"1"`.Data type: String

</td></tr><tr><td>

header.job\_id

</td><td>

Sys\_id of the export job.Data type: String

</td></tr><tr><td>

header.record\_count

</td><td>

Total number of records exported.Data type: Number

</td></tr><tr><td>

header.root

</td><td>

Root record of the export.Data type: Object

```
"root": {
  "sys_id": "String",
  "table": "String"
}
```

</td></tr><tr><td>

header.root.sys\_id

</td><td>

Sys\_id of the root record.Data type: String

</td></tr><tr><td>

header.root.table

</td><td>

Name of the table that the root record belongs to.Data type: String

</td></tr><tr><td>

header.source\_instance

</td><td>

Name of the instance that the export ran on.Data type: String

</td></tr><tr><td>

records

</td><td>

Exported records, with one element for each root record. Each element is an object keyed by table name. Each key holds an array of rows from that table, with the field values of each row. The format of each field value, such as a reference field, depends on the configuration of the export instance. System fields \(sys\_\*\) aren't included. A table with no records in the hierarchy gets one placeholder row whose coalesce fields are empty strings.Data type: Array of Objects

</td></tr><tr><td>

signature

</td><td>

Signature of the **header** and **records** objects. Not returned when payload signing is turned off.Data type: Object

```
"signature": {
  "alg": "String",
  "kid": "String",
  "value": "String"
}
```

</td></tr><tr><td>

signature.alg

</td><td>

Signing algorithm. Always `RS256`.Data type: String

</td></tr><tr><td>

signature.kid

</td><td>

Key ID of the signing key on the export instance. The import instance uses this value to find the public key that verifies the signature.Data type: String

</td></tr><tr><td>

signature.value

</td><td>

Base64-encoded signature.Data type: String

</td></tr></tbody>
</table>### cURL request

The following example gets the data for a completed export job.

```
curl "https://instance.servicenow.com/api/sn_export_entities/v1/export/job/b2345c6789d0123e4567f8901a234567/data" \
--request GET \
--header "Accept: application/json" \
--user 'username':'password'
```

Response body, abbreviated.

```
{
  "header": {
    "format_version": "1",
    "job_id": "b2345c6789d0123e4567f8901a234567",
    "source_instance": "acme-dev",
    "entity_type": "sn_prd_pm_product_offering",
    "root": {
      "table": "sn_prd_pm_product_offering",
      "sys_id": "a1234b5678c9012d3456e7890f123456"
    },
    "exported_at": "2026-12-10 08:00:00",
    "exported_by": "c3456d7890e1234f5678a9012b345678",
    "record_count": 3
  },
  "records": [
    {
      "sn_prd_pm_product_offering": [
        {}
      ]
    }
  ],
  "signature": {
    "alg": "RS256",
    "kid": "acme-dev-signing-key",
    "value": "dGhpcyBpcyBhbiBleGFtcGxlIHNpZ25hdHVyZQ=="
  }
}
```

