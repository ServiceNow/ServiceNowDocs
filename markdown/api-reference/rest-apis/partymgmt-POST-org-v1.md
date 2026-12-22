---
title: Party Management v1 - POST /api/sn\_tmf\_api/v1/party/organization
description: Creates a new party organization record in the Account \[customer\_account\] tables. You can also create and associate Contact and Location records inline during organization creation, eliminating the need for separate POST operations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/api-reference/rest-apis/partymgmt-POST-org-v1.html
release: australia
product: REST APIs
classification: rest-apis
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 17
breadcrumb: [Party Management Open API v1, Party Management Open API, REST API reference, API reference, API implementation and reference]
---

# Party Management v1 - POST /api/sn\_tmf\_api/v1/party/organization

Creates a new party organization record in the Account \[customer\_account\] tables. You can also create and associate Contact and Location records inline during organization creation, eliminating the need for separate POST operations.

## Automatic Location Creation with contactMedium

When you include address information in the **contactMedium** field \(with **@type** set to `GeographicAddressContactMedium`\), the system automatically handles location creation and association based on what you provide:

1.  If you supply a valid locationId, the system links the existing location record to the organization you are creating.
2.  If you provide address attributes \(street, city, country, postCode, stateOrProvince\) along with an invalid or non-existent locationId, the system automatically creates a new location record with those attributes and associates it to the organization.
3.  If you provide address attributes without specifying a locationId at all, the system creates a new location record and associates it to the organization.

**Note:** Location creation requires no mandatory fields. You can provide any combination of address attributes \(street1, street2, city, state, postCode, country\) based on your needs. If you omit all address attributes from the contactMedium section, no location record is created or linked to the organization.

## Inline Contact Creation with relatedParty

When you include contact attributes in the **relatedParty** field without providing a contact ID, the system automatically creates a new contact record and associates it to the organization you are creating. This eliminates the need for a separate POST request to create the contact first. You can include the following contact information directly in the **relatedParty.partyOrPartyRole** object.

Mandatory attributes for inline contact creation:

-   familyName \(or lastName\)
-   email

Optional attributes:

-   givenName
-   middleName
-   gender
-   title
-   nationality
-   contactMedium \(to include phone, address, or other contact details\)

Example: Creating a contact inline without a pre-existing ID.

```
{
  "relatedParty": [
    {
      "role": "primaryContact",
      "partyOrPartyRole": {
        "givenName": "John",
        "familyName": "Doe",
        "email": "john.doe@example.com",
        "@type": "Individual"
      }
    }
  ]
}
```

Legacy approach: Linking an existing contact by ID.

If you already have a contact record, you can link it by providing its sys\_id instead:

```
{
  "relatedParty": [
    {
      "role": "primaryContact",
      "partyOrPartyRole": {
        "id": "existing_contact_sys_id",
        "name": "John Doe",
        "@type": "Individual"
      }
    }
  ]
}
```

Both approaches are supported. The system automatically determines whether to create a new contact or link an existing one based on whether the partyOrPartyRole includes an id field.

## URL format

Versioned URL: `/api/sn_tmf_api/v1/party/organization`

Default URL: `/api/sn_tmf_api/v1/party/organization`

## Supported request parameters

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

<table id="partymgmt-POST-org-request-table" class="rest_api_request_body"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

\{Request object\}

</td><td>

Request object structure for the v1 request.```
{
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
  "city": "String",
  "country": "String",
  "emailAddress": "String",
  "locationId": "String",
  "mediumType": "String",
  "phoneNumber": "String",
  "postCode": "String",
  "preferred": "Boolean",
  "stateOrProvince": "String",
  "street1": "String",
  "street2": "String",
  "validFor": {Object}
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

contactMedium.city

</td><td>

City of the address.Data type: String

</td></tr><tr><td>

contactMedium.country

</td><td>

Country of the address.Data type: String

</td></tr><tr><td>

contactMedium.emailAddress

</td><td>

Email address.Data type: String

</td></tr><tr><td>

contactMedium.locationId

</td><td>

Sys\_id of an existing location record to link to the organization. If the ID is invalid or omitted and address attributes are provided, the system creates a new location record.Table: Location \[cmn\_location\]

Data type: String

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

contactMedium.postCode

</td><td>

Postal code of the address.Data type: String

</td></tr><tr><td>

contactMedium.preferred

</td><td>

Flag that indicates whether this is the preferred contact medium.Possible values:

-   `true`: Preferred contact medium.
-   `false`: Not the preferred contact medium.

Data type: Boolean

</td></tr><tr><td>

contactMedium.stateOrProvince

</td><td>

State or province of the address. For example, `New Jersey`.Data type: String

</td></tr><tr><td>

contactMedium.street1

</td><td>

First line of the street address.Data type: String

</td></tr><tr><td>

contactMedium.street2

</td><td>

Second line of the street address, such as a suite or floor.Data type: String

</td></tr><tr><td>

contactMedium.validFor

</td><td>

Period during which the address is valid.Data type: Object

```
"validFor": {
  "startDateTime": "String"
}
```

</td></tr><tr><td>

contactMedium.validFor.startDateTime

</td><td>

Date and time from which the address is valid, in ISO 8601 format. For example, `2017-03-15T07:49:25.246Z`.Data type: String

</td></tr><tr><td>

externalReference

</td><td>

List of identifiers of the organization in external systems.Data type: Array of Objects

```
"externalReference": [
 {
  "externalIdentifierType": "String",
  "id": "String"
 }
]
```

</td></tr><tr><td>

externalReference.externalIdentifierType

</td><td>

Type of external system or identifier. For example, `linkedin` or `Instagram`.Data type: String

</td></tr><tr><td>

externalReference.id

</td><td>

Identifier of the organization in the external system.Data type: String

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
  "@type": "String"
}
```

</td></tr><tr><td>

organizationChildRelationship.organization.@type

</td><td>

Type of the organization object. Value is always `Organization`.Data type: String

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
  "@type": "String"
}
```

</td></tr><tr><td>

organizationParentRelationship.organization.@type

</td><td>

Type of the organization object. Value is always `Organization`.Data type: String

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

**Note:** For the `industry` and `rankTier` choice fields, **partyCharacteristic.value** accepts the display value. Invalid values trigger a warning message in the response.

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

List of contacts to relate to the organization. To link an existing contact, provide its **id**. To create a new contact, omit **id** and provide the contact attributes. See Inline Contact Creation with relatedParty.Data type: Array of Objects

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
  "@type": "String",
  "contactMedium": [Array],
  "email": "String",
  "familyName": "String",
  "gender": "String",
  "givenName": "String",
  "id": "String",
  "middleName": "String",
  "name": "String",
  "nationality": "String",
  "title": "String"
}
```

</td></tr><tr><td>

relatedParty.partyOrPartyRole.@type

</td><td>

Type of the related party. Value is always `Individual`.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.contactMedium

</td><td>

Inline contact creation only. Phone, address, or other contact details for the new contact. Uses the same structure as **contactMedium**.Data type: Array of Objects

</td></tr><tr><td>

relatedParty.partyOrPartyRole.email

</td><td>

Inline contact creation only. Email address of the new contact. Required for inline contact creation.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.familyName

</td><td>

Inline contact creation only. Last name of the new contact. Required for inline contact creation.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.gender

</td><td>

Inline contact creation only. Gender of the new contact.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.givenName

</td><td>

Inline contact creation only. First name of the new contact.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.id

</td><td>

Sys\_id of an existing contact to link to the organization. If you omit it, the system creates a new contact from the attributes in **relatedParty.partyOrPartyRole**.Table: Contact \[customer\_contact\]

Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.middleName

</td><td>

Inline contact creation only. Middle name of the new contact.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.name

</td><td>

Display name of the existing contact. Used with **id**.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.nationality

</td><td>

Inline contact creation only. Nationality of the new contact.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.title

</td><td>

Inline contact creation only. Prefix or title of the new contact.Data type: String

</td></tr><tr><td>

relatedParty.role

</td><td>

Role that the related contact plays for the organization.Possible values:

-   `Account`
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
</table>## Headers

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

<table><thead><tr><th>

Status code

</th><th>

Description

</th></tr></thead><tbody><tr><td>

200

</td><td>

Successful. The request was successfully processed.**Note:** Response may include a **warning** array if:

-   Invalid **relatedParty** IDs are provided \(related contact or party doesn't exist\).
-   Invalid **locationId** is provided in **contactMedium**. Example warning: `relatedParty[0] is incorrect. User does not exist`.

</td></tr></tbody>
</table>## Response body parameters \(JSON or XML\)

<table id="partymgmt-POST-org-response-table"><thead><tr><th>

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
  "organizationParentRelationship": {Object},
  "createdDate": "String",
  "lastModifiedDate": "String",
  "warning": [Array]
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
  "city": "String",
  "country": "String",
  "emailAddress": "String",
  "locationId": "String",
  "mediumType": "String",
  "phoneNumber": "String",
  "postCode": "String",
  "preferred": "Boolean",
  "stateOrProvince": "String",
  "street1": "String",
  "street2": "String",
  "validFor": {Object}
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

contactMedium.city

</td><td>

City of the address.Data type: String

</td></tr><tr><td>

contactMedium.country

</td><td>

Country of the address.Data type: String

</td></tr><tr><td>

contactMedium.emailAddress

</td><td>

Email address.Data type: String

</td></tr><tr><td>

contactMedium.locationId

</td><td>

Sys\_id of the location record linked to the address.Table: Location \[cmn\_location\]

Data type: String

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

contactMedium.postCode

</td><td>

Postal code of the address.Data type: String

</td></tr><tr><td>

contactMedium.preferred

</td><td>

Flag that indicates whether this is the preferred contact medium.Possible values:

-   `true`: Preferred contact medium.
-   `false`: Not the preferred contact medium.

Data type: Boolean

</td></tr><tr><td>

contactMedium.stateOrProvince

</td><td>

State or province of the address. For example, `New Jersey`.Data type: String

</td></tr><tr><td>

contactMedium.street1

</td><td>

First line of the street address.Data type: String

</td></tr><tr><td>

contactMedium.street2

</td><td>

Second line of the street address, such as a suite or floor.Data type: String

</td></tr><tr><td>

contactMedium.validFor

</td><td>

Period during which the address is valid.Data type: Object

```
"validFor": {
  "startDateTime": "String"
}
```

</td></tr><tr><td>

contactMedium.validFor.startDateTime

</td><td>

Date and time from which the address is valid, in ISO 8601 format. For example, `2017-03-15T07:49:25.246Z`.Data type: String

</td></tr><tr><td>

createdDate

</td><td>

Date and time when the organization record was created, in ISO 8601 format. For example, `2025-06-25T14:32:18.000Z`.Data type: String

</td></tr><tr><td>

externalReference

</td><td>

List of identifiers of the organization in external systems.Data type: Array of Objects

```
"externalReference": [
 {
  "externalIdentifierType": "String",
  "id": "String"
 }
]
```

</td></tr><tr><td>

externalReference.externalIdentifierType

</td><td>

Type of external system or identifier. For example, `linkedin` or `Instagram`.Data type: String

</td></tr><tr><td>

externalReference.id

</td><td>

Identifier of the organization in the external system.Data type: String

</td></tr><tr><td>

href

</td><td>

Link to the Account record.Data type: String

</td></tr><tr><td>

id

</td><td>

Sys\_id of the Account record.Table: Account \[customer\_account\]

Data type: String

</td></tr><tr><td>

lastModifiedDate

</td><td>

Date and time when the organization record was last modified, in ISO 8601 format. For example, `2026-11-05T10:15:42.000Z`.Data type: String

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
  "@type": "String"
}
```

</td></tr><tr><td>

organizationChildRelationship.organization.@type

</td><td>

Type of the organization object. Value is always `Organization`.Data type: String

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
  "@type": "String"
}
```

</td></tr><tr><td>

organizationParentRelationship.organization.@type

</td><td>

Type of the organization object. Value is always `Organization`.Data type: String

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

-   `Account`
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

</td></tr><tr><td>

warning

</td><td>

List of warning messages about parts of the request that couldn't be processed. The record is still created, but without the invalid values. Returned only when a warning occurs.Possible causes:

-   A **relatedParty** ID that doesn't match an existing record.
-   An invalid **locationId** in **contactMedium**.
-   An invalid display value for the `industry` or `rankTier` characteristic.

Example: `relatedParty[0] is incorrect. User does not exist`

Data type: Array of Strings

</td></tr></tbody>
</table>## cURL request

The following example creates an Account record, creates a location from the postal address, and links an existing contact.

```
curl "http://instance.service-now.com/api/sn_tmf_api/v1/party/organization" \
  --request POST \
  --header "Accept: application/json" \
  --header "Content-Type: application/json" \
  --user 'user:password' \
  --data '{
  "@type": "Account",
  "name": "SERVICENOW 144",
  "legalName": "Acme Corp Ltd.",
  "tradingName": "Acme Inc.",
  "status": "active",
  "partyOrPartyRole": {
    "@type": "Account",
    "role": "Account",
    "name": "customer"
  },
  "contactMedium": [
    {
      "preferred": true,
      "mediumType": "email",
      "emailAddress": "athammhd@email.com",
      "@type": "EmailContactMedium"
    },
    {
      "preferred": false,
      "mediumType": "mobilePhone",
      "phoneNumber": "+1-202-555-0198",
      "@type": "PhoneContactMedium"
    },
    {
      "preferred": false,
      "mediumType": "businessPhone",
      "phoneNumber": "+1-202-555-0198",
      "@type": "BusinessPhoneContactMedium"
    },
    {
      "preferred": false,
      "mediumType": "homePhone",
      "phoneNumber": "+1-202-555-0198",
      "@type": "HomePhoneContactMedium"
    },
    {
      "preferred": false,
      "mediumType": "postalAddress",
      "validFor": {
        "startDateTime": "2017-03-15T07:49:25.246Z"
      },
      "@type": "GeographicAddressContactMedium",
      "city": "chennai",
      "country": "INDIA",
      "postCode": "608001",
      "stateOrProvince": "tamil nadu",
      "street1": "samcon street",
      "street2": "adyar,chennai"
    }
  ],
  "externalReference": [
    {
      "externalIdentifierType": "Instagram",
      "id": "Instagram"
    }
  ],
  "partyCharacteristic": [
    {
      "name": "notes",
      "value": "Testing for update the notes",
      "valueType": "string",
      "@type": "StringCharacteristics"
    },
    {
      "name": "registrationCode",
      "value": "006",
      "valueType": "string",
      "@type": "StringCharacteristics"
    },
    {
      "name": "industry",
      "value": "Manufacturing",
      "valueType": "choice",
      "@type": "StringCharacteristics"
    },
    {
      "name": "taxId",
      "value": "CTNUM1000123",
      "valueType": "string",
      "@type": "StringCharacteristics"
    },
    {
      "name": "numEmployees",
      "value": "10",
      "valueType": "integer",
      "@type": "StringCharacteristics"
    },
    {
      "name": "rankTier",
      "value": "Valued Partner",
      "valueType": "string",
      "@type": "StringCharacteristics"
    },
    {
      "name": "publiclyTraded",
      "value": "false",
      "valueType": "boolean",
      "@type": "StringCharacteristics"
    },
    {
      "name": "vendor",
      "value": "false",
      "valueType": "boolean",
      "@type": "StringCharacteristics"
    },
    {
      "name": "manufacturer",
      "value": "false",
      "valueType": "boolean",
      "@type": "StringCharacteristics"
    }
  ],
  "relatedParty": [
    {
      "role": "Account",
      "partyOrPartyRole": {
        "id": "00189b324f1e0200c0adfe618110c76d",
        "name": "Crissy Stark",
        "@type": "Individual"
      }
    }
  ],
  "organizationChildRelationship": [
    {
      "relationshipType": "Partner Account",
      "organization": {
        "id": "051f62b0d7300200e5982cf65e610333",
        "name": "Spark Technologies",
        "@type": "Organization"
      }
    }
  ],
  "organizationParentRelationship": {
    "relationshipType": "Partner Account",
    "organization": {
      "id": "1b1b93da43c63110341605ed0bb8f2f4",
      "name": "Funco Intl.",
      "@type": "Organization"
    }
  }
}'
```

Response body.

```
{
  "id": "0fef075b2fe06a10b79db3bf42faf31c",
  "href": "http://instance.service-now.com/api/sn_tmf_api/v1/party/organization/0fef075b2fe06a10b79db3bf42faf31c",
  "@type": "Account",
  "name": "SERVICENOW 144",
  "legalName": "Acme Corp Ltd.",
  "tradingName": "Acme Inc.",
  "status": "active",
  "partyOrPartyRole": {
    "@type": "Account",
    "role": "Account",
    "name": "customer"
  },
  "contactMedium": [
    {
      "preferred": true,
      "mediumType": "email",
      "emailAddress": "athammhd@email.com",
      "@type": "EmailContactMedium"
    },
    {
      "preferred": false,
      "mediumType": "mobilePhone",
      "phoneNumber": "+1-202-555-0198",
      "@type": "PhoneContactMedium"
    },
    {
      "preferred": false,
      "mediumType": "businessPhone",
      "phoneNumber": "+1-202-555-0198",
      "@type": "BusinessPhoneContactMedium"
    },
    {
      "preferred": false,
      "mediumType": "homePhone",
      "phoneNumber": "+1-202-555-0198",
      "@type": "HomePhoneContactMedium"
    },
    {
      "preferred": false,
      "mediumType": "postalAddress",
      "validFor": {
        "startDateTime": "2017-03-15T07:49:25.246Z"
      },
      "@type": "GeographicAddressContactMedium",
      "locationId": "03e588a17be062105e0d5494548cb68c",
      "city": "chennai",
      "country": "INDIA",
      "postCode": "608001",
      "stateOrProvince": "tamil nadu",
      "street1": "samcon street",
      "street2": "adyar,chennai"
    }
  ],
  "externalReference": [
    {
      "externalIdentifierType": "Instagram",
      "id": "Instagram"
    }
  ],
  "partyCharacteristic": [
    {
      "name": "notes",
      "value": "Testing for update the notes",
      "valueType": "string",
      "@type": "StringCharacteristics"
    },
    {
      "name": "registrationCode",
      "value": "006",
      "valueType": "string",
      "@type": "StringCharacteristics"
    },
    {
      "name": "industry",
      "value": "Manufacturing",
      "valueType": "choice",
      "@type": "StringCharacteristics"
    },
    {
      "name": "taxId",
      "value": "CTNUM1000123",
      "valueType": "string",
      "@type": "StringCharacteristics"
    },
    {
      "name": "numEmployees",
      "value": "10",
      "valueType": "integer",
      "@type": "StringCharacteristics"
    },
    {
      "name": "rankTier",
      "value": "Valued Partner",
      "valueType": "string",
      "@type": "StringCharacteristics"
    },
    {
      "name": "publiclyTraded",
      "value": "false",
      "valueType": "boolean",
      "@type": "StringCharacteristics"
    },
    {
      "name": "vendor",
      "value": "false",
      "valueType": "boolean",
      "@type": "StringCharacteristics"
    },
    {
      "name": "manufacturer",
      "value": "false",
      "valueType": "boolean",
      "@type": "StringCharacteristics"
    }
  ],
  "relatedParty": [
    {
      "role": "Account",
      "partyOrPartyRole": {
        "id": "00189b324f1e0200c0adfe618110c76d",
        "name": "Crissy Stark",
        "@type": "Individual"
      }
    }
  ],
  "organizationChildRelationship": [
    {
      "relationshipType": "Partner Account",
      "organization": {
        "id": "051f62b0d7300200e5982cf65e610333",
        "name": "Spark Technologies",
        "@type": "Organization"
      }
    }
  ],
  "organizationParentRelationship": {
    "relationshipType": "Partner Account",
    "organization": {
      "id": "1b1b93da43c63110341605ed0bb8f2f4",
      "name": "Funco Intl.",
      "@type": "Organization"
    }
  },
  "createdDate": "2025-06-25T14:32:18.000Z",
  "lastModifiedDate": "2025-06-25T14:32:18.000Z"
}
```

**Parent Topic:**[Party Management Open API v1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/tmf-party-mgmt-API-v1.md)

