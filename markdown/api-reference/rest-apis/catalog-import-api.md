---
title: Catalog Import API
description: The Catalog Import Scripted REST API imports a signed payload from the Catalog Export API into the target instance and reports the outcome of each record. Use it in a CI/CD pipeline to move catalog content between instances without the user interface.Validates and imports one signed Catalog Export API payload into the instance, and returns the outcome of each row.Returns the rows that a Catalog Import API import staged, one page at a time.Returns the warning, error, and fatal log entries of a Catalog Import API import, one page at a time.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/api-reference/rest-apis/catalog-import-api.html
release: brazil
product: REST APIs
classification: rest-apis
topic_type: concept
last_updated: "2026-12-09"
reading_time_minutes: 21
keywords: [catalog import, product catalog, CI/CD, signature verification, import set]
breadcrumb: [REST API reference, API reference, API implementation and reference]
---

# Catalog Import API

The Catalog Import Scripted REST API imports a signed payload from the Catalog Export API into the target instance and reports the outcome of each record. Use it in a CI/CD pipeline to move catalog content between instances without the user interface.

The import runs synchronously. It uses the existing Catalog Import data source and transform, so records are matched and written the same way as an import from the user interface. The API provides these endpoints:

-   [Catalog Import - POST /catalog\_import/import](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/catalog-import-api.md) validates and imports one payload and returns the outcome of each row.
-   [Catalog Import - GET /catalog\_import/dataset/\{import\_set\_id\}](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/catalog-import-api.md) returns the rows that an import staged.
-   [Catalog Import - GET /catalog\_import/importlog/\{import\_set\_id\}](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/catalog-import-api.md) returns the warnings and errors that an import logged.

Use the versioned URL, which includes `/v1/`. The unversioned URL points to the default version, which isn't guaranteed to remain version 1.

## Moving catalog content between instances

A pipeline that moves one catalog record from a source instance to a target instance usually follows these steps:

1.  On the source instance, create an export job with the [Catalog Export API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/catalog-export-api.md).
2.  Poll the export job status until it's Completed or returns an error.
3.  Get the export data.
4.  On the target instance, send the export data to the import endpoint without changing it, so that the signature still verifies.
5.  Check the **summary** and **rows** in the import response. To troubleshoot, get the import log.

## Access and authentication

This API is provided in the sn\_prd\_pm scope. Requests must be authenticated and are subject to ACL authorization.

-   The import endpoint requires the sn\_prd\_pm.product\_catalog\_admin role or the sn\_export\_entities.export\_import\_integrator role, which contains it.
-   The dataset and import log endpoints require the sn\_prd\_pm.product\_catalog\_manager role. A caller with this role can read only the imports that they ran. A caller with the sn\_prd\_pm.product\_catalog\_admin role or the sn\_export\_entities.export\_import\_integrator role can read any import that the Catalog Import API ran.

For an integration user that both exports and imports catalog content, assign the sn\_export\_entities.export\_import\_integrator role. It contains the roles needed for export and import across products, pricing, and rules. Create the same integration user, with this role only, on both the source and the target instance.

## Signature verification

By default, the import instance accepts only payloads signed by an export instance that it trusts. It verifies the RS256 signature in the payload against the public key registered for the signing key ID in the sn\_prd\_pm.catalog\_transfer.trusted\_signing\_keys system property. Verification fails closed: if the key ID isn't registered, or the property is empty or not valid JSON, the import is rejected and nothing is written.

To register an export instance as trusted, see [Set up signature verification for catalog imports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/set-up-catalog-import-verification.md).

The sn\_export\_entities.export\_import\_signature\_enabled system property on the import instance controls signature verification. Depending on your instance configuration, you might be able to view and change this property. Verification is on unless the property is set to `false`:

-   When the property is `true`, which is recommended, the import instance verifies every payload and rejects any payload without a valid signature.
-   When the property is `false`, the import instance doesn't verify signatures and accepts unsigned payloads.

**Important:** Keep this property set to `true` in production, and set it to `false` only for testing. Never set it to `false` on an import instance that accepts payloads from sources you don't control. Set it the same way on the export instance and the import instance.

## Payload validation and limits

The API validates the whole payload before it writes anything. If any check fails, the request returns an error and the instance is left unchanged. The following system properties set the size limits. An invalid property value falls back to its default.

<table id="table_catalog_import_limits"><thead><tr><th>

System property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_prd\_pm.catalog\_transfer.max\_records

</td><td>

Maximum number of records in one payload.Default: 1000

Maximum value: 5000

</td></tr><tr><td>

sn\_prd\_pm.catalog\_transfer.max\_payload\_bytes

</td><td>

Maximum size of the request body.Unit: Bytes

Default: 2097152 \(2 MB\)

</td></tr><tr><td>

sn\_prd\_pm.catalog\_transfer.max\_concurrent\_per\_user

</td><td>

Maximum number of imports that one user can run at the same time.Default: 1

</td></tr></tbody>
</table>Each root record is staged as one row, and a staged row can't exceed 12,000 characters. If a root record is too large, import its child records first. The request body can't be nested more than 20 levels deep.

## Domain separation

Every import call runs in the session domain of the integration user. The API doesn't accept a domain parameter, so all reads and writes happen in that domain, and imported records always land in it.

When domain separation is active, a root record whose domain isn't the session domain isn't imported. It's reported in the response with the code `DOMAIN_MISMATCH` and counted in **summary.domain\_mismatch**. The other root records still import.

To import catalog content for several domains:

-   Use one integration user for each domain.
-   Import one domain after another.
-   Fail the pipeline step for a domain when **summary.domain\_mismatch** isn't 0.

## Rate limits and concurrent imports

Each user can run one import at a time by default. A new import while another is running returns status code 429 with the error code `IMPORT_IN_PROGRESS`. When a pipeline imports several entities, run the imports one after another.

Each user can also call each endpoint a limited number of times per hour.

|Endpoint|Requests per hour|
|--------|-----------------|
|POST /catalog\_import/import|120|
|GET /catalog\_import/dataset/\{import\_set\_id\}|600|
|GET /catalog\_import/importlog/\{import\_set\_id\}|600|

## Re-running an import and record IDs

Records are matched to existing records on the target instance by their coalesce keys. If you import the same payload again while the matched records are still drafts, the import updates or ignores them and doesn't create duplicates.

Sys\_ids aren't preserved: an imported record gets a new sys\_id on the target instance. The response returns the target sys\_id of every inserted or updated row, so you can build a map from source sys\_ids to target sys\_ids.

When you import several versions of the same record, import the lowest version first. The import keeps the source version numbers. A version created locally on the target instance can conflict with an imported version number.

## Error responses

A 2xx status code always means that the transform ran. Errors return the following body, with a fixed message for each error code. The optional **details** array, capped at 100 entries, lists what to fix, such as tables or fields, and never contains sys\_ids.

```
{
  "error": {
    "code": "String",
    "message": "String",
    "details": [Array]
  }
}
```

Authentication, role, and rate-limit errors return the platform's own error body instead.

**Parent Topic:**[REST API reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/api-rest.md)

## Catalog Import - POST /catalog\_import/import

Validates and imports one signed Catalog Export API payload into the instance, and returns the outcome of each row.

The endpoint first verifies the payload's signature and validates the whole payload. If any check fails, it returns an error and writes nothing. It then stages one row for each root record in a new import set on the Catalog Import data source and runs the transform before it responds.

A 200 response means the transform ran, not that every row imported. A row whose business rule or publish step fails is reported with the outcome `error` while the other rows still import. Always check **result.summary** and **result.rows**.

The import runs in the caller's session domain. For details, see [Domain separation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/catalog-import-api.md).

### URL format

Versioned URL: `/api/sn_prd_pm/{api_version}/catalog_import/import`

Default URL: `/api/sn_prd_pm/catalog_import/import`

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

Send the body returned by `GET /export/job/{job_id}/data` exactly as returned. The import also accepts **header** and **records** inside a **data** object, but **signature** must always be at the top level. A body wrapped in a **result** object is rejected.

<table class="rest_api_request_body"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

header

</td><td>

Required. The **header** object from the `GET /export/job/{job_id}/data` response, unchanged. Its **format\_version** must be `"1"`.Data type: Object

</td></tr><tr><td>

records

</td><td>

Required. The **records** array from the `GET /export/job/{job_id}/data` response, unchanged.Data type: Array of Objects

Maximum number of records: set by the sn\_prd\_pm.catalog\_transfer.max\_records system property. Default: 1000.

</td></tr><tr><td>

signature

</td><td>

Required unless signature verification is turned off on this instance. The **signature** object from the `GET /export/job/{job_id}/data` response, unchanged. The signature is verified over the **header** and **records** objects, so any change to them causes verification to fail.Data type: Object

```
"signature": {
  "alg": "String",
  "kid": "String",
  "value": "String"
}
```

</td></tr></tbody>
</table>### Headers

The following request and response headers apply to this HTTP action only, or apply to this action in a distinct way. For a list of general headers used in the REST API, see [Supported REST API headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Header|Description|
|------|-----------|
|Accept|Data format of the response body. Supported value: `application/json`.|
|Content-Type|Data format of the request body. Supported value: `application/json`.|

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

Bad Request. Nothing was written. Possible error codes:-   `INVALID_REQUEST`: the body isn't a JSON object, doesn't contain **header** and **records** \(for example, because it's wrapped in a **result** object\), or is nested more than 20 levels deep.
-   `INVALID_PAYLOAD`: catalog preprocessing rejected the records.
-   `SIGNATURE_REQUIRED`: the body has no **signature** object.
-   `UNSUPPORTED_FORMAT_VERSION`: **header.format\_version** isn't `"1"`.
-   `TABLE_NOT_ALLOWED`: a table in the payload can't be imported. **details** lists the tables.
-   `INVALID_FIELD`: a field doesn't exist on its table or can't be imported. **details** lists each table and field.
-   `MISSING_DEPENDENCY`: a referenced record isn't in the payload or on the instance. **details** lists the table and coalesce key.
-   `ROW_TOO_LARGE`: a root record's staged row exceeds 12,000 characters. Import its child records first.

</td></tr><tr><td>

401

</td><td>

Unauthorized. Authentication is missing or invalid. The platform returns its own error body.

</td></tr><tr><td>

403

</td><td>

Forbidden. Nothing was written. Possible causes:-   Error code `SIGNATURE_INVALID`: the signature failed verification. **details\[0\].reason** gives the reason:
    -   `ALG_NOT_ALLOWED`: **signature.alg** isn't RS256.
    -   `KID_NOT_TRUSTED`: the key ID isn't registered as trusted on this instance.
    -   `BAD_SIGNATURE`: the signature value is missing or doesn't match the payload.
    -   `VERIFY_ERROR`: the verification failed because of an error in the crypto module.
-   Error code `WRITE_NOT_PERMITTED`: the caller can't create or write a table, field, or matched record. **details** lists the table, field, or coalesce key.
-   The caller doesn't have the sn\_prd\_pm.product\_catalog\_admin role or the sn\_export\_entities.export\_import\_integrator role. The platform returns its own error body.

</td></tr><tr><td>

413

</td><td>

Payload Too Large. Nothing was written. Possible error codes:-   `TOO_MANY_RECORDS`: the payload has more records than the sn\_prd\_pm.catalog\_transfer.max\_records system property allows.
-   `PAYLOAD_TOO_LARGE`: the body is larger than the sn\_prd\_pm.catalog\_transfer.max\_payload\_bytes system property allows.

</td></tr><tr><td>

429

</td><td>

Too Many Requests. Possible causes:-   Error code `IMPORT_IN_PROGRESS`: the caller already has the maximum number of imports running. The import set created for this request is cancelled.
-   The caller exceeded the hourly rate limit. The platform returns its own error body and a `Retry-After` header.

</td></tr><tr><td>

500

</td><td>

Internal Server Error. Error code `INTERNAL_ERROR`: an unexpected server error occurred. Re-running the import is safe. When an import set was created, the response includes it, and it's cancelled.

</td></tr></tbody>
</table>### Response body parameters \(JSON\)

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

result.import\_set

</td><td>

Sys\_id of the import set created for this import. Pass this value to the dataset and import log endpoints.Data type: String

</td></tr><tr><td>

result.summary

</td><td>

Counts of row outcomes for this import.Data type: Object

```
"summary": {
  "domain_mismatch": Number,
  "error": Number,
  "ignored": Number,
  "ignored_unchanged": Number,
  "inserted": Number,
  "publish_failed": Number,
  "total": Number,
  "updated": Number
}
```

</td></tr><tr><td>

result.summary.domain\_mismatch

</td><td>

Number of root records skipped because their domain isn't the session domain. These rows are also counted in **ignored**.Data type: Number

</td></tr><tr><td>

result.summary.error

</td><td>

Number of rows with the outcome `error`, including rows counted in **publish\_failed**.Data type: Number

</td></tr><tr><td>

result.summary.ignored

</td><td>

Number of rows with the outcome `ignored`.Data type: Number

</td></tr><tr><td>

result.summary.ignored\_unchanged

</td><td>

Number of rows ignored because the matched record already had the same values.Data type: Number

</td></tr><tr><td>

result.summary.inserted

</td><td>

Number of rows that created new records.Data type: Number

</td></tr><tr><td>

result.summary.publish\_failed

</td><td>

Number of rows whose publish step failed or whose update a business rule rejected. These rows are also counted in **error**.Data type: Number

</td></tr><tr><td>

result.summary.total

</td><td>

Total number of rows in the import.Data type: Number

</td></tr><tr><td>

result.summary.updated

</td><td>

Number of rows that updated existing records.Data type: Number

</td></tr><tr><td>

result.rows

</td><td>

Outcome of each staged row, one entry for each root record.Data type: Array of Objects

```
"rows": [
  {
    "code": "String",
    "outcome": "String",
    "reason": "String",
    "reasons": [Array],
    "row": Number,
    "target_sys_id": "String",
    "target_table": "String"
  }
]
```

</td></tr><tr><td>

result.rows.code

</td><td>

Code for the outcome. Same as the **code** of the first entry in **reasons**. Not returned for a row that has no reason and wasn't ignored or in error.The list of codes is open. Possible values include:

-   `DOMAIN_MISMATCH`: the root record's domain isn't the session domain, so it wasn't imported.
-   `IGNORED_UNCHANGED`: the row was ignored and no reason was logged, usually because the matched record already had the same values.
-   `PUBLISH_FAILED`: the record's publish step failed.
-   `TRANSFORM_ERROR`: the row ended in error and no reason was logged.
-   `UPDATE_REJECTED`: a business rule rejected the update.
-   Other upper-case codes that the Catalog Import transform logs for the row.

Data type: String

</td></tr><tr><td>

result.rows.outcome

</td><td>

Result for the row.Possible values:

-   inserted
-   updated
-   ignored
-   error

Data type: String

</td></tr><tr><td>

result.rows.reason

</td><td>

Message that explains the outcome. Same as the **reason** of the first entry in **reasons**.Data type: String

</td></tr><tr><td>

result.rows.reasons

</td><td>

Every reason logged for the row: first the comment on the staged row, then the import log entries for the row, oldest first. Returned only when the row has at least one reason.Data type: Array of Objects

```
"reasons": [
  {
    "code": "String",
    "reason": "String"
  }
]
```

</td></tr><tr><td>

result.rows.reasons.code

</td><td>

Code for the reason.Data type: String

</td></tr><tr><td>

result.rows.reasons.reason

</td><td>

Text of the reason.Data type: String

</td></tr><tr><td>

result.rows.row

</td><td>

Zero-based position of the root record in the **records** array of the request. Roots from another domain keep their original position, so the numbers aren't renumbered.Data type: Number

</td></tr><tr><td>

result.rows.target\_sys\_id

</td><td>

Sys\_id of the record on this instance. Always set for inserted and updated rows. Use it to map source sys\_ids to target sys\_ids, because sys\_ids aren't preserved on import.Data type: String

</td></tr><tr><td>

result.rows.target\_table

</td><td>

Name of the table that the row was imported into.Data type: String

</td></tr><tr><td>

result.messages

</td><td>

Log entries for the import that aren't tied to a specific row. When the transform reports an error but some rows were processed, this array includes a `TRANSFORM_ERROR` entry.Data type: Array of Objects

```
"messages": [
  {
    "code": "String",
    "reason": "String"
  }
]
```

</td></tr><tr><td>

result.messages.code

</td><td>

Code for the log entry.Data type: String

</td></tr><tr><td>

result.messages.reason

</td><td>

Text of the log entry.Data type: String

</td></tr></tbody>
</table>### cURL request

The following example imports a payload saved from the export data endpoint. The file `payload.json` contains the response body exactly as the export returned it. Sending the file with `--data-binary` keeps its bytes unchanged.

```
curl "https://instance.servicenow.com/api/sn_prd_pm/v1/catalog_import/import" \
--request POST \
--header "Accept: application/json" \
--header "Content-Type: application/json" \
--data-binary @payload.json \
--user 'username':'password'
```

Response body. One root record was inserted.

```
{
  "result": {
    "import_set": "d4567e8901f2345a6789b0123c456789",
    "summary": {
      "total": 1,
      "inserted": 1,
      "updated": 0,
      "ignored": 0,
      "error": 0,
      "publish_failed": 0,
      "domain_mismatch": 0,
      "ignored_unchanged": 0
    },
    "rows": [
      {
        "row": 0,
        "outcome": "inserted",
        "target_table": "sn_prd_pm_product_offering",
        "target_sys_id": "e5678f9012a3456b7890c1234d567890"
      }
    ],
    "messages": []
  }
}
```

## Catalog Import - GET /catalog\_import/dataset/\{import\_set\_id\}

Returns the rows that a Catalog Import API import staged, one page at a time.

Use this endpoint to audit or troubleshoot an import without access to the user interface. Rows are returned in the order that they were staged. For the outcome of each row, see the response of [Catalog Import - POST /catalog\_import/import](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/catalog-import-api.md).

A caller with the sn\_prd\_pm.product\_catalog\_manager role can read only the imports that they ran. A caller with the sn\_prd\_pm.product\_catalog\_admin role or the sn\_export\_entities.export\_import\_integrator role can read any import that the Catalog Import API ran. Imports run from the user interface can't be read with this endpoint.

The request runs in the caller's session domain.

### URL format

Versioned URL: `/api/sn_prd_pm/{api_version}/catalog_import/dataset/{import_set_id}`

Default URL: `/api/sn_prd_pm/catalog_import/dataset/{import_set_id}`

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

import\_set\_id

</td><td>

Sys\_id of the import set, as returned in the **result.import\_set** parameter of the `POST /catalog_import/import` response.Data type: String

</td></tr></tbody>
</table><table class="rest_api_query_parameters"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sysparm\_limit

</td><td>

Maximum number of items to return in one page. Values greater than the maximum return the maximum.Data type: Number

Minimum value: 1

Maximum value: 1000

Default: 100

</td></tr><tr><td>

sysparm\_offset

</td><td>

Number of items to skip before the first item returned. To get the next page, pass the **result.next\_offset** value from the previous response.Data type: Number

Minimum value: 0

Default: 0

</td></tr></tbody>
</table>|Name|Description|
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

Bad Request. Possible error codes:-   `INVALID_SYS_ID`: the **import\_set\_id** value isn't a valid sys\_id.
-   `INVALID_REQUEST`: the **sysparm\_limit** value isn't a positive integer, or the **sysparm\_offset** value isn't a non-negative integer. Repeating the **sysparm\_limit** parameter also returns this error.

</td></tr><tr><td>

401

</td><td>

Unauthorized. Authentication is missing or invalid. The platform returns its own error body.

</td></tr><tr><td>

403

</td><td>

Forbidden. The caller doesn't have the sn\_prd\_pm.product\_catalog\_manager role or a role that contains it. The platform returns its own error body.

</td></tr><tr><td>

404

</td><td>

Not Found. Error code `NOT_FOUND`: the import set doesn't exist, wasn't created by the Catalog Import API, or belongs to another user and the caller doesn't have the sn\_prd\_pm.product\_catalog\_admin role. The response doesn't say which of these applies.

</td></tr><tr><td>

429

</td><td>

Too Many Requests. The caller exceeded the hourly rate limit for this endpoint. The platform returns its own error body and rate-limit headers, including `Retry-After`.

</td></tr><tr><td>

500

</td><td>

Internal Server Error. Error code `INTERNAL_ERROR`: an unexpected server error occurred.

</td></tr></tbody>
</table>### Response body parameters \(JSON\)

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

result.rows

</td><td>

Staged rows of the import, one for each root record.Data type: Array of Objects

```
"rows": [
  {
    "data": {Object},
    "row": Number
  }
]
```

</td></tr><tr><td>

result.rows.data

</td><td>

Data staged for the root record, as submitted in the import request. If the staged data isn't valid JSON, the value is returned as a string. Null if no data was staged.Data type: Object or String

</td></tr><tr><td>

result.rows.row

</td><td>

Zero-based position of the row in the import, matching **result.rows.row** in the import response.Data type: Number

</td></tr><tr><td>

result.total

</td><td>

Total number of items that match the request, across all pages.Data type: Number

</td></tr><tr><td>

result.next\_offset

</td><td>

Value to pass in the **sysparm\_offset** parameter to get the next page. Null on the last page.Data type: Number

</td></tr></tbody>
</table>### cURL request

The following example gets the first page of staged rows for an import.

```
curl "https://instance.servicenow.com/api/sn_prd_pm/v1/catalog_import/dataset/d4567e8901f2345a6789b0123c456789?sysparm_limit=100&sysparm_offset=0" \
--request GET \
--header "Accept: application/json" \
--user 'username':'password'
```

Response body, abbreviated. The import staged one row, so there is no next page.

```
{
  "result": {
    "rows": [
      {
        "row": 0,
        "data": {}
      }
    ],
    "total": 1,
    "next_offset": null
  }
}
```

## Catalog Import - GET /catalog\_import/importlog/\{import\_set\_id\}

Returns the warning, error, and fatal log entries of a Catalog Import API import, one page at a time.

Use this endpoint to find out why rows of an import failed or were ignored. Only warning, error, and fatal entries are returned, oldest first.

A caller with the sn\_prd\_pm.product\_catalog\_manager role can read only the imports that they ran. A caller with the sn\_prd\_pm.product\_catalog\_admin role or the sn\_export\_entities.export\_import\_integrator role can read any import that the Catalog Import API ran. Imports run from the user interface can't be read with this endpoint.

The request runs in the caller's session domain.

### URL format

Versioned URL: `/api/sn_prd_pm/{api_version}/catalog_import/importlog/{import_set_id}`

Default URL: `/api/sn_prd_pm/catalog_import/importlog/{import_set_id}`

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

import\_set\_id

</td><td>

Sys\_id of the import set, as returned in the **result.import\_set** parameter of the `POST /catalog_import/import` response.Data type: String

</td></tr></tbody>
</table><table class="rest_api_query_parameters"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sysparm\_limit

</td><td>

Maximum number of items to return in one page. Values greater than the maximum return the maximum.Data type: Number

Minimum value: 1

Maximum value: 1000

Default: 100

</td></tr><tr><td>

sysparm\_offset

</td><td>

Number of items to skip before the first item returned. To get the next page, pass the **result.next\_offset** value from the previous response.Data type: Number

Minimum value: 0

Default: 0

</td></tr></tbody>
</table>|Name|Description|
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

Bad Request. Possible error codes:-   `INVALID_SYS_ID`: the **import\_set\_id** value isn't a valid sys\_id.
-   `INVALID_REQUEST`: the **sysparm\_limit** value isn't a positive integer, or the **sysparm\_offset** value isn't a non-negative integer. Repeating the **sysparm\_limit** parameter also returns this error.

</td></tr><tr><td>

401

</td><td>

Unauthorized. Authentication is missing or invalid. The platform returns its own error body.

</td></tr><tr><td>

403

</td><td>

Forbidden. The caller doesn't have the sn\_prd\_pm.product\_catalog\_manager role or a role that contains it. The platform returns its own error body.

</td></tr><tr><td>

404

</td><td>

Not Found. Error code `NOT_FOUND`: the import set doesn't exist, wasn't created by the Catalog Import API, or belongs to another user and the caller doesn't have the sn\_prd\_pm.product\_catalog\_admin role. The response doesn't say which of these applies.

</td></tr><tr><td>

429

</td><td>

Too Many Requests. The caller exceeded the hourly rate limit for this endpoint. The platform returns its own error body and a `Retry-After` header.

</td></tr><tr><td>

500

</td><td>

Internal Server Error. Error code `INTERNAL_ERROR`: an unexpected server error occurred.

</td></tr></tbody>
</table>### Response body parameters \(JSON\)

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

result.entries

</td><td>

Warning, error, and fatal log entries for the import, oldest first.Data type: Array of Objects

```
"entries": [
  {
    "created_on": "String",
    "level": "String",
    "message": "String",
    "row": Number
  }
]
```

</td></tr><tr><td>

result.entries.created\_on

</td><td>

Date and time that the entry was logged, in UTC. The value isn't converted to the caller's time zone.Data type: String

Format: YYYY-MM-DD hh:mm:ss

</td></tr><tr><td>

result.entries.level

</td><td>

Severity of the entry.Possible values:

-   warning
-   error
-   fatal

Data type: String

</td></tr><tr><td>

result.entries.message

</td><td>

Text of the log entry. Entries written by the Catalog Import transform start with an upper-case code, for example `PUBLISH_FAILED:`.Data type: String

</td></tr><tr><td>

result.entries.row

</td><td>

Zero-based position of the row that the entry is about, matching **result.rows.row** in the import response. Null when the entry isn't tied to a row.Data type: Number

</td></tr><tr><td>

result.total

</td><td>

Total number of items that match the request, across all pages.Data type: Number

</td></tr><tr><td>

result.next\_offset

</td><td>

Value to pass in the **sysparm\_offset** parameter to get the next page. Null on the last page.Data type: Number

</td></tr><tr><td>

result.next\_offset

</td><td>

Value to pass in the **sysparm\_offset** parameter to get the next page. Null on the last page.Data type: Number

</td></tr></tbody>
</table>### cURL request

The following example gets the log entries for an import.

```
curl "https://instance.servicenow.com/api/sn_prd_pm/v1/catalog_import/importlog/d4567e8901f2345a6789b0123c456789" \
--request GET \
--header "Accept: application/json" \
--user 'username':'password'
```

Response body. One row failed to publish.

```
{
  "result": {
    "entries": [
      {
        "level": "error",
        "message": "PUBLISH_FAILED: Unable to publish the product offering.",
        "created_on": "2026-12-10 08:00:01",
        "row": 0
      }
    ],
    "total": 1,
    "next_offset": null
  }
}
```

