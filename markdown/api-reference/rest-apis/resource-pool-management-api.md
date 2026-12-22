---
title: Resource Pool Management Open API
description: The Resource Pool Management Open API provides endpoints to check the capacity of a telephone number block, reserve numbers from the block, and release reserved numbers back to the block.Retrieves the reserved numbers of a specified telephone number block.Retrieves the capacity of a specified telephone number block.Releases reserved numbers in a specified telephone number block back to the pool.Reserves a quantity of available numbers in a specified telephone number block.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/api-reference/rest-apis/resource-pool-management-api.html
release: brazil
product: REST APIs
classification: rest-apis
topic_type: concept
last_updated: "2026-12-03"
reading_time_minutes: 25
keywords: [TMF685]
breadcrumb: [REST API reference, API reference, API implementation and reference]
---

# Resource Pool Management Open API

The Resource Pool Management Open API provides endpoints to check the capacity of a telephone number block, reserve numbers from the block, and release reserved numbers back to the block.

The Resource Pool Management Open API is a ServiceNow implementation of the [TM Forum TMF685 Resource Pool Management API](https://www.tmforum.org/open-digital-architecture/open-apis/resource-pool-management-api-TMF685/v5.0) REST specification. Each telephone number block is exposed as a resource pool. Use the API to manage block-level capacity from an external system, such as an order management system, before individual numbers are assigned to a customer or service.

Use the API to:

-   Check how many numbers in a block are available before you place an order.
-   Reserve a quantity of available numbers in a block ahead of an order, without assigning them to a customer or service.
-   Retrieve the numbers that are reserved in a block.
-   Release reserved numbers back to the block when they're no longer needed.

The Resource Pool Management Open API belongs to the TMF Open APIs application \(sn\_tmf\_api namespace\), but it's available only when the Telecommunications Network Inventory application \(sn\_ni\_core\) is installed. Telecommunications Network Inventory requires Number Management \(sn\_inv\_num\_mgmt\), which stores the telephone number blocks.

Role required: sn\_tmf\_api.resource\_pool\_integrator or admin. Give integration users the sn\_tmf\_api.resource\_pool\_integrator role.

The Resource Pool Management Open API reads or updates data in the following tables:

-   Telephone Number Block \[sn\_inv\_num\_mgmt\_telephone\_number\_block\]
-   Telephone Number Allocation \[sn\_inv\_num\_mgmt\_telephone\_number\_allocation\]
-   Telephone Number \[sn\_inv\_num\_mgmt\_telephone\_number\]

## How capacity is calculated

The capacity of a block comes from two fields on the block record: Quantity, the total number of numbers in the block, and Available quantity, the number of numbers that are available to reserve. The amount that isn't available is the quantity minus the available quantity. Empty fields count as 0, and the amount that isn't available is never less than 0.

Capacity is read from the block each time a request runs. When you reserve or release numbers, the API updates the available quantity in the same request, so a request that follows immediately shows the new values.

**Note:** If numbers in a block are changed outside this API, the capacity values reflect the change only if that process also updates the block's available quantity.

**Important:** Send reserve and release requests for the same block one at a time. Parallel requests don't reserve the same number twice, but the block's available quantity can get out of step with the status of its numbers.

## Number status changes

The API finds the numbers of a block through the block's telephone number allocations, and changes their status as follows:

-   Reserving numbers moves the requested quantity of New or Unassigned numbers to Reserved and lowers the block's available quantity. A reservation is all or nothing. If the block can't supply the whole quantity, no number changes status.
-   Releasing numbers moves Reserved numbers to Unassigned and raises the block's available quantity.

## Differences from the TMF685 specification

This implementation differs from the TMF685 specification in the following ways:

-   Only four operations are supported: retrieve a resource pool, release capacity from a resource pool, create a reservation, and retrieve a reservation. The API doesn't support:
    -   Listing resource pools or reservations
    -   Creating or deleting resource pools
    -   Updating or deleting reservations
    -   Availability checks
    -   Event notifications
    -   Query parameters, such as `fields`
-   Reserved numbers are released with a PATCH request on the resource pool that specifies a quantity. A PATCH request with an empty body releases all reserved numbers in the block, up to the per-request limit.
-   A reservation request can include only one reservation item, for 1 to 100 numbers.
-   Only numbers with a status of New or Unassigned can be reserved.
-   Reservations aren't stored as separate records. The ID of a reservation is the sys\_id of its block, and retrieving a reservation returns the numbers reserved in the block by any request.
-   The `reservationState` value is always `In Progress`.

**Parent Topic:**[REST API reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/api-rest.md)

## Resource Pool Management – GET /sn\_tmf\_api/resource\_pool\_management/reservation/\{id\}

Retrieves the reserved numbers of a specified telephone number block.

The ID of a reservation is the sys\_id of its block. Reservations aren't tracked per request, so the response returns every number in Reserved status in the block, whichever request reserved it.

The `reservationItem.quantity` value is the total number of reserved numbers in the block. The list of reserved numbers in `reservationItem.appliedResourceCapacity.resource` includes up to 100 numbers. This API doesn't support paging, so you can't retrieve the rest of the reserved numbers through it.

### URL format

Versioned URL: `/api/sn_tmf_api/{api_version}/resource_pool_management/reservation/{id}`

Default URL: `/api/sn_tmf_api/resource_pool_management/reservation/{id}`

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

id

</td><td>

Sys\_id of the telephone number block whose reserved numbers to retrieve.Table: Telephone Number Block \[sn\_inv\_num\_mgmt\_telephone\_number\_block\]

Data type: String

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
|Accept|Data format of the response body. Only supports `application/json`.|

|Header|Description|
|------|-----------|
|None| |

### Status codes

The following status codes apply to this HTTP action. For a list of possible status codes used in the REST API, see [REST API HTTP response codes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Status code|Description|
|-----------|-----------|
|200|Successful. The request was successfully processed.|
|400|Bad request. An unhandled error occurred while processing the request. The error code is `1`, and the reason is `Failed to retrieve reservation`. The `details` array contains the error text.|
|403|Forbidden. The user doesn't have the sn\_tmf\_api.resource\_pool\_integrator role. Nothing is changed.|
|404|Not found. No telephone number block matches the specified sys\_id, the sys\_id is empty, or the block has no reserved numbers. The error reason is `Reservation not found`.|

### Response body parameters \(JSON\)

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

href

</td><td>

Relative link to the reservation. For example, `/api/sn_tmf_api/v1/resource_pool_management/reservation/{id}`.Data type: String

</td></tr><tr><td>

id

</td><td>

ID of the reservation. This value is the sys\_id of the telephone number block, because reservations are tracked per block, not per request.Data type: String

</td></tr><tr><td>

reservationItem

</td><td>

Reserved capacity of the block. Contains one entry.Data type: Array of Objects

```
"reservationItem": [
  {
    "appliedCapacityAmount": Number,
    "appliedResourceCapacity": {Object},
    "quantity": Number,
    "resourceCapacityDemand": {Object}
  }
]
```

</td></tr><tr><td>

reservationItem.appliedCapacityAmount

</td><td>

Number of reserved numbers. Same value as `reservationItem.quantity`.Data type: Number

</td></tr><tr><td>

reservationItem.appliedResourceCapacity

</td><td>

Reserved telephone numbers.Data type: Object

```
"appliedResourceCapacity": {
  "resource": [Array]
}
```

</td></tr><tr><td>

reservationItem.appliedResourceCapacity.resource

</td><td>

List of reserved telephone numbers, as references to Resource Inventory Open API resources.Data type: Array of Objects

```
"resource": [
  {
    "href": "String",
    "id": "String",
    "@referredType": "String"
  }
]
```

</td></tr><tr><td>

reservationItem.appliedResourceCapacity.resource.href

</td><td>

Relative link to the telephone number in the Resource Inventory Open API, in the format `/api/sn_ni_core/resource/{id}`. The Resource Inventory Open API isn't versioned, so the link has no version segment. To follow the link, the caller also needs the sn\_ni\_core.inventory\_integrator role.Data type: String

</td></tr><tr><td>

reservationItem.appliedResourceCapacity.resource.id

</td><td>

Sys\_id of the telephone number.Table: Telephone Number \[sn\_inv\_num\_mgmt\_telephone\_number\]

Data type: String

</td></tr><tr><td>

reservationItem.appliedResourceCapacity.resource.@referredType

</td><td>

This value is always `TelephoneNumber`.Data type: String

</td></tr><tr><td>

reservationItem.quantity

</td><td>

Number of reserved numbers.Data type: Number

</td></tr><tr><td>

reservationItem.resourceCapacityDemand

</td><td>

Resource pool that the numbers are reserved from.Data type: Object

```
"resourceCapacityDemand": {
  "resourcePool": {
    "href": "String",
    "id": "String"
  }
}
```

</td></tr><tr><td>

reservationItem.resourceCapacityDemand.resourcePool.href

</td><td>

Relative link to the block's resource pool.Data type: String

</td></tr><tr><td>

reservationItem.resourceCapacityDemand.resourcePool.id

</td><td>

Sys\_id of the telephone number block.Data type: String

</td></tr><tr><td>

reservationState

</td><td>

State of the reservation. This value is always `In Progress`.Data type: String

</td></tr><tr><td>

@type

</td><td>

This value is always `Reservation`.Data type: String

</td></tr></tbody>
</table><table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

code

</td><td>

Error code. For a validation or not-found error, the HTTP status code, such as `404`. For an unhandled error, `1`. A 400 response with a code of `1` is an unhandled error, not a validation error.Data type: String or Number

</td></tr><tr><td>

details

</td><td>

Details of an unhandled error. Only returned when `code` is `1`.Data type: Array of Objects

```
"details": [
  {
    "datapath": "String",
    "message": "String"
  }
]
```

</td></tr><tr><td>

details.datapath

</td><td>

Path to the data that caused the error. Usually empty.Data type: String

</td></tr><tr><td>

details.message

</td><td>

Text of the error.Data type: String

</td></tr><tr><td>

message

</td><td>

Description of the error. Same value as `reason`.Data type: String

</td></tr><tr><td>

reason

</td><td>

Reason for the error. For example, `Block not found`.Data type: String

</td></tr></tbody>
</table>### cURL request

The following example retrieves the reserved numbers of a block that has two reserved numbers.

```
curl "https://instance.servicenow.com/api/sn_tmf_api/resource_pool_management/reservation/a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6" \
--request GET \
--header "Accept:application/json" \
--user 'username':'password'
```

Response body.

```
{
  "id": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
  "href": "/api/sn_tmf_api/v1/resource_pool_management/reservation/a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
  "@type": "Reservation",
  "reservationState": "In Progress",
  "reservationItem": [
    {
      "quantity": 2,
      "resourceCapacityDemand": {
        "resourcePool": {
          "id": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
          "href": "/api/sn_tmf_api/v1/resource_pool_management/resourcePool/a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6"
        }
      },
      "appliedCapacityAmount": 2,
      "appliedResourceCapacity": {
        "resource": [
          {
            "id": "b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7",
            "href": "/api/sn_ni_core/resource/b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7",
            "@referredType": "TelephoneNumber"
          },
          {
            "id": "c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8",
            "href": "/api/sn_ni_core/resource/c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8",
            "@referredType": "TelephoneNumber"
          }
        ]
      }
    }
  ]
}
```

## Resource Pool Management – GET /sn\_tmf\_api/resource\_pool\_management/resourcePool/\{id\}

Retrieves the capacity of a specified telephone number block.

Use this endpoint to check how many numbers in a block are available before you reserve them. This endpoint only reads data. It doesn't change the block or its numbers.

### URL format

Versioned URL: `/api/sn_tmf_api/{api_version}/resource_pool_management/resourcePool/{id}`

Default URL: `/api/sn_tmf_api/resource_pool_management/resourcePool/{id}`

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

id

</td><td>

Sys\_id of the telephone number block to retrieve.Table: Telephone Number Block \[sn\_inv\_num\_mgmt\_telephone\_number\_block\]

Data type: String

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
|Accept|Data format of the response body. Only supports `application/json`.|

|Header|Description|
|------|-----------|
|None| |

### Status codes

The following status codes apply to this HTTP action. For a list of possible status codes used in the REST API, see [REST API HTTP response codes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Status code|Description|
|-----------|-----------|
|200|Successful. The request was successfully processed.|
|400|Bad request. An unhandled error occurred while processing the request. The error code is `1`, and the reason is `Failed to retrieve resource pool capacity`. The `details` array contains the error text.|
|403|Forbidden. The user doesn't have the sn\_tmf\_api.resource\_pool\_integrator role. Nothing is changed.|
|404|Not found. No telephone number block matches the specified sys\_id, or the sys\_id is empty. The error reason is `Block not found`.|

### Response body parameters \(JSON\)

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

capacity

</td><td>

Capacity of the block.Data type: Object

```
"capacity": {
  "appliedCapacityAmount": Number,
  "capacityAmount": Number,
  "resourcePoolRelationship": [Array]
}
```

</td></tr><tr><td>

capacity.appliedCapacityAmount

</td><td>

Number of numbers in the block that aren't available, such as reserved and assigned numbers. Calculated as the total minus the available amount, and never less than 0. Same value as `resourcePoolAvailability.reservedCapacityAmount`.Data type: Number

</td></tr><tr><td>

capacity.capacityAmount

</td><td>

Total number of telephone numbers in the block, from the block's Quantity field. Returns `0` if the field is empty.Data type: Number

</td></tr><tr><td>

capacity.resourcePoolRelationship

</td><td>

Reference to the resource pool that the capacity belongs to. Contains one entry: the block itself.Data type: Array of Objects

```
"resourcePoolRelationship": [
  {
    "resourcePool": {
      "href": "String",
      "id": "String",
      "name": "String"
    }
  }
]
```

</td></tr><tr><td>

capacity.resourcePoolRelationship.resourcePool.href

</td><td>

Relative link to the block's resource pool.Data type: String

</td></tr><tr><td>

capacity.resourcePoolRelationship.resourcePool.id

</td><td>

Sys\_id of the telephone number block.Data type: String

</td></tr><tr><td>

capacity.resourcePoolRelationship.resourcePool.name

</td><td>

Name of the telephone number block.Data type: String

</td></tr><tr><td>

href

</td><td>

Relative link to the resource pool. For example, `/api/sn_tmf_api/v1/resource_pool_management/resourcePool/{id}`.Data type: String

</td></tr><tr><td>

id

</td><td>

Sys\_id of the telephone number block.Table: Telephone Number Block \[sn\_inv\_num\_mgmt\_telephone\_number\_block\]

Data type: String

</td></tr><tr><td>

name

</td><td>

Name of the telephone number block.Data type: String

</td></tr><tr><td>

resourcePoolAvailability

</td><td>

Availability counts for the block.Data type: Object

```
"resourcePoolAvailability": {
  "availableCapacityAmount": Number,
  "reservedCapacityAmount": Number,
  "totalCapacityAmount": Number
}
```

</td></tr><tr><td>

resourcePoolAvailability.availableCapacityAmount

</td><td>

Number of numbers in the block that are available to reserve, from the block's Available quantity field. Returns `0` if the field is empty.Data type: Number

</td></tr><tr><td>

resourcePoolAvailability.reservedCapacityAmount

</td><td>

Number of numbers in the block that aren't available, such as reserved and assigned numbers. Calculated as the total minus the available amount, and never less than 0.Data type: Number

</td></tr><tr><td>

resourcePoolAvailability.totalCapacityAmount

</td><td>

Total number of telephone numbers in the block. Same value as `capacity.capacityAmount`.Data type: Number

</td></tr><tr><td>

@type

</td><td>

This value is always `ResourcePool`.Data type: String

</td></tr></tbody>
</table><table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

code

</td><td>

Error code. For a validation or not-found error, the HTTP status code, such as `404`. For an unhandled error, `1`. A 400 response with a code of `1` is an unhandled error, not a validation error.Data type: String or Number

</td></tr><tr><td>

details

</td><td>

Details of an unhandled error. Only returned when `code` is `1`.Data type: Array of Objects

```
"details": [
  {
    "datapath": "String",
    "message": "String"
  }
]
```

</td></tr><tr><td>

details.datapath

</td><td>

Path to the data that caused the error. Usually empty.Data type: String

</td></tr><tr><td>

details.message

</td><td>

Text of the error.Data type: String

</td></tr><tr><td>

message

</td><td>

Description of the error. Same value as `reason`.Data type: String

</td></tr><tr><td>

reason

</td><td>

Reason for the error. For example, `Block not found`.Data type: String

</td></tr></tbody>
</table>### cURL request

The following example retrieves the capacity of a block with 1,000 numbers, 250 of which aren't available.

```
curl "https://instance.servicenow.com/api/sn_tmf_api/resource_pool_management/resourcePool/a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6" \
--request GET \
--header "Accept:application/json" \
--user 'username':'password'
```

Response body.

```
{
  "id": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
  "href": "/api/sn_tmf_api/v1/resource_pool_management/resourcePool/a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
  "name": "Demo number block",
  "@type": "ResourcePool",
  "capacity": {
    "capacityAmount": 1000,
    "appliedCapacityAmount": 250,
    "resourcePoolRelationship": [
      {
        "resourcePool": {
          "id": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
          "href": "/api/sn_tmf_api/v1/resource_pool_management/resourcePool/a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
          "name": "Demo number block"
        }
      }
    ]
  },
  "resourcePoolAvailability": {
    "availableCapacityAmount": 750,
    "reservedCapacityAmount": 250,
    "totalCapacityAmount": 1000
  }
}
```

## Resource Pool Management – PATCH /sn\_tmf\_api/resource\_pool\_management/resourcePool/\{id\}

Releases reserved numbers in a specified telephone number block back to the pool.

Reserved numbers move to Unassigned, and the block's available quantity increases by the number released. Specify a quantity to release part of the reserved numbers, or send an empty request body to release all reserved numbers in the block. One request releases up to 1,000 numbers.

### URL format

Versioned URL: `/api/sn_tmf_api/{api_version}/resource_pool_management/resourcePool/{id}`

Default URL: `/api/sn_tmf_api/resource_pool_management/resourcePool/{id}`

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

id

</td><td>

Sys\_id of the telephone number block to release reserved numbers from.Table: Telephone Number Block \[sn\_inv\_num\_mgmt\_telephone\_number\_block\]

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

quantity

</td><td>

Number of reserved numbers to release. Must be a positive integer, passed as a number or a numeric string, and can't be greater than the amount of the block that isn't available \(total minus available quantity\). Otherwise, the request returns a 400 error and nothing is released.If the request body is empty or doesn't include `quantity`, all reserved numbers in the block are released, up to 1,000 per request. The request body can't include any other field.

Data type: Number or String

Minimum value: 1

Default: All reserved numbers, up to 1,000

</td></tr></tbody>
</table>### Headers

The following request and response headers apply to this HTTP action only, or apply to this action in a distinct way. For a list of general headers used in the REST API, see [Supported REST API headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Header|Description|
|------|-----------|
|Accept|Data format of the response body. Only supports `application/json`.|
|Content-Type|Data format of the request body. Only supports `application/json`.|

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

</td><td>

Successful. The request was successfully processed.

</td></tr><tr><td>

400

</td><td>

Bad request. Nothing is released. The error reason is one of the following:-   `Request body must be a valid JSON object whose only field is quantity`: The body isn't valid JSON, isn't a JSON object, or includes a field other than `quantity`.
-   `Quantity must be a positive integer`: The `quantity` value is 0, negative, a decimal, empty, non-numeric, or a Boolean.
-   `Requested release quantity exceeds reserved capacity`: The `quantity` value is greater than the amount of the block that isn't available.
-   `Failed to release resource pool capacity`: An unhandled error occurred. The error code is `1`, and the `details` array contains the error text. If the block's available quantity can't be updated before any numbers are released, the details message is `Failed to update the block available quantity`. If some numbers were already released when the update fails, the request returns 200 with a warning instead.

</td></tr><tr><td>

403

</td><td>

Forbidden. The user doesn't have the sn\_tmf\_api.resource\_pool\_integrator role. Nothing is changed.

</td></tr><tr><td>

404

</td><td>

Not found. No telephone number block matches the specified sys\_id, or the sys\_id is empty. The error reason is `Block not found`.

</td></tr><tr><td>

413

</td><td>

Payload too large. The request body is larger than 1,024 characters. The error reason is `Request body is too large`.

</td></tr></tbody>
</table>### Response body parameters \(JSON\)

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

capacity

</td><td>

Capacity of the block.Data type: Object

```
"capacity": {
  "appliedCapacityAmount": Number,
  "capacityAmount": Number,
  "resourcePoolRelationship": [Array]
}
```

</td></tr><tr><td>

capacity.appliedCapacityAmount

</td><td>

Number of numbers in the block that aren't available, such as reserved and assigned numbers. Calculated as the total minus the available amount, and never less than 0. Same value as `resourcePoolAvailability.reservedCapacityAmount`.Data type: Number

</td></tr><tr><td>

capacity.capacityAmount

</td><td>

Total number of telephone numbers in the block, from the block's Quantity field. Returns `0` if the field is empty.Data type: Number

</td></tr><tr><td>

capacity.resourcePoolRelationship

</td><td>

Reference to the resource pool that the capacity belongs to. Contains one entry: the block itself.Data type: Array of Objects

```
"resourcePoolRelationship": [
  {
    "resourcePool": {
      "href": "String",
      "id": "String",
      "name": "String"
    }
  }
]
```

</td></tr><tr><td>

capacity.resourcePoolRelationship.resourcePool.href

</td><td>

Relative link to the block's resource pool.Data type: String

</td></tr><tr><td>

capacity.resourcePoolRelationship.resourcePool.id

</td><td>

Sys\_id of the telephone number block.Data type: String

</td></tr><tr><td>

capacity.resourcePoolRelationship.resourcePool.name

</td><td>

Name of the telephone number block.Data type: String

</td></tr><tr><td>

href

</td><td>

Relative link to the resource pool. For example, `/api/sn_tmf_api/v1/resource_pool_management/resourcePool/{id}`.Data type: String

</td></tr><tr><td>

id

</td><td>

Sys\_id of the telephone number block.Table: Telephone Number Block \[sn\_inv\_num\_mgmt\_telephone\_number\_block\]

Data type: String

</td></tr><tr><td>

name

</td><td>

Name of the telephone number block.Data type: String

</td></tr><tr><td>

resourcePoolAvailability

</td><td>

Availability counts for the block.Data type: Object

```
"resourcePoolAvailability": {
  "availableCapacityAmount": Number,
  "reservedCapacityAmount": Number,
  "totalCapacityAmount": Number
}
```

</td></tr><tr><td>

resourcePoolAvailability.availableCapacityAmount

</td><td>

Number of numbers in the block that are available to reserve, from the block's Available quantity field. Returns `0` if the field is empty.Data type: Number

</td></tr><tr><td>

resourcePoolAvailability.reservedCapacityAmount

</td><td>

Number of numbers in the block that aren't available, such as reserved and assigned numbers. Calculated as the total minus the available amount, and never less than 0.Data type: Number

</td></tr><tr><td>

resourcePoolAvailability.totalCapacityAmount

</td><td>

Total number of telephone numbers in the block. Same value as `capacity.capacityAmount`.Data type: Number

</td></tr><tr><td>

@type

</td><td>

This value is always `ResourcePool`.Data type: String

</td></tr><tr><td>

warnings

</td><td>

List of warnings about the release. Only returned when the release didn't fully complete as requested. Possible warnings:-   `Requested release of {requested} numbers, but only {released} were reserved and released`: Fewer numbers were in Reserved status than requested, for example because some are assigned. The reserved numbers that exist are released.
-   `Released {released} numbers and reached the per-request limit; reserved numbers remain, so send the request again to release them`: The request didn't specify a quantity, and more reserved numbers remain after the per-request limit.
-   `Released {released} numbers and reached the per-request limit; send another request with quantity {remaining} to release the rest`: The requested quantity is greater than the per-request limit.
-   `Release stopped after {released} numbers because the block available quantity could not be updated`: Numbers were released, but the block's available quantity couldn't be updated for the rest. Don't resend the full quantity.
-   `Released {released} numbers; {skipped} reserved numbers could not be released`, or `{skipped} reserved numbers could not be released` when another warning is also returned: Some reserved numbers couldn't be updated.

Data type: Array of Strings

</td></tr></tbody>
</table><table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

code

</td><td>

Error code. For a validation or not-found error, the HTTP status code, such as `404`. For an unhandled error, `1`. A 400 response with a code of `1` is an unhandled error, not a validation error.Data type: String or Number

</td></tr><tr><td>

details

</td><td>

Details of an unhandled error. Only returned when `code` is `1`.Data type: Array of Objects

```
"details": [
  {
    "datapath": "String",
    "message": "String"
  }
]
```

</td></tr><tr><td>

details.datapath

</td><td>

Path to the data that caused the error. Usually empty.Data type: String

</td></tr><tr><td>

details.message

</td><td>

Text of the error.Data type: String

</td></tr><tr><td>

message

</td><td>

Description of the error. Same value as `reason`.Data type: String

</td></tr><tr><td>

reason

</td><td>

Reason for the error. For example, `Block not found`.Data type: String

</td></tr></tbody>
</table>### Releasing more than 1,000 numbers

One request releases up to 1,000 numbers. If reserved numbers remain, the response includes a warning to send the request again. When the request specified a quantity, the warning also says how many numbers are left to release.

### cURL request

The following example releases 50 reserved numbers from a block.

```
curl "https://instance.servicenow.com/api/sn_tmf_api/resource_pool_management/resourcePool/a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6" \
--request PATCH \
--header "Accept:application/json" \
--header "Content-Type:application/json" \
--data "{
  \"quantity\": 50
}" \
--user 'username':'password'
```

The response returns the updated resource pool. The available amount increased from 750 to 800.

```
{
  "id": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
  "href": "/api/sn_tmf_api/v1/resource_pool_management/resourcePool/a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
  "name": "Demo number block",
  "@type": "ResourcePool",
  "capacity": {
    "capacityAmount": 1000,
    "appliedCapacityAmount": 200,
    "resourcePoolRelationship": [
      {
        "resourcePool": {
          "id": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
          "href": "/api/sn_tmf_api/v1/resource_pool_management/resourcePool/a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
          "name": "Demo number block"
        }
      }
    ]
  },
  "resourcePoolAvailability": {
    "availableCapacityAmount": 800,
    "reservedCapacityAmount": 200,
    "totalCapacityAmount": 1000
  }
}
```

## Resource Pool Management – POST /sn\_tmf\_api/resource\_pool\_management/reservation

Reserves a quantity of available numbers in a specified telephone number block.

Use this endpoint to hold capacity in a block ahead of an order, without assigning the numbers to a customer or service. The requested quantity of New or Unassigned numbers moves to Reserved, and the block's available quantity decreases by the same amount.

A reservation is all or nothing. If the block doesn't have enough available numbers for the whole quantity, the request returns a 409 error and no number changes status.

### URL format

Versioned URL: `/api/sn_tmf_api/{api_version}/resource_pool_management/reservation`

Default URL: `/api/sn_tmf_api/resource_pool_management/reservation`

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

@type

</td><td>

Required. Type of the request. Must be `Reservation`. If it's missing, the request returns a 400 error. Any other value returns a 422 error.Data type: String

</td></tr><tr><td>

reservationItem

</td><td>

Required. Quantity of numbers to reserve and the block to reserve them from. Must contain exactly one item. If the array is missing or empty, the request returns a 400 error. More than one item returns a 422 error.Data type: Array of Objects

```
"reservationItem": [
  {
    "quantity": Number,
    "resourceCapacityDemand": {Object},
    "@type": "String"
  }
]
```

</td></tr><tr><td>

reservationItem.quantity

</td><td>

Required. Number of numbers to reserve. Must be a whole number from 1 to 100, passed as a number or a numeric string. If it's missing, the request returns a 400 error. Any other value returns a 422 error.Data type: Number or String

Minimum value: 1

Maximum value: 100

</td></tr><tr><td>

reservationItem.resourceCapacityDemand

</td><td>

Required. Resource pool to reserve the numbers from.Data type: Object

```
"resourceCapacityDemand": {
  "resourcePool": {Object},
  "@type": "String"
}
```

</td></tr><tr><td>

reservationItem.resourceCapacityDemand.resourcePool

</td><td>

Required. Reference to the telephone number block.Data type: Object

```
"resourcePool": {
  "href": "String",
  "id": "String",
  "name": "String",
  "@referredType": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

reservationItem.resourceCapacityDemand.resourcePool.id

</td><td>

Required. Sys\_id of the telephone number block to reserve numbers from. If no block matches, the request returns a 404 error.Table: Telephone Number Block \[sn\_inv\_num\_mgmt\_telephone\_number\_block\]

Data type: String

</td></tr><tr><td>

Other fields

</td><td>

The following fields are accepted but ignored: `reservationItem.@type`, `reservationItem.resourceCapacityDemand.@type`, and the `href`, `name`, `@referredType`, and `@type` fields of `reservationItem.resourceCapacityDemand.resourcePool`. Any other field returns a 422 error.

</td></tr></tbody>
</table>### Headers

The following request and response headers apply to this HTTP action only, or apply to this action in a distinct way. For a list of general headers used in the REST API, see [Supported REST API headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Header|Description|
|------|-----------|
|Accept|Data format of the response body. Only supports `application/json`.|
|Content-Type|Data format of the request body. Only supports `application/json`.|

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

201

</td><td>

Created. The numbers were reserved.

</td></tr><tr><td>

400

</td><td>

Bad request. Nothing is reserved. The error reason is one of the following:-   `Request body must be a valid JSON object`: The body isn't valid JSON or isn't a JSON object.
-   `Missing mandatory field: {field}`: A required field is missing. For example, `Missing mandatory field: reservationItem[0].resourceCapacityDemand.resourcePool.id`.
-   `Failed to create reservation`: An unhandled error occurred. The error code is `1`, and the `details` array contains the error text.

</td></tr><tr><td>

403

</td><td>

Forbidden. The user doesn't have the sn\_tmf\_api.resource\_pool\_integrator role. Nothing is changed.

</td></tr><tr><td>

404

</td><td>

Not found. No telephone number block matches the specified sys\_id, or the sys\_id is empty. The error reason is `Block not found`.

</td></tr><tr><td>

409

</td><td>

Conflict. The block doesn't have enough available numbers for the requested quantity. Nothing is reserved. The error reason is `Not enough available numbers in the block to reserve the requested quantity`.

</td></tr><tr><td>

413

</td><td>

Payload too large. The request body is larger than 4,096 characters. The error reason is `Request body is too large`.

</td></tr><tr><td>

422

</td><td>

Unprocessable entity. Nothing is reserved. The error reason is one of the following:-   `Field is not supported: {field}`: The body includes a field that isn't supported.
-   `@type must be 'Reservation'`: The root `@type` isn't `Reservation`.
-   `Exactly one reservationItem is supported`: The body includes more than one reservation item.
-   `Quantity must be an integer from 1 to 100`: The quantity isn't a whole number from 1 to 100.

</td></tr></tbody>
</table>### Response body parameters \(JSON\)

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

href

</td><td>

Relative link to the reservation. For example, `/api/sn_tmf_api/v1/resource_pool_management/reservation/{id}`.Data type: String

</td></tr><tr><td>

id

</td><td>

ID of the reservation. This value is the sys\_id of the telephone number block, because reservations are tracked per block, not per request.Data type: String

</td></tr><tr><td>

reservationItem

</td><td>

Reserved capacity of the block. Contains one entry.Data type: Array of Objects

```
"reservationItem": [
  {
    "appliedCapacityAmount": Number,
    "appliedResourceCapacity": {Object},
    "quantity": Number,
    "resourceCapacityDemand": {Object}
  }
]
```

</td></tr><tr><td>

reservationItem.appliedCapacityAmount

</td><td>

Number of reserved numbers. Same value as `reservationItem.quantity`.Data type: Number

</td></tr><tr><td>

reservationItem.appliedResourceCapacity

</td><td>

Reserved telephone numbers.Data type: Object

```
"appliedResourceCapacity": {
  "resource": [Array]
}
```

</td></tr><tr><td>

reservationItem.appliedResourceCapacity.resource

</td><td>

List of reserved telephone numbers, as references to Resource Inventory Open API resources.Data type: Array of Objects

```
"resource": [
  {
    "href": "String",
    "id": "String",
    "@referredType": "String"
  }
]
```

</td></tr><tr><td>

reservationItem.appliedResourceCapacity.resource.href

</td><td>

Relative link to the telephone number in the Resource Inventory Open API, in the format `/api/sn_ni_core/resource/{id}`. The Resource Inventory Open API isn't versioned, so the link has no version segment. To follow the link, the caller also needs the sn\_ni\_core.inventory\_integrator role.Data type: String

</td></tr><tr><td>

reservationItem.appliedResourceCapacity.resource.id

</td><td>

Sys\_id of the telephone number.Table: Telephone Number \[sn\_inv\_num\_mgmt\_telephone\_number\]

Data type: String

</td></tr><tr><td>

reservationItem.appliedResourceCapacity.resource.@referredType

</td><td>

This value is always `TelephoneNumber`.Data type: String

</td></tr><tr><td>

reservationItem.quantity

</td><td>

Number of reserved numbers.Data type: Number

</td></tr><tr><td>

reservationItem.resourceCapacityDemand

</td><td>

Resource pool that the numbers are reserved from.Data type: Object

```
"resourceCapacityDemand": {
  "resourcePool": {
    "href": "String",
    "id": "String"
  }
}
```

</td></tr><tr><td>

reservationItem.resourceCapacityDemand.resourcePool.href

</td><td>

Relative link to the block's resource pool.Data type: String

</td></tr><tr><td>

reservationItem.resourceCapacityDemand.resourcePool.id

</td><td>

Sys\_id of the telephone number block.Data type: String

</td></tr><tr><td>

reservationState

</td><td>

State of the reservation. This value is always `In Progress`.Data type: String

</td></tr><tr><td>

@type

</td><td>

This value is always `Reservation`.Data type: String

</td></tr></tbody>
</table><table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

code

</td><td>

Error code. For a validation or not-found error, the HTTP status code, such as `404`. For an unhandled error, `1`. A 400 response with a code of `1` is an unhandled error, not a validation error.Data type: String or Number

</td></tr><tr><td>

details

</td><td>

Details of an unhandled error. Only returned when `code` is `1`.Data type: Array of Objects

```
"details": [
  {
    "datapath": "String",
    "message": "String"
  }
]
```

</td></tr><tr><td>

details.datapath

</td><td>

Path to the data that caused the error. Usually empty.Data type: String

</td></tr><tr><td>

details.message

</td><td>

Text of the error.Data type: String

</td></tr><tr><td>

message

</td><td>

Description of the error. Same value as `reason`.Data type: String

</td></tr><tr><td>

reason

</td><td>

Reason for the error. For example, `Block not found`.Data type: String

</td></tr></tbody>
</table>### cURL request

The following example reserves two numbers from a block.

```
curl "https://instance.servicenow.com/api/sn_tmf_api/resource_pool_management/reservation" \
--request POST \
--header "Accept:application/json" \
--header "Content-Type:application/json" \
--data "{
  \"@type\": \"Reservation\",
  \"reservationItem\": [
    {
      \"quantity\": 2,
      \"resourceCapacityDemand\": {
        \"resourcePool\": {
          \"id\": \"a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6\"
        }
      }
    }
  ]
}" \
--user 'username':'password'
```

Response body.

```
{
  "id": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
  "href": "/api/sn_tmf_api/v1/resource_pool_management/reservation/a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
  "@type": "Reservation",
  "reservationState": "In Progress",
  "reservationItem": [
    {
      "quantity": 2,
      "resourceCapacityDemand": {
        "resourcePool": {
          "id": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
          "href": "/api/sn_tmf_api/v1/resource_pool_management/resourcePool/a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6"
        }
      },
      "appliedCapacityAmount": 2,
      "appliedResourceCapacity": {
        "resource": [
          {
            "id": "b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7",
            "href": "/api/sn_ni_core/resource/b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7",
            "@referredType": "TelephoneNumber"
          },
          {
            "id": "c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8",
            "href": "/api/sn_ni_core/resource/c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8",
            "@referredType": "TelephoneNumber"
          }
        ]
      }
    }
  ]
}
```

