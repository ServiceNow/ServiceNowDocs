---
title: Party Management v1 – GET/api/ sn\_tmf\_api/v1/party/organization/\{id\}
description: Retrieves a specified record from the Account \[customer\_account\] tables. You can filter results by specific fields or IDs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/api-reference/rest-apis/partymgmt-GET-org-id-v1.html
release: australia
product: REST APIs
classification: rest-apis
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 7
breadcrumb: [Party Management Open API v1, Party Management Open API, REST API reference, API reference, API implementation and reference]
---

# Party Management v1 – GET/api/ sn\_tmf\_api/v1/party/organization/\{id\}

Retrieves a specified record from the Account \[customer\_account\] tables. You can filter results by specific fields or IDs.

## URL format

Versioned URL: `/api/sn_tmf_api/v1/party/organization/{id}`

Default URL: `/api/sn_tmf_api/v1/party/organization/{id}`

## Supported request parameters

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

Sys\_id of the company or account record to retrieve.Table: Account \[customer\_account\]

Data type: String

</td></tr></tbody>
</table><table class="rest_api_query_parameters"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

fields

</td><td>

List of fields to return in the response. Invalid fields are ignored.Valid fields:

-   @type
-   href
-   id
-   legalName
-   name
-   status
-   tradingName

Data type: String

Default: Returns all fields

</td></tr><tr><td>

id

</td><td>

Filter party management by sys\_id. Specified sys\_ids are returned in the response.Data type: String

</td></tr><tr><td>

limit

</td><td>

Maximum number of records to return. For requests that exceed this number of records, use the **offset** parameter to paginate record retrieval.Data type: Number

Default: 20

Maximum: 100

</td></tr><tr><td>

offset

</td><td>

Starting index at which to begin retrieving records. Use this value to paginate record retrieval. This functionality enables the retrieval of all records, regardless of the number of records, in small manageable chunks.Data type: Number

Default: 0

</td></tr></tbody>
</table>|Name|Description|
|----|-----------|
|None| |

## Headers

The following request and response headers apply to this HTTP action only, or apply to this action in a distinct way. For a list of general headers used in the REST API, see [Supported REST API headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-api-explorer/c_RESTAPI.md).

<table class="rest_api_request_headers"><thead><tr><th>

Header

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Accept

</td><td id="accept-entry-RESTAPI">

Data format of the response body. Supported types: **application/json** or **application/xml**. Default: **application/json**

</td></tr></tbody>
</table>|Header|Description|
|------|-----------|
|None| |

## Status codes

The following status codes apply to this HTTP action. For a list of possible status codes used in the REST API, see [REST API HTTP response codes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-api-explorer/c_RESTAPI.md).

|Status code|Description|
|-----------|-----------|
|200|Successful. The request was successfully processed.|

## Response body parameters \(JSON or XML\)

<table id="partymgmt-GET-org-id-response-table"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

\{Response object\}

</td><td>

Response object structure for the v1 request.```
{
  "id": "String",
  "href": "String",
  "@type": "String",
  "name": "String",
  "legalName": "String",
  "tradingName": "String",
  "status": "String",
  "partyOrPartyRole": {Object},
  "contactMedium": [Array],
  "externalReference": [Array],
  "partyCharacteristic": [Array],
  "relatedParty": [Array],
  "organizationChildRelationship": [Array],
  "organizationParentRelationship": {Object}
}
```

</td></tr><tr><td>

@type

</td><td>

Type of the organization record. Value is always `Account`.Data type: String

</td></tr><tr><td>

contactMedium

</td><td>

List of means for contacting the organization.Data type: Array of Objects

```
"contactMedium": [
 {
  "@type": "String",
  "emailAddress": "String",
  "mediumType": "String",
  "phoneNumber": "String",
  "preferred": "Boolean"
 }
]
```

</td></tr><tr><td>

contactMedium.@type

</td><td>

Schema or subclass type of the contact medium.Possible values:

-   `BusinessPhoneContactMedium`: Business phone number.
-   `EmailContactMedium`: Email address.
-   `FaxPhoneContactMedium`: Fax number.
-   `GeographicAddressContactMedium`: Physical address.
-   `HomePhoneContactMedium`: Home phone number.
-   `PhoneContactMedium`: Mobile phone number.

Data type: String

</td></tr><tr><td>

contactMedium.emailAddress

</td><td>

Email address.Data type: String

</td></tr><tr><td>

contactMedium.mediumType

</td><td>

Type of contact channel.Possible values:

-   `businessPhone`: Business phone number.
-   `email`: Email address.
-   `faxPhone`: Fax number.
-   `homePhone`: Home phone number.
-   `mobilePhone`: Mobile phone number.
-   `postalAddress`: Physical address.

Data type: String

</td></tr><tr><td>

contactMedium.phoneNumber

</td><td>

Phone or fax number.Data type: String

</td></tr><tr><td>

contactMedium.preferred

</td><td>

Flag that indicates whether this is the preferred contact medium.Possible values:

-   `true`: Preferred contact medium.
-   `false`: Not the preferred contact medium.

Data type: Boolean

</td></tr><tr><td>

externalReference

</td><td>

List of identifiers of the organization in external systems.Data type: Array of Objects

```
"externalReference": [
 {
  "externalIdentifierType": "String",
  "name": "String"
 }
]
```

</td></tr><tr><td>

externalReference.externalIdentifierType

</td><td>

Type of external system or identifier. For example, `linkedin` or `Instagram`.Data type: String

</td></tr><tr><td>

externalReference.name

</td><td>

Name or identifier of the organization in the external system. For example, `facebook.com`.Data type: String

</td></tr><tr><td>

href

</td><td>

Relative link to the Account record.Data type: String

</td></tr><tr><td>

id

</td><td>

Sys\_id of the Account record.Table: Account \[customer\_account\]

Data type: String

</td></tr><tr><td>

legalName

</td><td>

Legal name of the organization.Data type: String

</td></tr><tr><td>

name

</td><td>

Name of the organization.Data type: String

</td></tr><tr><td>

organizationChildRelationship

</td><td>

List of child organization relationships, such as partner, subsidiary, or branch organizations.Data type: Array of Objects

```
"organizationChildRelationship": [
 {
  "relationshipType": "String",
  "organization": {Object}
 }
]
```

</td></tr><tr><td>

organizationChildRelationship.organization

</td><td>

Details about the child organization.Data type: Object

```
"organization": {
  "id": "String",
  "name": "String",
  "href": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

organizationChildRelationship.organization.@type

</td><td>

Type of the organization object. Value is always `Organization`.Data type: String

</td></tr><tr><td>

organizationChildRelationship.organization.href

</td><td>

Relative link to the child organization record.Data type: String

</td></tr><tr><td>

organizationChildRelationship.organization.id

</td><td>

Sys\_id of the child organization record.Table: Account \[customer\_account\] or Company \[core\_company\]

Data type: String

</td></tr><tr><td>

organizationChildRelationship.organization.name

</td><td>

Display name of the child organization.Data type: String

</td></tr><tr><td>

organizationChildRelationship.relationshipType

</td><td>

Type of relationship between this organization and the child organization. For example, `Partner Account`.Data type: String

</td></tr><tr><td>

organizationParentRelationship

</td><td>

Relationship to the parent organization.Data type: Object

```
"organizationParentRelationship": {
  "relationshipType": "String",
  "organization": {Object}
}
```

</td></tr><tr><td>

organizationParentRelationship.organization

</td><td>

Details about the parent organization.Data type: Object

```
"organization": {
  "id": "String",
  "name": "String",
  "href": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

organizationParentRelationship.organization.@type

</td><td>

Type of the organization object. Value is always `Organization`.Data type: String

</td></tr><tr><td>

organizationParentRelationship.organization.href

</td><td>

Relative link to the parent organization record.Data type: String

</td></tr><tr><td>

organizationParentRelationship.organization.id

</td><td>

Sys\_id of the parent organization record.Table: Account \[customer\_account\] or Company \[core\_company\]

Data type: String

</td></tr><tr><td>

organizationParentRelationship.organization.name

</td><td>

Display name of the parent organization.Data type: String

</td></tr><tr><td>

organizationParentRelationship.relationshipType

</td><td>

Type of relationship between this organization and its parent.Possible values:

-   `Account`
-   `Company`
-   `HoldingCompany`
-   `ParentAccount`

Data type: String

</td></tr><tr><td>

partyCharacteristic

</td><td>

List of characteristics associated with the organization.Data type: Array of Objects

```
"partyCharacteristic": [
 {
  "@type": "String",
  "name": "String",
  "value": "String",
  "valueType": "String"
 }
]
```

</td></tr><tr><td>

partyCharacteristic.@type

</td><td>

Subclass type of the characteristic.Possible values:

-   `BooleanCharacteristic`
-   `IntegerCharacteristic`
-   `StringArrayCharacteristic`
-   `StringCharacteristic`

Data type: String

</td></tr><tr><td>

partyCharacteristic.name

</td><td>

Name of the characteristic.Possible values:

-   `accountCode`
-   `identificationNumber`
-   `industry`
-   `manufacturer`
-   `marketCap`
-   `notes`
-   `numEmployees`
-   `profits`
-   `publiclyTraded`
-   `rankTier`
-   `registrationCode`
-   `revenuePerYear`
-   `stockPrice`
-   `stockSymbol`
-   `taxId`
-   `vendor`
-   `vendorType`
-   `website`

Data type: String

</td></tr><tr><td>

partyCharacteristic.value

</td><td>

Value of the characteristic, as a string regardless of **valueType**. For example, `"false"` or `"10"`.Data type: String

</td></tr><tr><td>

partyCharacteristic.valueType

</td><td>

Data type of the characteristic's value.Possible values:

-   `boolean`
-   `choice`
-   `integer`
-   `list`
-   `string`

Data type: String

</td></tr><tr><td>

partyOrPartyRole

</td><td>

Party type, role, and account classification of the organization record.Data type: Object

```
"partyOrPartyRole": {
  "@type": "String",
  "role": "String",
  "name": "String"
}
```

</td></tr><tr><td>

partyOrPartyRole.@type

</td><td>

Type of party. Value is always `Account`.Data type: String

</td></tr><tr><td>

partyOrPartyRole.name

</td><td>

Account classification. Multiple classifications are joined with underscores. For example, `customer` or `customer_partner`.Data type: String

</td></tr><tr><td>

partyOrPartyRole.role

</td><td>

Role of the party. Value is always `Account`.Data type: String

</td></tr><tr><td>

relatedParty

</td><td>

List of contacts related to the organization.Data type: Array of Objects

```
"relatedParty": [
 {
  "role": "String",
  "partyOrPartyRole": {Object}
 }
]
```

</td></tr><tr><td>

relatedParty.partyOrPartyRole

</td><td>

Details about the related contact.Data type: Object

```
"partyOrPartyRole": {
  "id": "String",
  "name": "String",
  "@type": "String"
}
```

</td></tr><tr><td>

relatedParty.partyOrPartyRole.@type

</td><td>

Type of the related party. Value is always `Individual`.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.id

</td><td>

Sys\_id of the related contact record.Table: Contact \[customer\_contact\]

Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.name

</td><td>

Display name of the related contact.Data type: String

</td></tr><tr><td>

relatedParty.role

</td><td>

Role that the related contact plays for the organization.Possible values:

-   `other`: Other contact for the organization.
-   `primaryContact`: Primary contact for the organization.

Data type: String

</td></tr><tr><td>

status

</td><td>

Status of the organization record.Possible values:

-   `active`: Organization is active.
-   `inactive`: Organization is inactive.

Data type: String

</td></tr><tr><td>

tradingName

</td><td>

Name that the organization trades under.Data type: String

</td></tr></tbody>
</table>## cURL request

The following example retrieves the Account record with sys\_id a1b2c3d4e5f6478990abcdef12345678.

```
curl "http://instance.service-now.com/api/sn_tmf_api/v1/party/organization/a1b2c3d4e5f6478990abcdef12345678" \
  --request GET \
  --header "Accept: application/json" \
  --user 'user:password'
```

Response body.

```
{
  "id": "a1b2c3d4e5f6478990abcdef12345678",
  "href": "api/sn_tmf_api/party/organization/a1b2c3d4e5f6478990abcdef12345678",
  "@type": "Account",
  "name": "Advanced Super Computing",
  "legalName": "Advanced Super Computing Inc.",
  "tradingName": "ASC",
  "status": "inactive",
  "partyOrPartyRole": {
    "@type": "Account",
    "role": "Account",
    "name": "customer_partner_vendor_manufacturer"
  },
  "contactMedium": [
    {
      "preferred": false,
      "mediumType": "email",
      "emailAddress": "user@example.com",
      "@type": "EmailContactMedium"
    },
    {
      "preferred": false,
      "mediumType": "businessPhone",
      "phoneNumber": "+1-202-555-0123",
      "@type": "BusinessPhoneContactMedium"
    },
    {
      "preferred": false,
      "mediumType": "faxPhone",
      "phoneNumber": "",
      "@type": "FaxPhoneContactMedium"
    }
  ],
  "externalReference": [
    {
      "externalIdentifierType": "Facebook",
      "name": "facebook.com"
    },
    {
      "externalIdentifierType": "Twitter",
      "name": "twitter.com"
    }
  ],
  "partyCharacteristic": [
    {
      "name": "notes",
      "value": "Strategic hardware partner.",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "registrationCode",
      "value": "23456789",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "accountCode",
      "value": "ACCT0001030",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "identificationNumber",
      "value": "",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "taxId",
      "value": "",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "industry",
      "value": "Manufacturing",
      "valueType": "choice",
      "@type": "StringCharacteristic"
    },
    {
      "name": "numEmployees",
      "value": "",
      "valueType": "integer",
      "@type": "IntegerCharacteristic"
    },
    {
      "name": "rankTier",
      "value": "",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "publiclyTraded",
      "value": "false",
      "valueType": "boolean",
      "@type": "BooleanCharacteristic"
    },
    {
      "name": "stockSymbol",
      "value": "",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "stockPrice",
      "value": "",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "vendorType",
      "value": "Services, Applications",
      "valueType": "list",
      "@type": "StringArrayCharacteristic"
    },
    {
      "name": "marketCap",
      "value": "0",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "profits",
      "value": "0",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "revenuePerYear",
      "value": "0",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "website",
      "value": "example.com",
      "valueType": "string",
      "@type": "StringCharacteristic"
    }
  ],
  "relatedParty": [
    {
      "role": "primaryContact",
      "partyOrPartyRole": {
        "id": "b88d14843bc02300bfe04d72f3efc4cd",
        "name": "Amy Chen",
        "@type": "Individual"
      }
    },
    {
      "role": "other",
      "partyOrPartyRole": {
        "id": "016b7a36ff14a610f8dfffffffffffcb",
        "name": "Mary Star",
        "@type": "Individual"
      }
    }
  ],
  "organizationChildRelationship": [
    {
      "relationshipType": "Partner Account",
      "organization": {
        "id": "9e2fd2ee11b43110f877366201dea674",
        "name": "Startech svcs",
        "href": "api/sn_tmf_api/party/organization/9e2fd2ee11b43110f877366201dea674",
        "@type": "Organization"
      }
    }
  ],
  "organizationParentRelationship": {
    "relationshipType": "Account",
    "organization": {
      "id": "ffc68911c35420105252716b7d40dd55",
      "name": "Funco Intl.",
      "href": "api/sn_tmf_api/party/organization/ffc68911c35420105252716b7d40dd55",
      "@type": "Organization"
    }
  }
}
```

**Parent Topic:**[Party Management Open API v1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/tmf-party-mgmt-API-v1.md)

