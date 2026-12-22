---
title: Opportunity Management Open API
description: The Opportunity Management Open API provides endpoints to create, update, and retrieve sales opportunity data from external systems.Retrieves a list of opportunities.Retrieves a specified opportunity.Updates a specified opportunity.Creates an opportunity.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/api-reference/rest-apis/opportunity-management-api.html
release: brazil
product: REST APIs
classification: rest-apis
topic_type: concept
last_updated: "2026-12-04"
reading_time_minutes: 71
keywords: [TMF699]
breadcrumb: [REST API reference, API reference, API implementation and reference]
---

# Opportunity Management Open API

The Opportunity Management Open API provides endpoints to create, update, and retrieve sales opportunity data from external systems.

The Opportunity Management Open API is a ServiceNow implementation of the [TM Forum TMF699 Sales Management API REST specification](https://www.tmforum.org/open-digital-architecture/open-apis/sales-management-api-TMF699/v5.0). Use it to manage the opportunity lifecycle from an external system, such as a sales portal or CRM, without working directly in the Opportunity Management workspace.

This API can be extended to make customizations around request body validation, field mappings, and the response body. Each part of the API has a public script include that extends the base logic, and the REST operations call the public script include. You can override its methods without changing the base logic.

The Opportunity Management Open API creates or updates data in the following tables:

-   Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]
-   Opportunity Line Item \[sn\_opty\_mgmt\_core\_opportunity\_line\_item\]
-   Opportunity Line Characteristic \[sn\_opty\_mgmt\_core\_opportunity\_line\_characteristic\]
-   Opportunity Associated Contact \[sn\_opty\_mgmt\_core\_opportunity\_associated\_contact\]

## Access Requirements

The Opportunity Management Open API requires the Opportunity Management \(sn\_opty\_mgmt\) and Opportunity Management Core \(sn\_opty\_mgmt\_core\) applications, along with all of their required dependencies, and the sn\_tmf\_api.opportunity\_integrator role. Installing from the ServiceNow Store installs the required dependencies automatically. This API belongs to the sn\_tmf\_api namespace. See [Install Opportunity Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-opportunity-management.md).

**Parent Topic:**[REST API reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/api-rest.md)

## Opportunity Management – GET /sn\_tmf\_api/opportunitymanagement/salesOpportunity

Retrieves a list of opportunities.

The response includes opportunities in every stage. You can filter the results and page through them. This API retrieves opportunity information from the following tables:

-   Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]
-   Opportunity Line Item \[sn\_opty\_mgmt\_core\_opportunity\_line\_item\]
-   Opportunity Line Characteristic \[sn\_opty\_mgmt\_core\_opportunity\_line\_characteristic\]

### URL format

Versioned URL: `/api/sn_tmf_api/{api_version}/opportunitymanagement/salesOpportunity`

Default URL: `/api/sn_tmf_api/opportunitymanagement/salesOpportunity`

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
</table><table class="rest_api_query_parameters"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

fields

</td><td>

List of root-level attributes to return in the response, as a comma-separated list. For example, `fields=id,name,stage`.Supported values:

-   `@type`
-   `contact`
-   `creationDate`
-   `dealSize`
-   `dealType`
-   `description`
-   `externalId`
-   `externalSystem`
-   `href`
-   `id`
-   `industry`
-   `lossReason`
-   `lostTo`
-   `name`
-   `note`
-   `opportunityNumber`
-   `outcomeNotes`
-   `owner`
-   `primaryQuote`
-   `probability`
-   `quote`
-   `rating`
-   `relatedParty`
-   `revenueEstimate`
-   `routeToMarket`
-   `salesCycleType`
-   `salesOpportunityItem`
-   `stage`
-   `winReason`

Data type: String

Default: All fields returned.

</td></tr><tr><td>

\{root attribute\}

</td><td>

Filter the results by any root-level attribute of the opportunity, such as `stage`, `dealType`, `routeToMarket`, `salesCycleType`, or `industry`. You can combine multiple filters. Dot-walked names are supported. An empty filter value is ignored.For example: `?stage=Qualify&dealType=Direct`

Data type: String

</td></tr><tr><td>

\{numeric attribute\} comparison

</td><td>

Filter the results by a numeric attribute using a greater-than or less-than comparison. Add `>` or `<` to the end of the attribute name, and pass the number to compare against as the value. Only greater-than and less-than comparisons are supported. Combine two comparisons to filter by a range.Supported attributes:

-   `dealSize`: Estimated deal size.
-   `probability`: Probability that the opportunity will close.
-   `total_acv`: Total annual contract value \(ACV\).
-   `total_arr`: Total annual recurring revenue \(ARR\).
-   `total_one_time_price`: Total one-time price.

The equals sign separates the parameter name from its value, so `dealSize>=50000` returns opportunities with a deal size greater than 50,000, not greater than or equal to 50,000. This filter returns opportunities with a total ACV greater than 1,000 and less than 100,000: `?total_acv>=1000&total_acv<=100000`

Data type: Number

</td></tr><tr><td>

salesOpportunityItem.productOffering.name

</td><td>

Filter the results to opportunities that have at least one line item with the specified product offering name. If you pass this parameter more than once, only the first value is used.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.id

</td><td>

Filter the results by account, contact, or consumer. Pass the sys\_id or external ID of the account, contact, or consumer.For example: `?relatedParty.partyOrPartyRole.id=ffc68911c35420105252716b7d40dd55`

Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.name

</td><td>

Filter the results by the name of the account, contact, or consumer.Data type: String

</td></tr><tr><td>

limit

</td><td>

Maximum number of records to return. Must be a whole number greater than 0. The maximum allowed value is set by the sn\_tmt\_core.pagination.maximum\_limit property.Data type: Number

Default: 20

Maximum value: 100

</td></tr><tr><td>

offset

</td><td>

Starting record index for which to begin retrieving records. Must be a whole number.Data type: Number

Default: 0

</td></tr></tbody>
</table>|Name|Description|
|----|-----------|
|None| |

### Headers

The following request and response headers apply to this HTTP action only, or apply to this action in a distinct way. For a list of general headers used in the REST API, see [Supported REST API headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Header|Description|
|------|-----------|
|Accept|Data format of the response body. Only supports `application/json`.|

|Header|Description|
|------|-----------|
|Content-Range|Range of records returned in the response.|
|Link|Links to the other pages of results. Includes any other query parameters from the request, except offset and limit.|
|X-Total-Count|Total number of records that match the request.|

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

Bad request. Possible causes:-   The offset or limit value isn't a whole number, or the limit is 0.
-   The limit value is greater than the maximum allowed.
-   A filter value contains an unsupported character, such as `^` or `&`.

</td></tr><tr><td>

404

</td><td>

Not found. No records match the filter criteria, or the filter names an unknown field.

</td></tr><tr><td>

500

</td><td>

Internal server error. An unhandled error occurred while processing the request.

</td></tr></tbody>
</table>### Response body parameters \(JSON\)

The response is an array of opportunity objects. Each object contains the following parameters.

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

contact

</td><td>

Sys\_id of the primary contact of the opportunity. Only returned if a contact is set. Contacts associated with the opportunity are also returned in `relatedParty`.Data type: String

</td></tr><tr><td>

creationDate

</td><td>

Date and time the opportunity was created, in the format `YYYY-MM-DD hh:mm:ss`. For example, `2026-11-04 08:01:13`.Data type: String

</td></tr><tr><td>

dealSize

</td><td>

Estimated deal size of the opportunity, as a currency and an amount. Only returned if a deal size is set on the opportunity.Data type: Object

```
"dealSize": {
  "currency": "String",
  "value": Number
}
```

</td></tr><tr><td>

dealSize.currency

</td><td>

Three-letter currency code of the deal size. For example, `USD`.Data type: String

</td></tr><tr><td>

dealSize.value

</td><td>

Amount of the deal size.Data type: Number

</td></tr><tr><td>

dealType

</td><td>

Type of deal for the opportunity.Table: Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]

Data type: String

</td></tr><tr><td>

description

</td><td>

Description of the opportunity.Data type: String

</td></tr><tr><td>

externalId

</td><td>

External ID of the opportunity.Data type: String

</td></tr><tr><td>

externalSystem

</td><td>

Name of the external system that the opportunity came from.Data type: String

</td></tr><tr><td>

href

</td><td>

Relative link to the opportunity.Data type: String

</td></tr><tr><td>

id

</td><td>

Sys\_id of the opportunity.Table: Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]

Data type: String

</td></tr><tr><td>

industry

</td><td>

Industry of the opportunity.Table: Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]

Data type: String

</td></tr><tr><td>

lossReason

</td><td>

Reason the opportunity was lost, as the display value of the choice. Only returned if set.Data type: String

</td></tr><tr><td>

lostTo

</td><td>

Who the opportunity was lost to. Only returned if set.Data type: String

</td></tr><tr><td>

name

</td><td>

Name of the opportunity. Maps to the Short description field.Data type: String

</td></tr><tr><td>

note

</td><td>

List of work notes on the opportunity. Includes notes that the system adds, such as when a line item or an associated contact is created or updated. The text of these notes can include HTML links and formatting tags.Data type: Array of Objects

```
"note": [
  {
    "author": "String",
    "date": "String",
    "text": "String"
  }
]
```

</td></tr><tr><td>

note.author

</td><td>

Name of the user who added the note.Data type: String

</td></tr><tr><td>

note.date

</td><td>

Date and time the note was added.Data type: String

</td></tr><tr><td>

note.text

</td><td>

Text of the note.Data type: String

</td></tr><tr><td>

opportunityNumber

</td><td>

Number of the opportunity record. For example, `OPTY0001001`.Data type: String

</td></tr><tr><td>

outcomeNotes

</td><td>

Notes about the outcome of the opportunity. Only returned if set.Data type: String

</td></tr><tr><td>

owner

</td><td>

Sys\_id of the user assigned to the opportunity. Only returned if a user is assigned. The owner isn't returned as a related party.Table: User \[sys\_user\]

Data type: String

</td></tr><tr><td>

primaryQuote

</td><td>

Sys\_id of the primary quote for the opportunity. Only returned when Quote Management is active.Data type: String

</td></tr><tr><td>

probability

</td><td>

Probability, as a whole-number percentage, that the opportunity will close. For example, `"80"`.Data type: String

</td></tr><tr><td>

quote

</td><td>

List of all quotes linked to the opportunity. Returned together with `primaryQuote`. Only returned when Quote Management is active.Data type: Array of Objects

```
"quote": [
  {
    "id": "String",
    "@referredType": "String",
    "@type": "String"
  }
]
```

</td></tr><tr><td>

quote.id

</td><td>

Sys\_id of the quote.Data type: String

</td></tr><tr><td>

quote.@referredType

</td><td>

This value is always `Quote`.Data type: String

</td></tr><tr><td>

quote.@type

</td><td>

This value is always `QuoteRef`.Data type: String

</td></tr><tr><td>

rating

</td><td>

Rating of the opportunity, as the display value of the choice. The base system includes the following values. Your administrator can add more.Possible values:

-   `At Risk`
-   `Critical`
-   `Healthy`
-   `On Track`

Data type: String

</td></tr><tr><td>

relatedParty

</td><td>

List of parties related to the opportunity: the account or consumer, and any associated contacts. The consumer is only returned if the opportunity has no account. The owner isn't returned as a related party.Data type: Array of Objects

```
"relatedParty": [
  {
    "partyOrPartyRole": {Object},
    "role": "String",
    "@type": "String"
  }
]
```

</td></tr><tr><td>

relatedParty.partyOrPartyRole

</td><td>

Party referenced by this related-party entry.Data type: Object

```
"partyOrPartyRole": {
  "id": "String",
  "name": "String",
  "@referredType": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

relatedParty.partyOrPartyRole.id

</td><td>

Sys\_id of the party record, such as the account, consumer, or contact.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.name

</td><td>

Name of the party.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.@type

</td><td>

This value is always `PartyRef`.Data type: String

</td></tr><tr><td>

relatedParty.role

</td><td>

Role of the party in the context of the opportunity.Possible values:

-   `Account`: Account associated with the opportunity.
-   `Consumer`: Consumer associated with the opportunity.
-   For an associated contact, the display value of the contact's opportunity role, such as `Decision maker`. An empty string if the contact has no role.

Data type: String

</td></tr><tr><td>

relatedParty.@type

</td><td>

Type of related-party reference. Valid values:

-   `Account`
-   `Consumer`
-   `Contact`

Data type: String

</td></tr><tr><td>

revenueEstimate

</td><td>

Estimated revenue for the opportunity. Read-only. Each entry is identified by its `revenueType`.Possible `revenueType` values:

-   `oneTime`: Total one-time price.
-   `recurring`: Total annual recurring revenue \(ARR\).
-   `ACV`: Total annual contract value \(ACV\).

Data type: Array of Objects

```
"revenueEstimate": [
  {
    "amount": {Object},
    "revenueType": "String"
  }
]
```

An entry is returned whenever its amount is set, including when the amount is 0. The amounts default to 0, so all three types are typically returned. An entry is left out only if its amount is empty.

</td></tr><tr><td>

revenueEstimate.amount

</td><td>

Estimated amount for the revenue type.Data type: Object

```
"amount": {
  "unit": "String",
  "value": Number
}
```

</td></tr><tr><td>

revenueEstimate.amount.unit

</td><td>

Three-letter currency code of the amount. For example, `USD`.Data type: String

</td></tr><tr><td>

revenueEstimate.amount.value

</td><td>

Amount.Data type: Number

</td></tr><tr><td>

revenueEstimate.revenueType

</td><td>

Type of revenue. For the possible values, see `revenueEstimate`.Data type: String

</td></tr><tr><td>

routeToMarket

</td><td>

Route to market for the opportunity.Table: Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]

Data type: String

</td></tr><tr><td>

salesCycleType

</td><td>

Sales cycle type of the opportunity.Data type: String

</td></tr><tr><td>

salesOpportunityItem

</td><td>

List of opportunity line items.Data type: Array of Objects

```
"salesOpportunityItem": [
  {
    "id": "String",
    "number": "String",
    "product": {Object},
    "productOffering": {Object},
    "quantity": "String",
    "quoteItem": [Array],
    "revenueEstimate": [Array],
    "salesOpportunityItemRelationship": [Array],
    "termMonth": "String",
    "unitOfMeasure": "String",
    "@type": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.id

</td><td>

Sys\_id of the opportunity line item.Table: Opportunity Line Item \[sn\_opty\_mgmt\_core\_opportunity\_line\_item\]

Data type: String

</td></tr><tr><td>

salesOpportunityItem.number

</td><td>

Number of the opportunity line item record. For example, `OPTYL0001009`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product

</td><td>

Product details for the line item, including its characteristics, specification, and service locations.Data type: Object

```
"product": {
  "place": [Array],
  "productCharacteristic": [Array],
  "productSpecification": {Object},
  "@referredType": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

salesOpportunityItem.product.place

</td><td>

List of service locations for the line item.Data type: Array of Objects

```
"place": [
  {
    "place": {Object},
    "role": "String",
    "@type": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.product.place.place

</td><td>

Reference to the location.Data type: Object

```
"place": {
  "id": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

salesOpportunityItem.product.place.place.id

</td><td>

Sys\_id of the location.Table: Location \[cmn\_location\]

Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.place.place.@type

</td><td>

This value is always `PlaceRef`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.place.role

</td><td>

This value is always `serviceLocation`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.place.@type

</td><td>

This value is always `Place`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.@referredType

</td><td>

This value is always `Product`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.@type

</td><td>

This value is always `ProductRef`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.productCharacteristic

</td><td>

List of product characteristics for the line item. Each characteristic includes its `name`, its `value`, and `@type`, which is always `ProductCharacteristic`.For a simple characteristic, `value` is a string. For a complex characteristic, `value` is an object or an array of objects, keyed by the names of the related characteristics. If the stored value can't be converted, the raw stored JSON string is returned instead. For example:

```
{
  "@type": "ProductCharacteristic",
  "name": "Routing Addresses",
  "value": {
    "Address Supplier": "Vocus",
    "Route": {
      "Static": [
        {
          "Next Hop": "10.0.0.1",
          "Prefix": "10.0.0.0/24"
        }
      ]
    },
    "Routing Type": "Static"
  }
}
```

Data type: Array of Objects

```
"productCharacteristic": [
  {
    "name": "String",
    "value": String, Object, or Array,
    "@type": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.product.productSpecification

</td><td>

Product specification for the line item, with its version details. `@type` is always `ProductSpecificationRef`, and `@referredType` is always `ProductSpecification`. Data type: Object

```
"productSpecification": {
  "id": "String",
  "internalId": "String",
  "internalVersion": "String",
  "name": "String",
  "version": "String",
  "@referredType": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

salesOpportunityItem.productOffering

</td><td>

Product offering for the line item, with its version details. Returns an empty object if the line item has no product offering.Data type: Object

```
"productOffering": {
  "id": "String",
  "internalId": "String",
  "internalVersion": "String",
  "name": "String",
  "version": "String",
  "@referredType": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

salesOpportunityItem.productOffering.id

</td><td>

External ID of the product offering, if it has one. Otherwise, the sys\_id of the initial version of the product offering.Table: Product Offering \[sn\_prd\_pm\_product\_offering\]

Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.internalId

</td><td>

Sys\_id of the product offering.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.internalVersion

</td><td>

Version of record of the product offering.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.name

</td><td>

Name of the product offering.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.version

</td><td>

External version of the product offering. Can be an empty string.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.@referredType

</td><td>

This value is always `ProductOffering`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.@type

</td><td>

This value is always `ProductOfferingRef`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.quantity

</td><td>

Quantity of the product offering on the line item. Only returned if set. For example, `"1"`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.quoteItem

</td><td>

List of quote line items that the opportunity line item references.Data type: Array of Objects

```
"quoteItem": [
  {
    "quoteId": "String",
    "quoteItemId": "String",
    "@referredType": "String",
    "@type": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.quoteItem.quoteId

</td><td>

Sys\_id of the quote.Data type: String

</td></tr><tr><td>

salesOpportunityItem.quoteItem.quoteItemId

</td><td>

Sys\_id of the quote line item.Data type: String

</td></tr><tr><td>

salesOpportunityItem.quoteItem.@referredType

</td><td>

This value is always `QuoteItem`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.quoteItem.@type

</td><td>

This value is always `QuoteItemRef`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.revenueEstimate

</td><td>

Estimated revenue for the line item and its child line items. Read-only. Each entry is identified by its `revenueType`.Possible `revenueType` values:

-   `oneTime`: Cumulative one-time price.
-   `recurring`: Cumulative ARR.
-   `ACV`: Cumulative ACV.

Each entry has the same structure as the opportunity-level `revenueEstimate`.

Data type: Array of Objects

```
"revenueEstimate": [
  {
    "amount": {
      "unit": "String",
      "value": Number
    },
    "revenueType": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.salesOpportunityItemRelationship

</td><td>

List of relationships between this line item and other line items on the same opportunity, such as a bundled offering and its child offerings.Data type: Array of Objects

```
"salesOpportunityItemRelationship": [
  {
    "id": "String",
    "relationshipType": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.salesOpportunityItemRelationship.id

</td><td>

Sys\_id of the related line item.Data type: String

</td></tr><tr><td>

salesOpportunityItem.salesOpportunityItemRelationship.relationshipType

</td><td>

Type of relationship.Possible values:

-   `HasChild`: The related line item is a child of this line item.
-   `HasParent`: The related line item is the parent of this line item.

Data type: String

</td></tr><tr><td>

salesOpportunityItem.termMonth

</td><td>

Term of the line item, in months. Only returned if the line item has a value. The API doesn't set this value. For example, `"12"`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.unitOfMeasure

</td><td>

Unit of measure for the line item. Only returned if the line item has a value. The API doesn't set this value. For example, `Each`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.@type

</td><td>

This value is always `SalesOpportunityItem`.Data type: String

</td></tr><tr><td>

stage

</td><td>

Current stage of the opportunity.Data type: String

</td></tr><tr><td>

winReason

</td><td>

Reason the opportunity was won, as the display value of the choice. Only returned if set.Data type: String

</td></tr><tr><td>

@type

</td><td>

This value is always `SalesOpportunity`.Data type: String

</td></tr></tbody>
</table>Error responses use the TMF630 error format and include the following parameters.

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

code

</td><td>

Error code. For example, `60` when the resource isn't found.Data type: Number

</td></tr><tr><td>

details

</td><td>

List of individual problems with the request. All problems are returned in one response. Each entry includes a `message` and the `datapath` of the field that caused the problem, such as `/relatedParty[0]`.Data type: Array of Objects

```
"details": [
  {
    "datapath": "String",
    "message": "String"
  }
]
```

</td></tr><tr><td>

message

</td><td>

Description of the error.Data type: String

</td></tr><tr><td>

reason

</td><td>

Reason for the error.Data type: String

</td></tr></tbody>
</table>### cURL request

This example retrieves one opportunity that has a line item with the Premium SD-WAN Offering product offering.

```
curl "https://instance.servicenow.com/api/sn_tmf_api/opportunitymanagement/salesOpportunity?salesOpportunityItem.productOffering.name=Premium%20SD-WAN%20Offering&limit=1" \
--request GET \
--header "Accept:application/json" \
--user 'username':'password'
```

Response body.

```
[
  {
    "id": "049567cd97bc931022937a5de053af2e",
    "href": "/api/sn_tmf_api/v1/opportunitymanagement/salesOpportunity/049567cd97bc931022937a5de053af2e",
    "@type": "SalesOpportunity",
    "opportunityNumber": "OPTY0001098",
    "name": "SD-WAN service for Funco Intl",
    "creationDate": "2026-11-25 11:27:25",
    "stage": "Qualification",
    "routeToMarket": "Direct",
    "dealType": "Direct",
    "salesCycleType": "New Business",
    "revenueEstimate": [
      {
        "amount": {
          "unit": "USD",
          "value": 0
        },
        "revenueType": "oneTime"
      },
      {
        "amount": {
          "unit": "USD",
          "value": 2400
        },
        "revenueType": "recurring"
      },
      {
        "amount": {
          "unit": "USD",
          "value": 2400
        },
        "revenueType": "ACV"
      }
    ],
    "dealSize": {
      "currency": "USD",
      "value": 0
    },
    "relatedParty": [
      {
        "role": "Account",
        "@type": "Account",
        "partyOrPartyRole": {
          "id": "ffc68911c35420105252716b7d40dd55",
          "name": "Funco Intl",
          "@type": "PartyRef"
        }
      }
    ],
    "note": [
      {
        "author": "System",
        "date": "2026-11-25T11:27:35.000Z",
        "text": "Opportunity Line Item [code]<a href='/sn_opty_mgmt_core_opportunity_line_item.do?sys_id=0095e7cd97bc931022937a5de053aff9'>OPTYL0001290</a>[/code] has been updated \n[code] <b> Unit List Price </b> [/code] $200.00 [code] <i>was</i> [/code] $0.00"
      },
      {
        "author": "System Administrator",
        "date": "2026-11-25T11:27:26.000Z",
        "text": "Opportunity Line Item [code]<a href='/sn_opty_mgmt_core_opportunity_line_item.do?sys_id=0095e7cd97bc931022937a5de053aff9'>OPTYL0001290</a>[/code] has been created \n[code] <b> Product Offering </b> [/code] Premium SD-WAN Offering\n[code] <b> Quantity </b> [/code] 1\n[code] <b> Unit of Measure </b> [/code] Each\n[code] <b> Price List </b> [/code] Standard Price List"
      }
    ],
    "salesOpportunityItem": [
      {
        "id": "00952bcd97bc931022937a5de053af28",
        "number": "OPTYL0001293",
        "@type": "SalesOpportunityItem",
        "quantity": "1",
        "unitOfMeasure": "Each",
        "termMonth": "12",
        "productOffering": {
          "id": "69017a0f536520103b6bddeeff7b127d",
          "name": "Premium SD-WAN Offering",
          "version": "",
          "internalVersion": "1",
          "internalId": "69017a0f536520103b6bddeeff7b127d",
          "@type": "ProductOfferingRef",
          "@referredType": "ProductOffering"
        },
        "product": {
          "@type": "ProductRef",
          "@referredType": "Product",
          "productSpecification": {
            "id": "a6514bd3534560102f18ddeeff7b1247",
            "name": "SD-WAN Security",
            "version": "",
            "internalVersion": "1",
            "internalId": "a6514bd3534560102f18ddeeff7b1247",
            "@type": "ProductSpecificationRef",
            "@referredType": "ProductSpecification"
          },
          "productCharacteristic": [
            {
              "name": "Security Type",
              "value": "Base",
              "@type": "ProductCharacteristic"
            }
          ]
        },
        "revenueEstimate": [
          {
            "amount": {
              "unit": "USD",
              "value": 0
            },
            "revenueType": "oneTime"
          },
          {
            "amount": {
              "unit": "USD",
              "value": 0
            },
            "revenueType": "recurring"
          },
          {
            "amount": {
              "unit": "USD",
              "value": 0
            },
            "revenueType": "ACV"
          }
        ],
        "salesOpportunityItemRelationship": [
          {
            "id": "0095e7cd97bc931022937a5de053aff9",
            "relationshipType": "HasParent"
          }
        ]
      },
      {
        "id": "0095e7cd97bc931022937a5de053aff9",
        "number": "OPTYL0001290",
        "@type": "SalesOpportunityItem",
        "quantity": "1",
        "unitOfMeasure": "Each",
        "termMonth": "12",
        "productOffering": {
          "id": "69017a0f536520103b6bddeeff7b127d",
          "name": "Premium SD-WAN Offering",
          "version": "",
          "internalVersion": "1",
          "internalId": "69017a0f536520103b6bddeeff7b127d",
          "@type": "ProductOfferingRef",
          "@referredType": "ProductOffering"
        },
        "product": {
          "@type": "ProductRef",
          "@referredType": "Product",
          "productSpecification": {
            "id": "cfe5ef6a53702010cd6dddeeff7b12f6",
            "name": "SD-WAN Service Package",
            "version": "",
            "internalVersion": "1",
            "internalId": "cfe5ef6a53702010cd6dddeeff7b12f6",
            "@type": "ProductSpecificationRef",
            "@referredType": "ProductSpecification"
          }
        },
        "revenueEstimate": [
          {
            "amount": {
              "unit": "USD",
              "value": 0
            },
            "revenueType": "oneTime"
          },
          {
            "amount": {
              "unit": "USD",
              "value": 2400
            },
            "revenueType": "recurring"
          },
          {
            "amount": {
              "unit": "USD",
              "value": 2400
            },
            "revenueType": "ACV"
          }
        ],
        "salesOpportunityItemRelationship": [
          {
            "id": "00952bcd97bc931022937a5de053af28",
            "relationshipType": "HasChild"
          },
          {
            "id": "4895e7cd97bc931022937a5de053afff",
            "relationshipType": "HasChild"
          },
          {
            "id": "cc952bcd97bc931022937a5de053af0a",
            "relationshipType": "HasChild"
          }
        ]
      },
      {
        "id": "4895e7cd97bc931022937a5de053afff",
        "number": "OPTYL0001291",
        "@type": "SalesOpportunityItem",
        "quantity": "1",
        "unitOfMeasure": "Each",
        "termMonth": "12",
        "productOffering": {
          "id": "69017a0f536520103b6bddeeff7b127d",
          "name": "Premium SD-WAN Offering",
          "version": "",
          "internalVersion": "1",
          "internalId": "69017a0f536520103b6bddeeff7b127d",
          "@type": "ProductOfferingRef",
          "@referredType": "ProductOffering"
        },
        "product": {
          "@type": "ProductRef",
          "@referredType": "Product",
          "productSpecification": {
            "id": "39b627aa53702010cd6dddeeff7b1202",
            "name": "SD-WAN Edge Device",
            "version": "",
            "internalVersion": "1",
            "internalId": "39b627aa53702010cd6dddeeff7b1202",
            "@type": "ProductSpecificationRef",
            "@referredType": "ProductSpecification"
          },
          "productCharacteristic": [
            {
              "name": "WAN Optimization",
              "value": "Base",
              "@type": "ProductCharacteristic"
            },
            {
              "name": "Routing",
              "value": "Base",
              "@type": "ProductCharacteristic"
            },
            {
              "name": "CPE Type",
              "value": "Physical",
              "@type": "ProductCharacteristic"
            },
            {
              "name": "CPE Model",
              "value": "ISR",
              "@type": "ProductCharacteristic"
            }
          ]
        },
        "revenueEstimate": [
          {
            "amount": {
              "unit": "USD",
              "value": 0
            },
            "revenueType": "oneTime"
          },
          {
            "amount": {
              "unit": "USD",
              "value": 0
            },
            "revenueType": "recurring"
          },
          {
            "amount": {
              "unit": "USD",
              "value": 0
            },
            "revenueType": "ACV"
          }
        ],
        "salesOpportunityItemRelationship": [
          {
            "id": "0095e7cd97bc931022937a5de053aff9",
            "relationshipType": "HasParent"
          }
        ]
      },
      {
        "id": "cc952bcd97bc931022937a5de053af0a",
        "number": "OPTYL0001292",
        "@type": "SalesOpportunityItem",
        "quantity": "1",
        "unitOfMeasure": "Each",
        "termMonth": "12",
        "productOffering": {
          "id": "69017a0f536520103b6bddeeff7b127d",
          "name": "Premium SD-WAN Offering",
          "version": "",
          "internalVersion": "1",
          "internalId": "69017a0f536520103b6bddeeff7b127d",
          "@type": "ProductOfferingRef",
          "@referredType": "ProductOffering"
        },
        "product": {
          "@type": "ProductRef",
          "@referredType": "Product",
          "productSpecification": {
            "id": "216663aa53702010cd6dddeeff7b12b5",
            "name": "SD-WAN Controller",
            "version": "",
            "internalVersion": "1",
            "internalId": "216663aa53702010cd6dddeeff7b12b5",
            "@type": "ProductSpecificationRef",
            "@referredType": "ProductSpecification"
          },
          "productCharacteristic": [
            {
              "name": "Tenancy",
              "value": "Base (10 site)",
              "@type": "ProductCharacteristic"
            }
          ]
        },
        "revenueEstimate": [
          {
            "amount": {
              "unit": "USD",
              "value": 0
            },
            "revenueType": "oneTime"
          },
          {
            "amount": {
              "unit": "USD",
              "value": 0
            },
            "revenueType": "recurring"
          },
          {
            "amount": {
              "unit": "USD",
              "value": 0
            },
            "revenueType": "ACV"
          }
        ],
        "salesOpportunityItemRelationship": [
          {
            "id": "0095e7cd97bc931022937a5de053aff9",
            "relationshipType": "HasParent"
          }
        ]
      }
    ]
  }
]
```

## Opportunity Management – GET /sn\_tmf\_api/opportunitymanagement/salesOpportunity/\{id\}

Retrieves a specified opportunity.

Use either the sys\_id or the external ID of the opportunity. This API retrieves opportunity information from the following tables:

-   Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]
-   Opportunity Line Item \[sn\_opty\_mgmt\_core\_opportunity\_line\_item\]
-   Opportunity Line Characteristic \[sn\_opty\_mgmt\_core\_opportunity\_line\_characteristic\]

### URL format

Versioned URL: `/api/sn_tmf_api/{api_version}/opportunitymanagement/salesOpportunity/{id}`

Default URL: `/api/sn_tmf_api/opportunitymanagement/salesOpportunity/{id}`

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

Sys\_id or external ID of the opportunity to retrieve. The API looks up the value in the Sys ID field first and then in the External ID field.Table: Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]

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
|404|Not found. No opportunity matches the specified sys\_id or external ID.|
|500|Internal server error. An unhandled error occurred while processing the request.|

### Response body parameters \(JSON\)

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

contact

</td><td>

Sys\_id of the primary contact of the opportunity. Only returned if a contact is set. Contacts associated with the opportunity are also returned in `relatedParty`.Data type: String

</td></tr><tr><td>

creationDate

</td><td>

Date and time the opportunity was created, in the format `YYYY-MM-DD hh:mm:ss`. For example, `2026-11-04 08:01:13`.Data type: String

</td></tr><tr><td>

dealSize

</td><td>

Estimated deal size of the opportunity, as a currency and an amount. Only returned if a deal size is set on the opportunity.Data type: Object

```
"dealSize": {
  "currency": "String",
  "value": Number
}
```

</td></tr><tr><td>

dealSize.currency

</td><td>

Three-letter currency code of the deal size. For example, `USD`.Data type: String

</td></tr><tr><td>

dealSize.value

</td><td>

Amount of the deal size.Data type: Number

</td></tr><tr><td>

dealType

</td><td>

Type of deal for the opportunity.Table: Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]

Data type: String

</td></tr><tr><td>

description

</td><td>

Description of the opportunity.Data type: String

</td></tr><tr><td>

externalId

</td><td>

External ID of the opportunity.Data type: String

</td></tr><tr><td>

externalSystem

</td><td>

Name of the external system that the opportunity came from.Data type: String

</td></tr><tr><td>

href

</td><td>

Relative link to the opportunity.Data type: String

</td></tr><tr><td>

id

</td><td>

Sys\_id of the opportunity.Table: Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]

Data type: String

</td></tr><tr><td>

industry

</td><td>

Industry of the opportunity.Table: Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]

Data type: String

</td></tr><tr><td>

lossReason

</td><td>

Reason the opportunity was lost, as the display value of the choice. Only returned if set.Data type: String

</td></tr><tr><td>

lostTo

</td><td>

Who the opportunity was lost to. Only returned if set.Data type: String

</td></tr><tr><td>

name

</td><td>

Name of the opportunity. Maps to the Short description field.Data type: String

</td></tr><tr><td>

note

</td><td>

List of work notes on the opportunity. Includes notes that the system adds, such as when a line item or an associated contact is created or updated. The text of these notes can include HTML links and formatting tags.Data type: Array of Objects

```
"note": [
  {
    "author": "String",
    "date": "String",
    "text": "String"
  }
]
```

</td></tr><tr><td>

note.author

</td><td>

Name of the user who added the note.Data type: String

</td></tr><tr><td>

note.date

</td><td>

Date and time the note was added.Data type: String

</td></tr><tr><td>

note.text

</td><td>

Text of the note.Data type: String

</td></tr><tr><td>

opportunityNumber

</td><td>

Number of the opportunity record. For example, `OPTY0001001`.Data type: String

</td></tr><tr><td>

outcomeNotes

</td><td>

Notes about the outcome of the opportunity. Only returned if set.Data type: String

</td></tr><tr><td>

owner

</td><td>

Sys\_id of the user assigned to the opportunity. Only returned if a user is assigned. The owner isn't returned as a related party.Table: User \[sys\_user\]

Data type: String

</td></tr><tr><td>

primaryQuote

</td><td>

Sys\_id of the primary quote for the opportunity. Only returned when Quote Management is active.Data type: String

</td></tr><tr><td>

probability

</td><td>

Probability, as a whole-number percentage, that the opportunity will close. For example, `"80"`.Data type: String

</td></tr><tr><td>

quote

</td><td>

List of all quotes linked to the opportunity. Returned together with `primaryQuote`. Only returned when Quote Management is active.Data type: Array of Objects

```
"quote": [
  {
    "id": "String",
    "@referredType": "String",
    "@type": "String"
  }
]
```

</td></tr><tr><td>

quote.id

</td><td>

Sys\_id of the quote.Data type: String

</td></tr><tr><td>

quote.@referredType

</td><td>

This value is always `Quote`.Data type: String

</td></tr><tr><td>

quote.@type

</td><td>

This value is always `QuoteRef`.Data type: String

</td></tr><tr><td>

rating

</td><td>

Rating of the opportunity, as the display value of the choice. The base system includes the following values. Your administrator can add more.Possible values:

-   `At Risk`
-   `Critical`
-   `Healthy`
-   `On Track`

Data type: String

</td></tr><tr><td>

relatedParty

</td><td>

List of parties related to the opportunity: the account or consumer, and any associated contacts. The consumer is only returned if the opportunity has no account. The owner isn't returned as a related party.Data type: Array of Objects

```
"relatedParty": [
  {
    "partyOrPartyRole": {Object},
    "role": "String",
    "@type": "String"
  }
]
```

</td></tr><tr><td>

relatedParty.partyOrPartyRole

</td><td>

Party referenced by this related-party entry.Data type: Object

```
"partyOrPartyRole": {
  "id": "String",
  "name": "String",
  "@referredType": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

relatedParty.partyOrPartyRole.id

</td><td>

Sys\_id of the party record, such as the account, consumer, or contact.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.name

</td><td>

Name of the party.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.@type

</td><td>

This value is always `PartyRef`.Data type: String

</td></tr><tr><td>

relatedParty.role

</td><td>

Role of the party in the context of the opportunity.Possible values:

-   `Account`: Account associated with the opportunity.
-   `Consumer`: Consumer associated with the opportunity.
-   For an associated contact, the display value of the contact's opportunity role, such as `Decision maker`. An empty string if the contact has no role.

Data type: String

</td></tr><tr><td>

relatedParty.@type

</td><td>

Type of related-party reference. Valid values:

-   `Account`
-   `Consumer`
-   `Contact`

Data type: String

</td></tr><tr><td>

revenueEstimate

</td><td>

Estimated revenue for the opportunity. Read-only. Each entry is identified by its `revenueType`.Possible `revenueType` values:

-   `oneTime`: Total one-time price.
-   `recurring`: Total annual recurring revenue \(ARR\).
-   `ACV`: Total annual contract value \(ACV\).

Data type: Array of Objects

```
"revenueEstimate": [
  {
    "amount": {Object},
    "revenueType": "String"
  }
]
```

An entry is returned whenever its amount is set, including when the amount is 0. The amounts default to 0, so all three types are typically returned. An entry is left out only if its amount is empty.

</td></tr><tr><td>

revenueEstimate.amount

</td><td>

Estimated amount for the revenue type.Data type: Object

```
"amount": {
  "unit": "String",
  "value": Number
}
```

</td></tr><tr><td>

revenueEstimate.amount.unit

</td><td>

Three-letter currency code of the amount. For example, `USD`.Data type: String

</td></tr><tr><td>

revenueEstimate.amount.value

</td><td>

Amount.Data type: Number

</td></tr><tr><td>

revenueEstimate.revenueType

</td><td>

Type of revenue. For the possible values, see `revenueEstimate`.Data type: String

</td></tr><tr><td>

routeToMarket

</td><td>

Route to market for the opportunity.Table: Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]

Data type: String

</td></tr><tr><td>

salesCycleType

</td><td>

Sales cycle type of the opportunity.Data type: String

</td></tr><tr><td>

salesOpportunityItem

</td><td>

List of opportunity line items.Data type: Array of Objects

```
"salesOpportunityItem": [
  {
    "id": "String",
    "number": "String",
    "product": {Object},
    "productOffering": {Object},
    "quantity": "String",
    "quoteItem": [Array],
    "revenueEstimate": [Array],
    "salesOpportunityItemRelationship": [Array],
    "termMonth": "String",
    "unitOfMeasure": "String",
    "@type": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.id

</td><td>

Sys\_id of the opportunity line item.Table: Opportunity Line Item \[sn\_opty\_mgmt\_core\_opportunity\_line\_item\]

Data type: String

</td></tr><tr><td>

salesOpportunityItem.number

</td><td>

Number of the opportunity line item record. For example, `OPTYL0001009`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product

</td><td>

Product details for the line item, including its characteristics, specification, and service locations.Data type: Object

```
"product": {
  "place": [Array],
  "productCharacteristic": [Array],
  "productSpecification": {Object},
  "@referredType": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

salesOpportunityItem.product.place

</td><td>

List of service locations for the line item.Data type: Array of Objects

```
"place": [
  {
    "place": {Object},
    "role": "String",
    "@type": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.product.place.place

</td><td>

Reference to the location.Data type: Object

```
"place": {
  "id": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

salesOpportunityItem.product.place.place.id

</td><td>

Sys\_id of the location.Table: Location \[cmn\_location\]

Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.place.place.@type

</td><td>

This value is always `PlaceRef`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.place.role

</td><td>

This value is always `serviceLocation`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.place.@type

</td><td>

This value is always `Place`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.@referredType

</td><td>

This value is always `Product`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.@type

</td><td>

This value is always `ProductRef`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.productCharacteristic

</td><td>

List of product characteristics for the line item. Each characteristic includes its `name`, its `value`, and `@type`, which is always `ProductCharacteristic`.For a simple characteristic, `value` is a string. For a complex characteristic, `value` is an object or an array of objects, keyed by the names of the related characteristics. If the stored value can't be converted, the raw stored JSON string is returned instead. For example:

```
{
  "@type": "ProductCharacteristic",
  "name": "Routing Addresses",
  "value": {
    "Address Supplier": "Vocus",
    "Route": {
      "Static": [
        {
          "Next Hop": "10.0.0.1",
          "Prefix": "10.0.0.0/24"
        }
      ]
    },
    "Routing Type": "Static"
  }
}
```

Data type: Array of Objects

```
"productCharacteristic": [
  {
    "name": "String",
    "value": String, Object, or Array,
    "@type": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.product.productSpecification

</td><td>

Product specification for the line item, with its version details. `@type` is always `ProductSpecificationRef`, and `@referredType` is always `ProductSpecification`. Data type: Object

```
"productSpecification": {
  "id": "String",
  "internalId": "String",
  "internalVersion": "String",
  "name": "String",
  "version": "String",
  "@referredType": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

salesOpportunityItem.productOffering

</td><td>

Product offering for the line item, with its version details. Returns an empty object if the line item has no product offering.Data type: Object

```
"productOffering": {
  "id": "String",
  "internalId": "String",
  "internalVersion": "String",
  "name": "String",
  "version": "String",
  "@referredType": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

salesOpportunityItem.productOffering.id

</td><td>

External ID of the product offering, if it has one. Otherwise, the sys\_id of the initial version of the product offering.Table: Product Offering \[sn\_prd\_pm\_product\_offering\]

Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.internalId

</td><td>

Sys\_id of the product offering.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.internalVersion

</td><td>

Version of record of the product offering.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.name

</td><td>

Name of the product offering.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.version

</td><td>

External version of the product offering. Can be an empty string.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.@referredType

</td><td>

This value is always `ProductOffering`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.@type

</td><td>

This value is always `ProductOfferingRef`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.quantity

</td><td>

Quantity of the product offering on the line item. Only returned if set. For example, `"1"`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.quoteItem

</td><td>

List of quote line items that the opportunity line item references.Data type: Array of Objects

```
"quoteItem": [
  {
    "quoteId": "String",
    "quoteItemId": "String",
    "@referredType": "String",
    "@type": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.quoteItem.quoteId

</td><td>

Sys\_id of the quote.Data type: String

</td></tr><tr><td>

salesOpportunityItem.quoteItem.quoteItemId

</td><td>

Sys\_id of the quote line item.Data type: String

</td></tr><tr><td>

salesOpportunityItem.quoteItem.@referredType

</td><td>

This value is always `QuoteItem`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.quoteItem.@type

</td><td>

This value is always `QuoteItemRef`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.revenueEstimate

</td><td>

Estimated revenue for the line item and its child line items. Read-only. Each entry is identified by its `revenueType`.Possible `revenueType` values:

-   `oneTime`: Cumulative one-time price.
-   `recurring`: Cumulative ARR.
-   `ACV`: Cumulative ACV.

Each entry has the same structure as the opportunity-level `revenueEstimate`.

Data type: Array of Objects

```
"revenueEstimate": [
  {
    "amount": {
      "unit": "String",
      "value": Number
    },
    "revenueType": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.salesOpportunityItemRelationship

</td><td>

List of relationships between this line item and other line items on the same opportunity, such as a bundled offering and its child offerings.Data type: Array of Objects

```
"salesOpportunityItemRelationship": [
  {
    "id": "String",
    "relationshipType": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.salesOpportunityItemRelationship.id

</td><td>

Sys\_id of the related line item.Data type: String

</td></tr><tr><td>

salesOpportunityItem.salesOpportunityItemRelationship.relationshipType

</td><td>

Type of relationship.Possible values:

-   `HasChild`: The related line item is a child of this line item.
-   `HasParent`: The related line item is the parent of this line item.

Data type: String

</td></tr><tr><td>

salesOpportunityItem.termMonth

</td><td>

Term of the line item, in months. Only returned if the line item has a value. The API doesn't set this value. For example, `"12"`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.unitOfMeasure

</td><td>

Unit of measure for the line item. Only returned if the line item has a value. The API doesn't set this value. For example, `Each`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.@type

</td><td>

This value is always `SalesOpportunityItem`.Data type: String

</td></tr><tr><td>

stage

</td><td>

Current stage of the opportunity.Data type: String

</td></tr><tr><td>

winReason

</td><td>

Reason the opportunity was won, as the display value of the choice. Only returned if set.Data type: String

</td></tr><tr><td>

@type

</td><td>

This value is always `SalesOpportunity`.Data type: String

</td></tr></tbody>
</table>Error responses use the TMF630 error format and include the following parameters.

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

code

</td><td>

Error code. For example, `60` when the resource isn't found.Data type: Number

</td></tr><tr><td>

details

</td><td>

List of individual problems with the request. All problems are returned in one response. Each entry includes a `message` and the `datapath` of the field that caused the problem, such as `/relatedParty[0]`.Data type: Array of Objects

```
"details": [
  {
    "datapath": "String",
    "message": "String"
  }
]
```

</td></tr><tr><td>

message

</td><td>

Description of the error.Data type: String

</td></tr><tr><td>

reason

</td><td>

Reason for the error.Data type: String

</td></tr></tbody>
</table>### cURL request

This example retrieves an opportunity by sys\_id.

```
curl "https://instance.servicenow.com/api/sn_tmf_api/opportunitymanagement/salesOpportunity/eafc6216c31c5b105919a5677a013153" \
--request GET \
--header "Accept:application/json" \
--user 'username':'password'
```

Response body.

```
{
  "id": "eafc6216c31c5b105919a5677a013153",
  "href": "/api/sn_tmf_api/v1/opportunitymanagement/salesOpportunity/eafc6216c31c5b105919a5677a013153",
  "@type": "SalesOpportunity",
  "opportunityNumber": "OPTY0001010",
  "name": "Support plan bundle",
  "description": "Premium support plan with add-on services",
  "creationDate": "2026-11-04 08:01:13",
  "externalId": "12345",
  "externalSystem": "CRM",
  "stage": "Qualify",
  "routeToMarket": "Direct",
  "dealType": "Direct",
  "probability": "80",
  "industry": "Healthcare",
  "contact": "eaf68911c35420105252716b7d40ddde",
  "owner": "31cbccccf19b3110f8777d7194f166ce",
  "salesCycleType": "NEWCUST",
  "revenueEstimate": [
    {
      "amount": {
        "unit": "USD",
        "value": 0
      },
      "revenueType": "oneTime"
    },
    {
      "amount": {
        "unit": "USD",
        "value": 0
      },
      "revenueType": "recurring"
    },
    {
      "amount": {
        "unit": "USD",
        "value": 0
      },
      "revenueType": "ACV"
    }
  ],
  "dealSize": {
    "currency": "CHF",
    "value": 100
  },
  "primaryQuote": "8ed03f70c3b053105919a5677a0131c8",
  "salesOpportunityItem": [
    {
      "id": "7afc2656c31c5b105919a5677a0131d1",
      "number": "OPTYL0001009",
      "@type": "SalesOpportunityItem",
      "quantity": "1",
      "unitOfMeasure": "Each",
      "termMonth": "12",
      "productOffering": {
        "id": "f4f5e642a5260210f8774c9b4be6cefc",
        "name": "On-site Troubleshooting Assistance",
        "version": "",
        "internalVersion": "1",
        "internalId": "f4f5e642a5260210f8774c9b4be6cefc",
        "@type": "ProductOfferingRef",
        "@referredType": "ProductOffering"
      },
      "product": {
        "@type": "ProductRef",
        "@referredType": "Product",
        "place": [
          {
            "@type": "Place",
            "role": "serviceLocation",
            "place": {
              "id": "920cf6ac73d423002728660c4cf6a799",
              "@type": "PlaceRef"
            }
          }
        ]
      },
      "revenueEstimate": [
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "oneTime"
        },
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "recurring"
        },
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "ACV"
        }
      ],
      "salesOpportunityItemRelationship": [
        {
          "id": "aefc2656c31c5b105919a5677a013195",
          "relationshipType": "HasParent"
        }
      ],
      "quoteItem": [
        {
          "quoteId": "8ed03f70c3b053105919a5677a0131c8",
          "quoteItemId": "12d03f70c3b053105919a5677a0131e7",
          "@type": "QuoteItemRef",
          "@referredType": "QuoteItem"
        }
      ]
    },
    {
      "id": "7efc2656c31c5b105919a5677a0131d3",
      "number": "OPTYL0001010",
      "@type": "SalesOpportunityItem",
      "quantity": "1",
      "unitOfMeasure": "Each",
      "termMonth": "12",
      "productOffering": {
        "id": "c728ea06a5260210f8774c9b4be6cead",
        "name": "Return and Repair Hardware Replacement",
        "version": "",
        "internalVersion": "1",
        "internalId": "c728ea06a5260210f8774c9b4be6cead",
        "@type": "ProductOfferingRef",
        "@referredType": "ProductOffering"
      },
      "product": {
        "@type": "ProductRef",
        "@referredType": "Product",
        "place": [
          {
            "@type": "Place",
            "role": "serviceLocation",
            "place": {
              "id": "920cf6ac73d423002728660c4cf6a799",
              "@type": "PlaceRef"
            }
          }
        ]
      },
      "revenueEstimate": [
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "oneTime"
        },
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "recurring"
        },
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "ACV"
        }
      ],
      "salesOpportunityItemRelationship": [
        {
          "id": "aefc2656c31c5b105919a5677a013195",
          "relationshipType": "HasParent"
        }
      ],
      "quoteItem": [
        {
          "quoteId": "8ed03f70c3b053105919a5677a0131c8",
          "quoteItemId": "9ed03f70c3b053105919a5677a0131e7",
          "@type": "QuoteItemRef",
          "@referredType": "QuoteItem"
        }
      ]
    },
    {
      "id": "aefc2656c31c5b105919a5677a013195",
      "number": "OPTYL0001007",
      "@type": "SalesOpportunityItem",
      "quantity": "1",
      "unitOfMeasure": "Each",
      "termMonth": "12",
      "productOffering": {
        "id": "18c8ee46a5260210f8774c9b4be6ce72",
        "name": "Premium Support Plan",
        "version": "",
        "internalVersion": "1",
        "internalId": "18c8ee46a5260210f8774c9b4be6ce72",
        "@type": "ProductOfferingRef",
        "@referredType": "ProductOffering"
      },
      "product": {
        "@type": "ProductRef",
        "@referredType": "Product",
        "place": [
          {
            "@type": "Place",
            "role": "serviceLocation",
            "place": {
              "id": "920cf6ac73d423002728660c4cf6a799",
              "@type": "PlaceRef"
            }
          }
        ]
      },
      "revenueEstimate": [
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "oneTime"
        },
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "recurring"
        },
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "ACV"
        }
      ],
      "salesOpportunityItemRelationship": [
        {
          "id": "7afc2656c31c5b105919a5677a0131d1",
          "relationshipType": "HasChild"
        },
        {
          "id": "7efc2656c31c5b105919a5677a0131d3",
          "relationshipType": "HasChild"
        },
        {
          "id": "befc2656c31c5b105919a5677a0131a9",
          "relationshipType": "HasChild"
        }
      ],
      "quoteItem": [
        {
          "quoteId": "8ed03f70c3b053105919a5677a0131c8",
          "quoteItemId": "d2d03f70c3b053105919a5677a0131e4",
          "@type": "QuoteItemRef",
          "@referredType": "QuoteItem"
        }
      ]
    },
    {
      "id": "befc2656c31c5b105919a5677a0131a9",
      "number": "OPTYL0001008",
      "@type": "SalesOpportunityItem",
      "quantity": "1",
      "unitOfMeasure": "Each",
      "termMonth": "12",
      "productOffering": {
        "id": "32c7aa46a5260210f8774c9b4be6ce2e",
        "name": "Planned Event Assistance",
        "version": "",
        "internalVersion": "1",
        "internalId": "32c7aa46a5260210f8774c9b4be6ce2e",
        "@type": "ProductOfferingRef",
        "@referredType": "ProductOffering"
      },
      "product": {
        "@type": "ProductRef",
        "@referredType": "Product",
        "place": [
          {
            "@type": "Place",
            "role": "serviceLocation",
            "place": {
              "id": "920cf6ac73d423002728660c4cf6a799",
              "@type": "PlaceRef"
            }
          }
        ]
      },
      "revenueEstimate": [
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "oneTime"
        },
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "recurring"
        },
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "ACV"
        }
      ],
      "salesOpportunityItemRelationship": [
        {
          "id": "aefc2656c31c5b105919a5677a013195",
          "relationshipType": "HasParent"
        }
      ],
      "quoteItem": [
        {
          "quoteId": "8ed03f70c3b053105919a5677a0131c8",
          "quoteItemId": "9ad03f70c3b053105919a5677a0131e8",
          "@type": "QuoteItemRef",
          "@referredType": "QuoteItem"
        }
      ]
    }
  ],
  "relatedParty": [
    {
      "role": "Account",
      "@type": "Account",
      "partyOrPartyRole": {
        "id": "ffc68911c35420105252716b7d40dd55",
        "name": "Funco Intl",
        "@type": "PartyRef"
      }
    },
    {
      "role": "",
      "@type": "Contact",
      "partyOrPartyRole": {
        "id": "51670151c35420105252716b7d40ddfe",
        "name": "Sarah Johnson",
        "@type": "PartyRef"
      }
    },
    {
      "role": "Decision maker",
      "@type": "Contact",
      "partyOrPartyRole": {
        "id": "eaf68911c35420105252716b7d40ddde",
        "name": "Sally Thomas",
        "@type": "PartyRef"
      }
    },
    {
      "role": "Economic buyer",
      "@type": "Contact",
      "partyOrPartyRole": {
        "id": "eaf68911c35420105252716b7d40ddde",
        "name": "Sally Thomas",
        "@type": "PartyRef"
      }
    }
  ],
  "note": [
    {
      "author": "System Administrator",
      "date": "2026-11-24T17:30:34.000Z",
      "text": "Opportunity Team Member [code]<a href='/sn_opty_mgmt_core_opportunity_team_member.do?sys_id=151fafbcc37053105919a5677a01319c'>Owen Ember</a>[/code] has been created \n[code] <b> Member </b> [/code] Owen Ember\n[code] <b> Primary </b> [/code] false"
    },
    {
      "author": "System Administrator",
      "date": "2026-11-24T17:30:34.000Z",
      "text": "Opportunity Associated Contact [code]<a href='/sn_opty_mgmt_core_opportunity_associated_contact.do?sys_id=a11fafbcc37053105919a5677a0131b5'>Sarah Johnson</a>[/code] has been created \n[code] <b> Contact </b> [/code] Sarah Johnson\n[code] <b> Primary </b> [/code] false"
    }
  ],
  "quote": [
    {
      "id": "8ed03f70c3b053105919a5677a0131c8",
      "@type": "QuoteRef",
      "@referredType": "Quote"
    },
    {
      "id": "a86ad757c33c9b105919a5677a0131ba",
      "@type": "QuoteRef",
      "@referredType": "Quote"
    }
  ]
}
```

## Opportunity Management – PATCH /sn\_tmf\_api/opportunitymanagement/salesOpportunity/\{id\}

Updates a specified opportunity.

Only the fields that you include in the request are updated. To clear a field, pass an empty string or, for numeric fields, 0. You can't clear `dealSize` or `probability`. If you omit them or pass an empty value, the current values aren't changed. The response returns the values sent in the request, with the opportunity's `id` and `href` added. If the request includes `dealSize`, the response returns the saved deal size instead of the value that was sent.

There's no limit on the number of line items or related parties in a request. Existing line items are matched by `id`. If the `id` doesn't match an existing line item, a new line item is created. If you add a contact with a role that it already has on the opportunity, no duplicate association is created and a warning is returned. For example: `Contact "Sarah Johnson" already has role (Decision maker) on the opportunity; no new association was created.` Bundle validation applies to updates the same way it applies when you create an opportunity. If you send `termMonth` or `unitOfMeasure` on a line item, they're ignored and aren't saved.

Line items that the update adds are priced in the background, the same way as when you create an opportunity. Prices sent in the request are ignored, and the system calculates them. If pricing can't be started, for example because the opportunity has no price list, the update still succeeds and a warning says that the new line items weren't priced. If the update changes the quantity of an existing line item, the opportunity is repriced.

If a choice value or owner can't be resolved, that field isn't updated and a warning is returned. All validation errors are returned in one response.

### URL format

Versioned URL: `/api/sn_tmf_api/{api_version}/opportunitymanagement/salesOpportunity/{id}`

Default URL: `/api/sn_tmf_api/opportunitymanagement/salesOpportunity/{id}`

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

Sys\_id or external ID of the opportunity to update. The API looks up the value in the Sys ID field first and then in the External ID field.Table: Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]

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

contact

</td><td>

Primary contact of the opportunity. Pass a different contact to change the primary contact. The contact must belong to the account on the opportunity and already be associated with it. If it isn't, or if the contact isn't found, it isn't linked and a warning is returned. If the opportunity has a consumer instead of an account, `contact` is ignored. You can pass the sys\_id or the external ID of the contact.For example: `"contact": "51670151c35420105252716b7d40ddfe"`

Data type: String

</td></tr><tr><td>

dealSize

</td><td>

Estimated deal size of the opportunity, as a currency and an amount. The deal size is saved in the currency that you pass. If you omit `dealSize` or pass `null` or an empty string, the current deal size isn't changed.If `dealSize` isn't an object, or if `currency` or `value` is missing, the request returns an error. If the currency code or the value isn't valid, the deal size isn't saved and the warning `Value {value} is not valid for dealSize` is returned. The rest of the request is still processed.

If the currency code is three letters but isn't a recognized currency, such as `XYZ`, or if the value is negative, the deal size is saved as 0. No warning is returned, but the response shows the saved value of 0.

Data type: Object

```
"dealSize": {
  "currency": "String",
  "value": Number
}
```

</td></tr><tr><td>

dealSize.currency

</td><td>

Required. Three-letter currency code of the deal size. For example, `USD`. Leading and trailing spaces are removed, and the code isn't case-sensitive.Data type: String

</td></tr><tr><td>

dealSize.value

</td><td>

Required. Amount of the deal size. Pass a number or a numeric string. For example, `50000` or `"50000"`. If the value isn't numeric, such as `"abc"`, the deal size isn't updated and a warning is returned. The request still succeeds.Data type: Number or String

</td></tr><tr><td>

dealType

</td><td>

Type of deal for the opportunity. Pass the display value. The value must be valid and compatible with `routeToMarket`. Otherwise, the request returns an error and nothing is saved.Data type: String

</td></tr><tr><td>

description

</td><td>

Description of the opportunity.Data type: String

</td></tr><tr><td>

industry

</td><td>

Industry of the opportunity. Pass the display value of one industry, as a single string. If the value isn't valid, the industry isn't saved and a warning is returned. The rest of the request is still processed.Data type: String

</td></tr><tr><td>

name

</td><td>

Name of the opportunity.Data type: String

</td></tr><tr><td>

note

</td><td>

List of notes. Only the first note with non-blank text is added, as a new work note. Only `text` is processed. If you send `author` or `date`, they're ignored. Existing notes aren't changed.Data type: Array of Objects

```
"note": [
  {
    "text": "String"
  }
]
```

</td></tr><tr><td>

owner

</td><td>

Sys\_id of the user assigned to the opportunity. If the sys\_id doesn't match a user, the owner isn't set and a warning is returned. The rest of the request is still processed.Table: User \[sys\_user\]

Data type: String

</td></tr><tr><td>

probability

</td><td>

Probability, as a whole-number percentage, that the opportunity will close. Spaces before or after the number are ignored. If the value isn't a whole number, it isn't saved and a warning is returned. The rest of the request is still processed.Data type: Number or String

</td></tr><tr><td>

rating

</td><td>

Rating of the opportunity. Pass the display label of an active rating choice, such as On Track. If the value doesn't match a label exactly, the rating isn't updated and a warning is returned.Data type: String

</td></tr><tr><td>

relatedParty

</td><td>

List of associated contacts to add to the opportunity. Only entries whose `@type` is `Contact` are processed. Account and consumer entries, and entries with any other type, are ignored.You can add a contact with a new or existing role, or add a new role to an existing contact. You can't remove a contact or change a contact's role. The `role` must match the name of a related party configuration \[sn\_customerservice\_related\_party\_configuration\] record. The match isn't case-sensitive. Each new association is saved in the Opportunity Associated Contact \[sn\_opty\_mgmt\_core\_opportunity\_associated\_contact\] table.

Each contact must belong to the account on the opportunity. If it doesn't, or if the contact isn't found, it isn't added and a warning is returned. If the opportunity has a consumer instead of an account, contacts are ignored. You can pass the sys\_id or the external ID of the contact.

Data type: Array of Objects

```
"relatedParty": [
  {
    "partyOrPartyRole": {
      "id": "String",
      "@referredType": "Individual",
      "@type": "PartyRef"
    },
    "role": "String",
    "@type": "Contact"
  }
]
```

</td></tr><tr><td>

routeToMarket

</td><td>

Route to market for the opportunity.Data type: String

</td></tr><tr><td>

salesCycleType

</td><td>

Sales cycle type of the opportunity. Pass the code of the sales cycle type, such as `NEWCUST`. The value is matched against the Code field of the Sales Cycle Type \[sn\_opty\_mgmt\_core\_sales\_cycle\_type\] table. If you update only one of `salesCycleType` or `stage`, the new value must be consistent with the opportunity's current value for the other. A mismatch returns an error.Data type: String

</td></tr><tr><td>

salesOpportunityItem

</td><td>

List of line items to add or update. Each line item that you include requires its `id` and a `productOffering` object with `id`, `@type`, and `@referredType`. The quantity must be a positive integer.You can add the following line items:

-   A new top-level line item.
-   A new child line item under an existing line item.
-   A new parent line item with one or more new child line items.

You can't add a new parent line item to an existing child line item. To add a child line item under an existing line item, include a `salesOpportunityItemRelationship` entry with `relationshipType` set to `HasParent` and the `id` of the existing line item.

Existing line items are matched by `id`, as a sys\_id or an external ID, within this opportunity only. You can update the following:

-   Quantity. Zero or a negative quantity is rejected.
-   Service location, in `product.place`. Pass the sys\_id or the external ID of the location. An invalid ID returns an error.
-   Characteristics, in `product.productCharacteristic`. Only characteristics that already exist on the line item are updated. Each characteristic is updated separately, and characteristics that you don't include aren't changed. If a value isn't valid, or the characteristic isn't associated with the product offering, the characteristic isn't changed and a warning is returned. If a complex characteristic value can't be mapped, the value isn't changed and the warning `mapping failed for {name}` is returned.

Data type: Array of Objects

```
"salesOpportunityItem": [
  {
    "id": "String",
    "product": {
      "place": [Array],
      "productCharacteristic": [
        {
          "name": "String",
          "value": "String"
        }
      ]
    },
    "productOffering": {
      "id": "String",
      "@referredType": "ProductOffering",
      "@type": "ProductOfferingRef"
    },
    "quantity": "String",
    "salesOpportunityItemRelationship": [Array],
    "@type": "SalesOpportunityItem"
  }
]
```

</td></tr><tr><td>

stage

</td><td>

Stage of the opportunity. See `salesCycleType` for consistency rules.Data type: String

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

Successful. The opportunity was updated.

</td></tr><tr><td>

400

</td><td>

Bad request. Possible causes:-   The request body is missing or fails schema validation.
-   A value isn't valid, such as `dealType`, `routeToMarket`, a location, or a quantity.
-   `dealSize` isn't an object, or it's missing `currency` or `value`.
-   `salesCycleType` and `stage` don't match.
-   A bundle, catalog, or line item hierarchy rule isn't met.
-   An error occurred while the request was processed. The error code in the response indicates an internal error.

</td></tr><tr><td>

404

</td><td>

Not found. No opportunity matches the specified sys\_id or external ID.

</td></tr><tr><td>

500

</td><td>

Internal server error. An unhandled error occurred while updating the opportunity.

</td></tr></tbody>
</table>### Response body parameters \(JSON\)

The response returns the values sent in the request, with `href` and `id` added, and `internalId` added to each `productOffering` and `productSpecification`. If the request includes `dealSize`, the response returns the saved deal size instead of the value that was sent. The parameters are described in the following table.

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

contact

</td><td>

Sys\_id of the primary contact of the opportunity. Only returned if a contact is set. Contacts associated with the opportunity are also returned in `relatedParty`.Data type: String

</td></tr><tr><td>

creationDate

</td><td>

Date and time the opportunity was created, in the format `YYYY-MM-DD hh:mm:ss`. For example, `2026-11-04 08:01:13`.Data type: String

</td></tr><tr><td>

dealSize

</td><td>

Estimated deal size of the opportunity, as a currency and an amount. Only returned if a deal size is set on the opportunity.Data type: Object

```
"dealSize": {
  "currency": "String",
  "value": Number
}
```

</td></tr><tr><td>

dealSize.currency

</td><td>

Three-letter currency code of the deal size. For example, `USD`.Data type: String

</td></tr><tr><td>

dealSize.value

</td><td>

Amount of the deal size.Data type: Number

</td></tr><tr><td>

dealType

</td><td>

Type of deal for the opportunity.Table: Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]

Data type: String

</td></tr><tr><td>

description

</td><td>

Description of the opportunity.Data type: String

</td></tr><tr><td>

externalId

</td><td>

External ID of the opportunity.Data type: String

</td></tr><tr><td>

externalSystem

</td><td>

Name of the external system that the opportunity came from.Data type: String

</td></tr><tr><td>

href

</td><td>

Relative link to the opportunity.Data type: String

</td></tr><tr><td>

id

</td><td>

Sys\_id of the opportunity.Table: Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]

Data type: String

</td></tr><tr><td>

industry

</td><td>

Industry of the opportunity.Table: Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]

Data type: String

</td></tr><tr><td>

lossReason

</td><td>

Reason the opportunity was lost, as the display value of the choice. Only returned if set.Data type: String

</td></tr><tr><td>

lostTo

</td><td>

Who the opportunity was lost to. Only returned if set.Data type: String

</td></tr><tr><td>

name

</td><td>

Name of the opportunity. Maps to the Short description field.Data type: String

</td></tr><tr><td>

note

</td><td>

List of work notes on the opportunity. Includes notes that the system adds, such as when a line item or an associated contact is created or updated. The text of these notes can include HTML links and formatting tags.Data type: Array of Objects

```
"note": [
  {
    "author": "String",
    "date": "String",
    "text": "String"
  }
]
```

</td></tr><tr><td>

note.author

</td><td>

Name of the user who added the note.Data type: String

</td></tr><tr><td>

note.date

</td><td>

Date and time the note was added.Data type: String

</td></tr><tr><td>

note.text

</td><td>

Text of the note.Data type: String

</td></tr><tr><td>

opportunityNumber

</td><td>

Number of the opportunity record. For example, `OPTY0001001`.Data type: String

</td></tr><tr><td>

outcomeNotes

</td><td>

Notes about the outcome of the opportunity. Only returned if set.Data type: String

</td></tr><tr><td>

owner

</td><td>

Sys\_id of the user assigned to the opportunity. Only returned if a user is assigned. The owner isn't returned as a related party.Table: User \[sys\_user\]

Data type: String

</td></tr><tr><td>

primaryQuote

</td><td>

Sys\_id of the primary quote for the opportunity. Only returned when Quote Management is active.Data type: String

</td></tr><tr><td>

probability

</td><td>

Probability, as a whole-number percentage, that the opportunity will close. For example, `"80"`.Data type: String

</td></tr><tr><td>

quote

</td><td>

List of all quotes linked to the opportunity. Returned together with `primaryQuote`. Only returned when Quote Management is active.Data type: Array of Objects

```
"quote": [
  {
    "id": "String",
    "@referredType": "String",
    "@type": "String"
  }
]
```

</td></tr><tr><td>

quote.id

</td><td>

Sys\_id of the quote.Data type: String

</td></tr><tr><td>

quote.@referredType

</td><td>

This value is always `Quote`.Data type: String

</td></tr><tr><td>

quote.@type

</td><td>

This value is always `QuoteRef`.Data type: String

</td></tr><tr><td>

rating

</td><td>

Rating of the opportunity, as the display value of the choice. The base system includes the following values. Your administrator can add more.Possible values:

-   `At Risk`
-   `Critical`
-   `Healthy`
-   `On Track`

Data type: String

</td></tr><tr><td>

relatedParty

</td><td>

List of parties related to the opportunity: the account or consumer, and any associated contacts. The consumer is only returned if the opportunity has no account. The owner isn't returned as a related party.Data type: Array of Objects

```
"relatedParty": [
  {
    "partyOrPartyRole": {Object},
    "role": "String",
    "@type": "String"
  }
]
```

</td></tr><tr><td>

relatedParty.partyOrPartyRole

</td><td>

Party referenced by this related-party entry.Data type: Object

```
"partyOrPartyRole": {
  "id": "String",
  "name": "String",
  "@referredType": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

relatedParty.partyOrPartyRole.id

</td><td>

Sys\_id of the party record, such as the account, consumer, or contact.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.name

</td><td>

Name of the party.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.@referredType

</td><td>

Type of the party record. Only returned in the POST and PATCH responses, when sent in the request. The API doesn't validate this value, so the response returns the value from the request.Typical values:

-   `Individual`: Contact.
-   `Organization`: Account.

Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.@type

</td><td>

This value is always `PartyRef`.Data type: String

</td></tr><tr><td>

relatedParty.role

</td><td>

Role of the party in the context of the opportunity.Possible values:

-   `Account`: Account associated with the opportunity.
-   `Consumer`: Consumer associated with the opportunity.
-   For an associated contact, the display value of the contact's opportunity role, such as `Decision maker`. An empty string if the contact has no role.

Data type: String

</td></tr><tr><td>

relatedParty.@type

</td><td>

Type of related-party reference. Valid values:

-   `Account`
-   `Consumer`
-   `Contact`

Data type: String

</td></tr><tr><td>

revenueEstimate

</td><td>

Estimated revenue for the opportunity. Read-only. Each entry is identified by its `revenueType`.Possible `revenueType` values:

-   `oneTime`: Total one-time price.
-   `recurring`: Total annual recurring revenue \(ARR\).
-   `ACV`: Total annual contract value \(ACV\).

Data type: Array of Objects

```
"revenueEstimate": [
  {
    "amount": {Object},
    "revenueType": "String"
  }
]
```

An entry is returned whenever its amount is set, including when the amount is 0. The amounts default to 0, so all three types are typically returned. An entry is left out only if its amount is empty.

</td></tr><tr><td>

revenueEstimate.amount

</td><td>

Estimated amount for the revenue type.Data type: Object

```
"amount": {
  "unit": "String",
  "value": Number
}
```

</td></tr><tr><td>

revenueEstimate.amount.unit

</td><td>

Three-letter currency code of the amount. For example, `USD`.Data type: String

</td></tr><tr><td>

revenueEstimate.amount.value

</td><td>

Amount.Data type: Number

</td></tr><tr><td>

revenueEstimate.revenueType

</td><td>

Type of revenue. For the possible values, see `revenueEstimate`.Data type: String

</td></tr><tr><td>

routeToMarket

</td><td>

Route to market for the opportunity.Table: Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]

Data type: String

</td></tr><tr><td>

salesCycleType

</td><td>

Sales cycle type of the opportunity.Data type: String

</td></tr><tr><td>

salesOpportunityItem

</td><td>

List of opportunity line items.Data type: Array of Objects

```
"salesOpportunityItem": [
  {
    "id": "String",
    "number": "String",
    "product": {Object},
    "productOffering": {Object},
    "quantity": "String",
    "quoteItem": [Array],
    "revenueEstimate": [Array],
    "salesOpportunityItemRelationship": [Array],
    "termMonth": "String",
    "unitOfMeasure": "String",
    "@type": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.id

</td><td>

Sys\_id of the opportunity line item.Table: Opportunity Line Item \[sn\_opty\_mgmt\_core\_opportunity\_line\_item\]

Data type: String

</td></tr><tr><td>

salesOpportunityItem.number

</td><td>

Number of the opportunity line item record. For example, `OPTYL0001009`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product

</td><td>

Product details for the line item, including its characteristics, specification, and service locations.Data type: Object

```
"product": {
  "place": [Array],
  "productCharacteristic": [Array],
  "productSpecification": {Object},
  "@referredType": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

salesOpportunityItem.product.place

</td><td>

List of service locations for the line item.Data type: Array of Objects

```
"place": [
  {
    "place": {Object},
    "role": "String",
    "@type": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.product.place.place

</td><td>

Reference to the location.Data type: Object

```
"place": {
  "id": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

salesOpportunityItem.product.place.place.id

</td><td>

Sys\_id of the location.Table: Location \[cmn\_location\]

Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.place.place.@type

</td><td>

This value is always `PlaceRef`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.place.role

</td><td>

This value is always `serviceLocation`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.place.@type

</td><td>

This value is always `Place`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.@referredType

</td><td>

This value is always `Product`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.@type

</td><td>

This value is always `ProductRef`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.productCharacteristic

</td><td>

List of product characteristics for the line item. Each characteristic includes its `name`, its `value`, and `@type`, which is always `ProductCharacteristic`.For a simple characteristic, `value` is a string. For a complex characteristic, `value` is an object or an array of objects, keyed by the names of the related characteristics. If the stored value can't be converted, the raw stored JSON string is returned instead. For example:

```
{
  "@type": "ProductCharacteristic",
  "name": "Routing Addresses",
  "value": {
    "Address Supplier": "Vocus",
    "Route": {
      "Static": [
        {
          "Next Hop": "10.0.0.1",
          "Prefix": "10.0.0.0/24"
        }
      ]
    },
    "Routing Type": "Static"
  }
}
```

Data type: Array of Objects

```
"productCharacteristic": [
  {
    "name": "String",
    "value": String, Object, or Array,
    "@type": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.product.productSpecification

</td><td>

Product specification for the line item, with its version details. `@type` is always `ProductSpecificationRef`, and `@referredType` is always `ProductSpecification`. Data type: Object

```
"productSpecification": {
  "id": "String",
  "internalId": "String",
  "internalVersion": "String",
  "name": "String",
  "version": "String",
  "@referredType": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

salesOpportunityItem.productOffering

</td><td>

Product offering for the line item, with its version details. Returns an empty object if the line item has no product offering.Data type: Object

```
"productOffering": {
  "id": "String",
  "internalId": "String",
  "internalVersion": "String",
  "name": "String",
  "version": "String",
  "@referredType": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

salesOpportunityItem.productOffering.id

</td><td>

External ID of the product offering, if it has one. Otherwise, the sys\_id of the initial version of the product offering.Table: Product Offering \[sn\_prd\_pm\_product\_offering\]

Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.internalId

</td><td>

Sys\_id of the product offering.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.internalVersion

</td><td>

Version of record of the product offering.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.name

</td><td>

Name of the product offering.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.version

</td><td>

External version of the product offering. Can be an empty string.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.@referredType

</td><td>

This value is always `ProductOffering`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.@type

</td><td>

This value is always `ProductOfferingRef`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.quantity

</td><td>

Quantity of the product offering on the line item. Only returned if set. For example, `"1"`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.quoteItem

</td><td>

List of quote line items that the opportunity line item references.Data type: Array of Objects

```
"quoteItem": [
  {
    "quoteId": "String",
    "quoteItemId": "String",
    "@referredType": "String",
    "@type": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.quoteItem.quoteId

</td><td>

Sys\_id of the quote.Data type: String

</td></tr><tr><td>

salesOpportunityItem.quoteItem.quoteItemId

</td><td>

Sys\_id of the quote line item.Data type: String

</td></tr><tr><td>

salesOpportunityItem.quoteItem.@referredType

</td><td>

This value is always `QuoteItem`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.quoteItem.@type

</td><td>

This value is always `QuoteItemRef`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.revenueEstimate

</td><td>

Estimated revenue for the line item and its child line items. Read-only. Each entry is identified by its `revenueType`.Possible `revenueType` values:

-   `oneTime`: Cumulative one-time price.
-   `recurring`: Cumulative ARR.
-   `ACV`: Cumulative ACV.

Each entry has the same structure as the opportunity-level `revenueEstimate`.

Data type: Array of Objects

```
"revenueEstimate": [
  {
    "amount": {
      "unit": "String",
      "value": Number
    },
    "revenueType": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.salesOpportunityItemRelationship

</td><td>

List of relationships between this line item and other line items on the same opportunity, such as a bundled offering and its child offerings.Data type: Array of Objects

```
"salesOpportunityItemRelationship": [
  {
    "id": "String",
    "relationshipType": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.salesOpportunityItemRelationship.id

</td><td>

Sys\_id of the related line item.Data type: String

</td></tr><tr><td>

salesOpportunityItem.salesOpportunityItemRelationship.relationshipType

</td><td>

Type of relationship.Possible values:

-   `HasChild`: The related line item is a child of this line item.
-   `HasParent`: The related line item is the parent of this line item.

Data type: String

</td></tr><tr><td>

salesOpportunityItem.termMonth

</td><td>

Term of the line item, in months. Only returned if the line item has a value. The API doesn't set this value. For example, `"12"`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.unitOfMeasure

</td><td>

Unit of measure for the line item. Only returned if the line item has a value. The API doesn't set this value. For example, `Each`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.@type

</td><td>

This value is always `SalesOpportunityItem`.Data type: String

</td></tr><tr><td>

stage

</td><td>

Current stage of the opportunity.Data type: String

</td></tr><tr><td>

winReason

</td><td>

Reason the opportunity was won, as the display value of the choice. Only returned if set.Data type: String

</td></tr><tr><td>

warnings

</td><td>

List of warnings, such as a choice value or owner that couldn't be resolved, or new line items that couldn't be priced. Only included when there are warnings.Data type: Array of Strings

```

```

</td></tr><tr><td>

@type

</td><td>

This value is always `SalesOpportunity`.Data type: String

</td></tr></tbody>
</table>Error responses use the TMF630 error format and include the following parameters.

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

code

</td><td>

Error code. For example, `60` when the resource isn't found.Data type: Number

</td></tr><tr><td>

details

</td><td>

List of individual problems with the request. All problems are returned in one response. Each entry includes a `message` and the `datapath` of the field that caused the problem, such as `/relatedParty[0]`.Data type: Array of Objects

```
"details": [
  {
    "datapath": "String",
    "message": "String"
  }
]
```

</td></tr><tr><td>

message

</td><td>

Description of the error.Data type: String

</td></tr><tr><td>

reason

</td><td>

Reason for the error.Data type: String

</td></tr></tbody>
</table>### cURL request

This example updates the stage, probability, rating, and deal size of an opportunity, adds an associated contact, and updates a line item.

```
curl "https://instance.servicenow.com/api/sn_tmf_api/opportunitymanagement/salesOpportunity/b4800bcf3b789b10a7be011f23e45ab4" \
--request PATCH \
--header "Accept:application/json" \
--header "Content-Type:application/json" \
--data '{
  "@type": "SalesOpportunity",
  "name": "Update Opportunity",
  "description": "Update Opportunity PATCH",
  "stage": "Propose",
  "routeToMarket": "Direct",
  "salesCycleType": "NEWCUST",
  "dealType": "Direct",
  "probability": 75,
  "rating": "On Track",
  "industry": "banking",
  "dealSize": {
    "currency": "USD",
    "value": 50000
  },
  "note": [
    {
      "text": "Stage moved to Propose after customer call"
    }
  ],
  "relatedParty": [
    {
      "role": "Decision maker",
      "@type": "Contact",
      "partyOrPartyRole": {
        "id": "51670151c35420105252716b7d40ddfe",
        "@type": "PartyRef"
      }
    }
  ],
  "salesOpportunityItem": [
    {
      "@type": "SalesOpportunityItem",
      "id": "1",
      "quantity": "3",
      "productOffering": {
        "id": "69017a0f536520103b6bddeeff7b127d",
        "internalVersion": "1",
        "version": "",
        "name": "Premium SD-WAN Offering",
        "@type": "ProductOfferingRef",
        "@referredType": "ProductOffering"
      },
      "product": {
        "@type": "ProductRef",
        "@referredType": "Product",
        "productCharacteristic": [
          {
            "name": "CPE Type",
            "value": "Virtual"
          },
          {
            "name": "Routing",
            "value": "Advance"
          },
          {
            "name": "WAN Optimization",
            "value": "Advance"
          },
          {
            "name": "CPE Model",
            "value": "ISR"
          }
        ],
        "productSpecification": {
          "id": "39b627aa53702010cd6dddeeff7b1202",
          "internalVersion": "1",
          "version": "",
          "name": "SD-WAN Edge Device",
          "@type": "ProductSpecificationRef"
        },
        "place": [
          {
            "@type": "Place",
            "role": "serviceLocation",
            "place": {
              "id": "920cf6ac73d423002728660c4cf6a799",
              "@type": "PlaceRef"
            }
          }
        ]
      }
    }
  ]
}' \
--user 'username':'password'
```

Response body.

```
{
  "@type": "SalesOpportunity",
  "name": "Update Opportunity",
  "description": "Update Opportunity PATCH",
  "stage": "Propose",
  "routeToMarket": "Direct",
  "salesCycleType": "NEWCUST",
  "dealType": "Direct",
  "probability": 75,
  "rating": "On Track",
  "industry": "banking",
  "dealSize": {
    "currency": "USD",
    "value": 50000
  },
  "note": [
    {
      "text": "Stage moved to Propose after customer call"
    }
  ],
  "relatedParty": [
    {
      "role": "Decision maker",
      "@type": "Contact",
      "partyOrPartyRole": {
        "id": "51670151c35420105252716b7d40ddfe",
        "@type": "PartyRef"
      }
    }
  ],
  "salesOpportunityItem": [
    {
      "@type": "SalesOpportunityItem",
      "id": "1",
      "quantity": "3",
      "productOffering": {
        "id": "69017a0f536520103b6bddeeff7b127d",
        "internalVersion": "1",
        "version": "",
        "name": "Premium SD-WAN Offering",
        "@type": "ProductOfferingRef",
        "@referredType": "ProductOffering",
        "internalId": "69017a0f536520103b6bddeeff7b127d"
      },
      "product": {
        "@type": "ProductRef",
        "@referredType": "Product",
        "productCharacteristic": [
          {
            "name": "CPE Type",
            "value": "Virtual"
          },
          {
            "name": "Routing",
            "value": "Advance"
          },
          {
            "name": "WAN Optimization",
            "value": "Advance"
          },
          {
            "name": "CPE Model",
            "value": "ISR"
          }
        ],
        "productSpecification": {
          "id": "39b627aa53702010cd6dddeeff7b1202",
          "internalVersion": "1",
          "version": "",
          "name": "SD-WAN Edge Device",
          "@type": "ProductSpecificationRef",
          "internalId": "39b627aa53702010cd6dddeeff7b1202"
        },
        "place": [
          {
            "@type": "Place",
            "role": "serviceLocation",
            "place": {
              "id": "920cf6ac73d423002728660c4cf6a799",
              "@type": "PlaceRef"
            }
          }
        ]
      }
    }
  ],
  "href": "/api/sn_tmf_api/v1/opportunitymanagement/salesOpportunity/b4800bcf3b789b10a7be011f23e45ab4",
  "id": "b4800bcf3b789b10a7be011f23e45ab4"
}
```

## Opportunity Management – POST /sn\_tmf\_api/opportunitymanagement/salesOpportunity

Creates an opportunity.

This API creates records in the following tables:

-   Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]
-   Opportunity Line Item \[sn\_opty\_mgmt\_core\_opportunity\_line\_item\]
-   Opportunity Line Characteristic \[sn\_opty\_mgmt\_core\_opportunity\_line\_characteristic\]

The request is validated before the opportunity is created. The request is rejected if a required field is missing or empty, if a product offering ID is missing or doesn't exist, if a product specification doesn't exist, or if a bundled offering is invalid. For example, a bundle is invalid if a mandatory child offering is missing or a child quantity is outside its allowed limits. All errors found are returned in one response. There's no limit on the number of line items or related parties in a request.

Some problems don't stop the opportunity from being created. Instead, the field isn't saved and a message is returned in the `warnings` array of the response. Warnings include:

-   A characteristic that doesn't exist or isn't associated with the line item's product offering. The characteristic isn't saved. For example: `The following Opportunity Item Characteristic is not associated with the product offering: {characteristic name}. Review specification {product offering name} and correct the characteristic.`
-   A product specification that exists but isn't associated with the line item's product offering. The specification that's associated with the offering is used instead.
-   A `dealSize`, `industry`, `probability`, or `rating` value that isn't valid.
-   An `owner` sys\_id that doesn't match a user. The owner isn't set.
-   A read-only field, such as `creationDate` or `revenueEstimate`: `{field} is read-only and was ignored`.

POST doesn't support `winReason`, `lossReason`, `lostTo`, or `outcomeNotes`. If you send `termMonth` or `unitOfMeasure` on a line item, they're ignored and aren't saved.

After the opportunity is created, its line items are priced in the background. Prices sent in the request are ignored, and the system calculates them. If pricing can't be started, for example because the opportunity has no price list, the opportunity is still created and a warning says that the line items weren't priced.

### URL format

Versioned URL: `/api/sn_tmf_api/{api_version}/opportunitymanagement/salesOpportunity`

Default URL: `/api/sn_tmf_api/opportunitymanagement/salesOpportunity`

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

contact

</td><td>

Sys\_id or external ID of the primary contact of the opportunity. The contact must belong to the account on the opportunity. If the contact ID isn't valid, or the contact doesn't belong to the account, the contact isn't added and a warning is returned.Data type: String

</td></tr><tr><td>

dealSize

</td><td>

Estimated deal size of the opportunity, as a currency and an amount. The deal size is saved in the currency that you pass.If `dealSize` isn't an object, or if `currency` or `value` is missing, the request returns an error. If the currency code or the value isn't valid, the deal size isn't saved and the warning `Value {value} is not valid for dealSize` is returned. The rest of the request is still processed.

If the currency code is three letters but isn't a recognized currency, such as `XYZ`, or if the value is negative, the deal size is saved as 0. No warning is returned, but the response shows the saved value of 0.

Data type: Object

```
"dealSize": {
  "currency": "String",
  "value": Number
}
```

</td></tr><tr><td>

dealSize.currency

</td><td>

Required. Three-letter currency code of the deal size. For example, `USD`. Leading and trailing spaces are removed, and the code isn't case-sensitive.Data type: String

</td></tr><tr><td>

dealSize.value

</td><td>

Required. Amount of the deal size. Pass a number or a numeric string. For example, `50000` or `"50000"`. If the value isn't numeric, such as `"abc"`, the deal size isn't saved and a warning is returned. The request still succeeds.Data type: Number or String

</td></tr><tr><td>

dealType

</td><td>

Type of deal for the opportunity. Pass the display value. The value must be valid and compatible with `routeToMarket`. Otherwise, the request returns an error and nothing is saved.Data type: String

</td></tr><tr><td>

description

</td><td>

Description of the opportunity. Maximum length: 4,000 characters.Data type: String

</td></tr><tr><td>

externalId

</td><td>

External ID of the opportunity. Maximum length: 40 characters.Data type: String

</td></tr><tr><td>

externalSystem

</td><td>

Name of the external system that the opportunity comes from. The value is also saved on each line item. Maximum length: 100 characters.Data type: String

</td></tr><tr><td>

industry

</td><td>

Industry of the opportunity. Pass the display value of one industry, as a single string. If the value isn't valid, the industry isn't saved and a warning is returned. The rest of the request is still processed.Data type: String

</td></tr><tr><td>

name

</td><td>

Required. Name of the opportunity. Stored in the Short description field. Maximum length: 160 characters.Data type: String

</td></tr><tr><td>

note

</td><td>

List of notes. Only the first note with non-blank text is saved, as a work note on the opportunity. Only `text` is processed. If you send `author` or `date`, they're ignored.Data type: Array of Objects

```
"note": [
  {
    "text": "String"
  }
]
```

</td></tr><tr><td>

owner

</td><td>

Sys\_id of the user assigned to the opportunity. If the sys\_id doesn't match a user, the owner isn't set and a warning is returned. The rest of the request is still processed.Table: User \[sys\_user\]

Data type: String

</td></tr><tr><td>

probability

</td><td>

Probability, as a whole-number percentage, that the opportunity will close. Spaces before or after the number are ignored. If the value isn't a whole number, it isn't saved and a warning is returned. The rest of the request is still processed.Data type: Number or String

</td></tr><tr><td>

rating

</td><td>

Rating of the opportunity. Pass the display label of an active rating choice. If the value doesn't match a label exactly, it isn't saved and the warning `Value {value} is not valid for rating` is returned.Examples: `At Risk`, `On Track`, `Healthy`, `Critical`.

Data type: String

</td></tr><tr><td>

relatedParty

</td><td>

List of parties related to the opportunity. Include exactly one account or one consumer. A request with both returns the error `Invalid payload: Both Account and Consumer cannot be present simultaneously.` A request with neither also returns an error.Entries for contacts are saved as associated contacts of the opportunity. Each contact must belong to the account on the opportunity.

Data type: Array of Objects

```
"relatedParty": [
  {
    "partyOrPartyRole": {Object},
    "role": "String",
    "@type": "String"
  }
]
```

</td></tr><tr><td>

relatedParty.partyOrPartyRole

</td><td>

Required. Party referenced by this entry.Data type: Object

```
"partyOrPartyRole": {
  "id": "String",
  "name": "String",
  "@referredType": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

relatedParty.partyOrPartyRole.id

</td><td>

Required. Sys\_id of the party record.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.name

</td><td>

Name of the party.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.@referredType

</td><td>

Required. Type of the party record. The API doesn't validate this value. For example, `Individual` for a contact or `Organization` for an account.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.@type

</td><td>

Required. Type of reference.Valid values:

-   `PartyRef`
-   `PartyRoleRef`

Data type: String

</td></tr><tr><td>

relatedParty.role

</td><td>

Required. Role of the party in the context of the opportunity. Pass `Account` for an account or `Consumer` for a consumer. For a contact, pass the name of the contact's opportunity role, such as `Decision maker`. An invalid role returns a warning.Data type: String

</td></tr><tr><td>

relatedParty.@type

</td><td>

Required. Type of related party.Valid values:

-   `Account`
-   `Consumer`
-   `Contact`

Data type: String

</td></tr><tr><td>

routeToMarket

</td><td>

Required. Route to market for the opportunity. Pass the display value.Data type: String

</td></tr><tr><td>

salesCycleType

</td><td>

Required. Sales cycle type of the opportunity. Pass the code of the sales cycle type, such as `NEWCUST`. The value is matched against the Code field of the Sales Cycle Type \[sn\_opty\_mgmt\_core\_sales\_cycle\_type\] table. Each sales cycle type supports only certain stages, so the value must be consistent with `stage`. If they don't match, the request returns an error and the opportunity isn't created.Data type: String

</td></tr><tr><td>

salesOpportunityItem

</td><td>

List of opportunity line items.Data type: Array of Objects

```
"salesOpportunityItem": [
  {
    "id": "String",
    "product": {Object},
    "productOffering": {Object},
    "quantity": "String",
    "salesOpportunityItemRelationship": [Array],
    "@type": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.id

</td><td>

Required. Identifier for the line item within the request. Other line items use it in `salesOpportunityItemRelationship` to reference this line item. The value is also saved as the external ID of the line item.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product

</td><td>

Product details for the line item, including the service location, product specification, and characteristics. Follows the same structure as the Quote Management API.Data type: Object

```
"product": {
  "place": [Array],
  "productCharacteristic": [Array],
  "productSpecification": {Object},
  "@referredType": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

salesOpportunityItem.product.place

</td><td>

Service location for the line item. Optional. If you include it, the array can't be empty. Only the first entry is used. If you pass more than one, the others are ignored and a warning is returned.Data type: Array of Objects

```
"place": [
  {
    "place": {
      "id": "String",
      "@type": "PlaceRef"
    },
    "role": "serviceLocation",
    "@type": "Place"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.product.place.place.id

</td><td>

Required. Sys\_id or external ID of the location. A missing or invalid ID returns an error.Table: Location \[cmn\_location\]

Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.place.place.@type

</td><td>

Required. This value is always `PlaceRef`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.place.role

</td><td>

Required. This value is always `serviceLocation`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.place.@type

</td><td>

Required. This value is always `Place`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.productCharacteristic

</td><td>

List of product characteristics. A characteristic that doesn't exist or isn't associated with the line item's product offering isn't saved, and a warning is returned.Data type: Array of Objects

```
"productCharacteristic": [
  {
    "name": "String",
    "value": String or Object
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.product.productCharacteristic.name

</td><td>

Name of the characteristic. An entry whose name doesn't match a known characteristic isn't saved.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.productCharacteristic.value

</td><td>

Value of the characteristic. For a complex characteristic, pass an object. If the characteristic is valid but the value isn't, the characteristic is still saved and its default value is used, if one exists.For example:

```
{
  "name": "Routing Addresses",
  "value": {
    "Procurement Date": "",
    "Route": { "Static": [] },
    "Additional Routed Address Required": "Yes",
    "BGP": [],
    "Routing Type": "",
    "Address Supplier": ""
  }
}
```

Data type: String or Object

</td></tr><tr><td>

salesOpportunityItem.product.productSpecification

</td><td>

Product specification for the line item. If the specification doesn't exist, the request returns an error and the opportunity isn't created. If the specification exists but isn't associated with the line item's product offering, a warning is returned and the specification that's associated with the offering is used instead.Data type: Object

```
"productSpecification": {
  "id": "String",
  "internalVersion": "String",
  "name": "String",
  "version": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

salesOpportunityItem.product.productSpecification.internalVersion

</td><td>

Version of record of the product specification.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.productSpecification.version

</td><td>

External version of the product specification.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.@referredType

</td><td>

This value is always `Product`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.product.@type

</td><td>

This value is always `ProductRef`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering

</td><td>

Required. Product offering for the line item.Data type: Object

```
"productOffering": {
  "id": "String",
  "internalVersion": "String",
  "name": "String",
  "version": "String",
  "@referredType": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

salesOpportunityItem.productOffering.id

</td><td>

Required. Sys\_id or external ID of an existing product offering. You can mix sys\_ids and external IDs in a bundle. If `version` or `internalVersion` is sent, that version is used. Otherwise, the latest published version is used. An unknown ID returns the error `Product offering does not exist`.Table: Product Offering \[sn\_prd\_pm\_product\_offering\]

Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.name

</td><td>

Name of the product offering.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.internalVersion

</td><td>

Version of record of the product offering to use.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.version

</td><td>

External version of the product offering to use.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.@referredType

</td><td>

Required. This value is always `ProductOffering`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.productOffering.@type

</td><td>

Required. This value is always `ProductOfferingRef`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.quantity

</td><td>

Quantity of the line item. Must be a positive integer. For a line item in a bundle, the quantity must be within the bundle's quantity limits.Data type: Number or String

</td></tr><tr><td>

salesOpportunityItem.salesOpportunityItemRelationship

</td><td>

List of relationships between this line item and other line items in the request, such as a bundled offering and its child offerings. Line items are created in order, with parents before children.Data type: Array of Objects

```
"salesOpportunityItemRelationship": [
  {
    "id": "String",
    "relationshipType": "String"
  }
]
```

</td></tr><tr><td>

salesOpportunityItem.salesOpportunityItemRelationship.id

</td><td>

The `id` of the related line item in this request. Don't pass a sys\_id.Data type: String

</td></tr><tr><td>

salesOpportunityItem.salesOpportunityItemRelationship.relationshipType

</td><td>

Type of relationship.Possible values:

-   `HasChild`: The related line item is a child of this line item.
-   `HasParent`: The related line item is the parent of this line item.

Data type: String

</td></tr><tr><td>

salesOpportunityItem.@type

</td><td>

Required. This value is always `SalesOpportunityItem`.Data type: String

</td></tr><tr><td>

stage

</td><td>

Required. Stage of the opportunity. Pass the display value. The stage must be supported for the `salesCycleType`.Data type: String

</td></tr><tr><td>

@type

</td><td>

Required. This value is always `SalesOpportunity`.Data type: String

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

Created. The opportunity was successfully created.

</td></tr><tr><td>

400

</td><td>

Bad request. Possible causes:-   The request body is missing or fails schema validation, such as a missing required field or a value longer than the field's maximum length.
-   A value isn't valid, such as `dealType`, `routeToMarket`, a location, or a quantity.
-   `dealSize` isn't an object, or it's missing `currency` or `value`.
-   `salesCycleType` and `stage` don't match.
-   A product offering ID or product specification doesn't exist, or a bundle, catalog, or line item hierarchy rule isn't met.
-   An error occurred while the request was processed. The error code in the response indicates an internal error.

</td></tr><tr><td>

500

</td><td>

Internal server error. An unhandled error occurred while creating the opportunity.

</td></tr></tbody>
</table>### Response body parameters \(JSON\)

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

\{request body parameters\}

</td><td>

The response returns the request body parameters with the following parameters added: `id`, `href`, `creationDate`, `rating`, and `revenueEstimate`, at both the opportunity and line item levels. If the request includes `dealSize`, the saved deal size is returned. `warnings` is included when there are warnings. Each `productOffering` and `productSpecification` also includes its `internalId`. The response doesn't include `opportunityNumber`.`rating` returns the display value of the choice. `creationDate`, `dealSize`, and `revenueEstimate` are read from the saved record. If reading the saved values back fails, the opportunity is still created and returned.

</td></tr><tr><td>

creationDate

</td><td>

Date and time the opportunity was created, in the format `YYYY-MM-DD hh:mm:ss`. For example, `2026-11-04 08:01:13`.Data type: String

</td></tr><tr><td>

dealSize

</td><td>

Estimated deal size of the opportunity, as a currency and an amount. Only returned if a deal size is set on the opportunity.Data type: Object

```
"dealSize": {
  "currency": "String",
  "value": Number
}
```

</td></tr><tr><td>

dealSize.currency

</td><td>

Three-letter currency code of the deal size. For example, `USD`.Data type: String

</td></tr><tr><td>

dealSize.value

</td><td>

Amount of the deal size.Data type: Number

</td></tr><tr><td>

href

</td><td>

Relative link to the new opportunity.Data type: String

</td></tr><tr><td>

id

</td><td>

Sys\_id of the new opportunity.Table: Opportunity \[sn\_opty\_mgmt\_core\_opportunity\]

Data type: String

</td></tr><tr><td>

rating

</td><td>

Rating of the opportunity, as the display value of the choice. The base system includes the following values. Your administrator can add more.Possible values:

-   `At Risk`
-   `Critical`
-   `Healthy`
-   `On Track`

Data type: String

</td></tr><tr><td>

revenueEstimate

</td><td>

Estimated revenue for the opportunity. Read-only. Each entry is identified by its `revenueType`.Possible `revenueType` values:

-   `oneTime`: Total one-time price.
-   `recurring`: Total annual recurring revenue \(ARR\).
-   `ACV`: Total annual contract value \(ACV\).

Data type: Array of Objects

```
"revenueEstimate": [
  {
    "amount": {Object},
    "revenueType": "String"
  }
]
```

An entry is returned whenever its amount is set, including when the amount is 0. The amounts default to 0, so all three types are typically returned. An entry is left out only if its amount is empty.

</td></tr><tr><td>

revenueEstimate.amount

</td><td>

Estimated amount for the revenue type.Data type: Object

```
"amount": {
  "unit": "String",
  "value": Number
}
```

</td></tr><tr><td>

revenueEstimate.amount.unit

</td><td>

Three-letter currency code of the amount. For example, `USD`.Data type: String

</td></tr><tr><td>

revenueEstimate.amount.value

</td><td>

Amount.Data type: Number

</td></tr><tr><td>

revenueEstimate.revenueType

</td><td>

Type of revenue. For the possible values, see `revenueEstimate`.Data type: String

</td></tr><tr><td>

salesOpportunityItem.revenueEstimate

</td><td>

Estimated revenue for the line item and its child line items. Read-only. Each entry is identified by its `revenueType`.Possible `revenueType` values:

-   `oneTime`: Cumulative one-time price.
-   `recurring`: Cumulative ARR.
-   `ACV`: Cumulative ACV.

Each entry has the same structure as the opportunity-level `revenueEstimate`.

Data type: Array of Objects

```
"revenueEstimate": [
  {
    "amount": {
      "unit": "String",
      "value": Number
    },
    "revenueType": "String"
  }
]
```

</td></tr><tr><td>

warnings

</td><td>

List of warnings collected while the request was processed, such as an invalid related-party role, an invalid parent line ID, or line items that couldn't be priced. Only included when there are warnings.Data type: Array of Strings

```

```

</td></tr></tbody>
</table>Error responses use the TMF630 error format and include the following parameters.

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

code

</td><td>

Error code. For example, `60` when the resource isn't found.Data type: Number

</td></tr><tr><td>

details

</td><td>

List of individual problems with the request. All problems are returned in one response. Each entry includes a `message` and the `datapath` of the field that caused the problem, such as `/relatedParty[0]`.Data type: Array of Objects

```
"details": [
  {
    "datapath": "String",
    "message": "String"
  }
]
```

</td></tr><tr><td>

message

</td><td>

Description of the error.Data type: String

</td></tr><tr><td>

reason

</td><td>

Reason for the error.Data type: String

</td></tr></tbody>
</table>### cURL request

This example creates an opportunity with a bundled product offering and three child line items.

```
curl "https://instance.servicenow.com/api/sn_tmf_api/opportunitymanagement/salesOpportunity" \
--request POST \
--header "Accept:application/json" \
--header "Content-Type:application/json" \
--data '{
  "@type": "SalesOpportunity",
  "name": "Create Opportunity",
  "stage": "Qualify",
  "routeToMarket": "Direct",
  "dealType": "Direct",
  "description": "Create Opportunity POST",
  "probability": "60",
  "rating": "On Track",
  "owner": "17dfa24b2bf85b10b73cfaff5e91bf4b",
  "contact": "51670151c35420105252716b7d40ddfe",
  "industry": "banking",
  "salesCycleType": "NEWCUST",
  "note": [
    {
      "text": "Create Opportunity"
    }
  ],
  "relatedParty": [
    {
      "role": "Account",
      "@type": "Account",
      "partyOrPartyRole": {
        "id": "ffc68911c35420105252716b7d40dd55",
        "@type": "PartyRef",
        "@referredType": "Organization"
      }
    },
    {
      "role": "Decision maker",
      "@type": "Contact",
      "partyOrPartyRole": {
        "id": "51670151c35420105252716b7d40ddfe",
        "@type": "PartyRef",
        "@referredType": "Individual"
      }
    }
  ],
  "salesOpportunityItem": [
    {
      "@type": "SalesOpportunityItem",
      "id": "1",
      "quantity": "1",
      "productOffering": {
        "id": "69017a0f536520103b6bddeeff7b127d",
        "internalVersion": "1",
        "version": "",
        "name": "Premium SD-WAN Offering",
        "@type": "ProductOfferingRef",
        "@referredType": "ProductOffering"
      },
      "salesOpportunityItemRelationship": [
        {
          "id": "4",
          "relationshipType": "HasParent"
        }
      ],
      "product": {
        "@type": "ProductRef",
        "@referredType": "Product",
        "productCharacteristic": [
          {
            "name": "CPE Type",
            "value": "Physical"
          },
          {
            "name": "Routing",
            "value": "Base"
          },
          {
            "name": "WAN Optimization",
            "value": "Base"
          },
          {
            "name": "CPE Model",
            "value": "ISR"
          }
        ],
        "productSpecification": {
          "id": "39b627aa53702010cd6dddeeff7b1202",
          "internalVersion": "1",
          "version": "",
          "name": "SD-WAN Edge Device",
          "@type": "ProductSpecificationRef"
        },
        "place": [
          {
            "@type": "Place",
            "role": "serviceLocation",
            "place": {
              "id": "920cf6ac73d423002728660c4cf6a799",
              "@type": "PlaceRef"
            }
          }
        ]
      }
    },
    {
      "@type": "SalesOpportunityItem",
      "id": "2",
      "quantity": "1",
      "productOffering": {
        "id": "69017a0f536520103b6bddeeff7b127d",
        "internalVersion": "1",
        "version": "",
        "name": "Premium SD-WAN Offering",
        "@type": "ProductOfferingRef",
        "@referredType": "ProductOffering"
      },
      "salesOpportunityItemRelationship": [
        {
          "id": "4",
          "relationshipType": "HasParent"
        }
      ],
      "product": {
        "@type": "ProductRef",
        "@referredType": "Product",
        "productCharacteristic": [
          {
            "name": "Tenancy",
            "value": "Base (10 site)"
          }
        ],
        "productSpecification": {
          "id": "216663aa53702010cd6dddeeff7b12b5",
          "internalVersion": "1",
          "version": "",
          "name": "SD-WAN Controller",
          "@type": "ProductSpecificationRef"
        },
        "place": [
          {
            "@type": "Place",
            "role": "serviceLocation",
            "place": {
              "id": "920cf6ac73d423002728660c4cf6a799",
              "@type": "PlaceRef"
            }
          }
        ]
      }
    },
    {
      "@type": "SalesOpportunityItem",
      "id": "3",
      "quantity": "1",
      "productOffering": {
        "id": "69017a0f536520103b6bddeeff7b127d",
        "internalVersion": "1",
        "version": "",
        "name": "Premium SD-WAN Offering",
        "@type": "ProductOfferingRef",
        "@referredType": "ProductOffering"
      },
      "salesOpportunityItemRelationship": [
        {
          "id": "4",
          "relationshipType": "HasParent"
        }
      ],
      "product": {
        "@type": "ProductRef",
        "@referredType": "Product",
        "productCharacteristic": [
          {
            "name": "Security Type",
            "value": "Base"
          }
        ],
        "productSpecification": {
          "id": "a6514bd3534560102f18ddeeff7b1247",
          "internalVersion": "1",
          "version": "",
          "name": "SD-WAN Security",
          "@type": "ProductSpecificationRef"
        },
        "place": [
          {
            "@type": "Place",
            "role": "serviceLocation",
            "place": {
              "id": "920cf6ac73d423002728660c4cf6a799",
              "@type": "PlaceRef"
            }
          }
        ]
      }
    },
    {
      "@type": "SalesOpportunityItem",
      "id": "4",
      "quantity": "1",
      "productOffering": {
        "id": "69017a0f536520103b6bddeeff7b127d",
        "internalVersion": "1",
        "version": "",
        "name": "Premium SD-WAN Offering",
        "@type": "ProductOfferingRef",
        "@referredType": "ProductOffering"
      },
      "salesOpportunityItemRelationship": [
        {
          "id": "1",
          "relationshipType": "HasChild"
        },
        {
          "id": "2",
          "relationshipType": "HasChild"
        },
        {
          "id": "3",
          "relationshipType": "HasChild"
        }
      ],
      "product": {
        "@type": "ProductRef",
        "@referredType": "Product",
        "productSpecification": {
          "id": "cfe5ef6a53702010cd6dddeeff7b12f6",
          "internalVersion": "1",
          "version": "",
          "name": "SD-WAN Service Package",
          "@type": "ProductSpecificationRef"
        },
        "place": [
          {
            "@type": "Place",
            "role": "serviceLocation",
            "place": {
              "id": "920cf6ac73d423002728660c4cf6a799",
              "@type": "PlaceRef"
            }
          }
        ]
      }
    }
  ]
}' \
--user 'username':'password'
```

Response body.

```
{
  "@type": "SalesOpportunity",
  "name": "Create Opportunity",
  "stage": "Qualify",
  "routeToMarket": "Direct",
  "dealType": "Direct",
  "description": "Create Opportunity POST",
  "probability": "60",
  "owner": "17dfa24b2bf85b10b73cfaff5e91bf4b",
  "contact": "51670151c35420105252716b7d40ddfe",
  "industry": "banking",
  "salesCycleType": "NEWCUST",
  "note": [
    {
      "text": "Create Opportunity"
    }
  ],
  "relatedParty": [
    {
      "role": "Account",
      "@type": "Account",
      "partyOrPartyRole": {
        "id": "ffc68911c35420105252716b7d40dd55",
        "@type": "PartyRef",
        "@referredType": "Organization"
      }
    },
    {
      "role": "Decision maker",
      "@type": "Contact",
      "partyOrPartyRole": {
        "id": "51670151c35420105252716b7d40ddfe",
        "@type": "PartyRef",
        "@referredType": "Individual"
      }
    }
  ],
  "salesOpportunityItem": [
    {
      "@type": "SalesOpportunityItem",
      "id": "1",
      "quantity": "1",
      "productOffering": {
        "id": "69017a0f536520103b6bddeeff7b127d",
        "internalVersion": "1",
        "version": "",
        "name": "Premium SD-WAN Offering",
        "@type": "ProductOfferingRef",
        "@referredType": "ProductOffering",
        "internalId": "69017a0f536520103b6bddeeff7b127d"
      },
      "salesOpportunityItemRelationship": [
        {
          "id": "4",
          "relationshipType": "HasParent"
        }
      ],
      "product": {
        "@type": "ProductRef",
        "@referredType": "Product",
        "productCharacteristic": [
          {
            "name": "CPE Type",
            "value": "Physical"
          },
          {
            "name": "Routing",
            "value": "Base"
          },
          {
            "name": "WAN Optimization",
            "value": "Base"
          },
          {
            "name": "CPE Model",
            "value": "ISR"
          }
        ],
        "productSpecification": {
          "id": "39b627aa53702010cd6dddeeff7b1202",
          "internalVersion": "1",
          "version": "",
          "name": "SD-WAN Edge Device",
          "@type": "ProductSpecificationRef",
          "internalId": "39b627aa53702010cd6dddeeff7b1202"
        },
        "place": [
          {
            "@type": "Place",
            "role": "serviceLocation",
            "place": {
              "id": "920cf6ac73d423002728660c4cf6a799",
              "@type": "PlaceRef"
            }
          }
        ]
      },
      "revenueEstimate": [
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "oneTime"
        },
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "recurring"
        },
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "ACV"
        }
      ]
    },
    {
      "@type": "SalesOpportunityItem",
      "id": "2",
      "quantity": "1",
      "productOffering": {
        "id": "69017a0f536520103b6bddeeff7b127d",
        "internalVersion": "1",
        "version": "",
        "name": "Premium SD-WAN Offering",
        "@type": "ProductOfferingRef",
        "@referredType": "ProductOffering",
        "internalId": "69017a0f536520103b6bddeeff7b127d"
      },
      "salesOpportunityItemRelationship": [
        {
          "id": "4",
          "relationshipType": "HasParent"
        }
      ],
      "product": {
        "@type": "ProductRef",
        "@referredType": "Product",
        "productCharacteristic": [
          {
            "name": "Tenancy",
            "value": "Base (10 site)"
          }
        ],
        "productSpecification": {
          "id": "216663aa53702010cd6dddeeff7b12b5",
          "internalVersion": "1",
          "version": "",
          "name": "SD-WAN Controller",
          "@type": "ProductSpecificationRef",
          "internalId": "216663aa53702010cd6dddeeff7b12b5"
        },
        "place": [
          {
            "@type": "Place",
            "role": "serviceLocation",
            "place": {
              "id": "920cf6ac73d423002728660c4cf6a799",
              "@type": "PlaceRef"
            }
          }
        ]
      },
      "revenueEstimate": [
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "oneTime"
        },
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "recurring"
        },
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "ACV"
        }
      ]
    },
    {
      "@type": "SalesOpportunityItem",
      "id": "3",
      "quantity": "1",
      "productOffering": {
        "id": "69017a0f536520103b6bddeeff7b127d",
        "internalVersion": "1",
        "version": "",
        "name": "Premium SD-WAN Offering",
        "@type": "ProductOfferingRef",
        "@referredType": "ProductOffering",
        "internalId": "69017a0f536520103b6bddeeff7b127d"
      },
      "salesOpportunityItemRelationship": [
        {
          "id": "4",
          "relationshipType": "HasParent"
        }
      ],
      "product": {
        "@type": "ProductRef",
        "@referredType": "Product",
        "productCharacteristic": [
          {
            "name": "Security Type",
            "value": "Base"
          }
        ],
        "productSpecification": {
          "id": "a6514bd3534560102f18ddeeff7b1247",
          "internalVersion": "1",
          "version": "",
          "name": "SD-WAN Security",
          "@type": "ProductSpecificationRef",
          "internalId": "a6514bd3534560102f18ddeeff7b1247"
        },
        "place": [
          {
            "@type": "Place",
            "role": "serviceLocation",
            "place": {
              "id": "920cf6ac73d423002728660c4cf6a799",
              "@type": "PlaceRef"
            }
          }
        ]
      },
      "revenueEstimate": [
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "oneTime"
        },
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "recurring"
        },
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "ACV"
        }
      ]
    },
    {
      "@type": "SalesOpportunityItem",
      "id": "4",
      "quantity": "1",
      "productOffering": {
        "id": "69017a0f536520103b6bddeeff7b127d",
        "internalVersion": "1",
        "version": "",
        "name": "Premium SD-WAN Offering",
        "@type": "ProductOfferingRef",
        "@referredType": "ProductOffering",
        "internalId": "69017a0f536520103b6bddeeff7b127d"
      },
      "salesOpportunityItemRelationship": [
        {
          "id": "1",
          "relationshipType": "HasChild"
        },
        {
          "id": "2",
          "relationshipType": "HasChild"
        },
        {
          "id": "3",
          "relationshipType": "HasChild"
        }
      ],
      "product": {
        "@type": "ProductRef",
        "@referredType": "Product",
        "productSpecification": {
          "id": "cfe5ef6a53702010cd6dddeeff7b12f6",
          "internalVersion": "1",
          "version": "",
          "name": "SD-WAN Service Package",
          "@type": "ProductSpecificationRef",
          "internalId": "cfe5ef6a53702010cd6dddeeff7b12f6"
        },
        "place": [
          {
            "@type": "Place",
            "role": "serviceLocation",
            "place": {
              "id": "920cf6ac73d423002728660c4cf6a799",
              "@type": "PlaceRef"
            }
          }
        ]
      },
      "revenueEstimate": [
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "oneTime"
        },
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "recurring"
        },
        {
          "amount": {
            "unit": "USD",
            "value": 0
          },
          "revenueType": "ACV"
        }
      ]
    }
  ],
  "id": "b4800bcf3b789b10a7be011f23e45ab4",
  "href": "/api/sn_tmf_api/v1/opportunitymanagement/salesOpportunity/b4800bcf3b789b10a7be011f23e45ab4",
  "creationDate": "2026-12-01 13:53:25",
  "rating": "On Track",
  "revenueEstimate": [
    {
      "amount": {
        "unit": "USD",
        "value": 0
      },
      "revenueType": "oneTime"
    },
    {
      "amount": {
        "unit": "USD",
        "value": 0
      },
      "revenueType": "recurring"
    },
    {
      "amount": {
        "unit": "USD",
        "value": 0
      },
      "revenueType": "ACV"
    }
  ]
}
```

