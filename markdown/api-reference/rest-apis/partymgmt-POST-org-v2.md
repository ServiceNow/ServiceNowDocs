---
title: Party Management v2 - POST /api/sn\_tmf\_api/v2/party/organization
description: Creates a new party organization record in the Account \[customer\_account\] tables. You can also create and associate Contact and Location records inline during organization creation, eliminating the need for separate POST operations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/api-reference/rest-apis/partymgmt-POST-org-v2.html
release: australia
product: REST APIs
classification: rest-apis
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 22
breadcrumb: [Party Management Open API v2, Party Management Open API, REST API reference, API reference, API implementation and reference]
---

# Party Management v2 - POST /api/sn\_tmf\_api/v2/party/organization

Creates a new party organization record in the Account \[customer\_account\] tables. You can also create and associate Contact and Location records inline during organization creation, eliminating the need for separate POST operations.

## Automatic Location Creation with contactMedium

When you include address information in the **contactMedium** field \(with **@type** set to `GeographicalAddressContactMedium`\), the system automatically handles location creation and association based on what you provide:

1.  If you supply a valid locationId, the system links the existing location record to the organization you are creating.
2.  If you provide address attributes \(street, city, country, postCode, stateOrProvince\) along with an invalid or non-existent locationId, the system automatically creates a new location record with those attributes and associates it to the organization.
3.  If you provide address attributes without specifying a locationId at all, the system creates a new location record and associates it to the organization.

**Note:** Location creation requires no mandatory fields. You can provide any combination of address attributes \(street1, street2, city, state, postCode, country\) based on your needs. If you omit all address attributes from the contactMedium section, no location record is created or linked to the organization.

## Inline Contact Creation with relatedParty

When you include contact attributes in the **relatedParty** field without providing a contact ID, the system automatically creates a new contact record and associates it to the organization you are creating. This eliminates the need for a separate POST request to create the contact first. You can include the following contact information directly in the **relatedParty.partyOrPartyRole** object.

Mandatory attributes for inline contact creation:

-   familyName
-   contactMedium entry with contactType set to email and a valid emailAddress

Optional attributes:

-   givenName
-   contactMedium entries for businessPhone, homePhone, or mobilePhone

Example: Creating a contact inline without a pre-existing ID.

```
{
  "relatedParty": [
    {
      "role": "primaryContact",
      "@type": "contact",
      "partyOrPartyRole": {
        "givenName": "John",
        "familyName": "Doe",
        "contactMedium": [
          {
            "contactType": "email",
            "emailAddress": "john.doe@example.com",
            "@type": "EmailContactMedium"
          }
        ],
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
      "@type": "contact",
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

Versioned URL: `/api/sn_tmf_api/{version_number}/party/organization`

Default URL: `/api/sn_tmf_api/v2/party/organization`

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

<table id="partymgmt-POST-org-v2-request-table" class="rest_api_request_body"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

\{Request object\}

</td><td>

Account record to create. Requires **name** and **@type**.```
{
  "@type": "String",
  "externalId": "String",
  "name": "String",
  "legalName": "String",
  "tradingName": "String",
  "organizationType": "String",
  "status": "String",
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

Required. Type of organization record to create or update. Replaces the root **partyOrPartyRole** object from v1. Value must be `Account`. Any other value returns an error.Data type: String

</td></tr><tr><td>

contactMedium

</td><td>

List of ways to contact the organization. Each entry requires **@type**, **contactType**, and **preferred**.Data type: Array of Objects

```
"contactMedium": [
 {
  "@type": "String",
  "city": "String",
  "contactType": "String",
  "country": "String",
  "emailAddress": "String",
  "latitude": "String",
  "locationId": "String",
  "longitude": "String",
  "phoneNumber": "String",
  "postCode": "String",
  "preferred": Boolean,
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

-   `EmailContactMedium`: Email address.
-   `FaxPhoneContactMedium`: Fax number.
-   `GeographicalAddressContactMedium`: Physical address.
-   `PhoneContactMedium`: Phone number.

Data type: String

</td></tr><tr><td>

contactMedium.city

</td><td>

City of the address.Data type: String

</td></tr><tr><td>

contactMedium.contactType

</td><td>

Type of contact channel. Replaces the v1 **mediumType** parameter.Valid values:

-   `email`: Email address.
-   `faxPhone`: Fax number.
-   `phone`: Phone number.
-   `postalAddress`: Physical address.

**Note:** Entries with any other value, such as `mobilePhone`, `businessPhone`, or `homePhone`, are ignored. The response doesn't return a warning for them.

Data type: String

</td></tr><tr><td>

contactMedium.country

</td><td>

Country of the address.Data type: String

</td></tr><tr><td>

contactMedium.emailAddress

</td><td>

Email address. Used when **contactType** is `email`.Data type: String

</td></tr><tr><td>

contactMedium.latitude

</td><td>

Latitude of the address.Data type: String

</td></tr><tr><td>

contactMedium.locationId

</td><td>

Sys\_id or external\_id of an existing location record to link to the organization. Used when **contactType** is `postalAddress`.How the location is handled:

-   If the locationId matches a location, the system links that location to the organization.
-   If the matching location belongs to a Consumer, the address is skipped and the response returns a warning.
-   If the locationId doesn't match a location, the system creates a new location from the address fields and saves the locationId as its external ID.
-   If you omit locationId, the system creates a new location from the address fields.

Table: Location \[cmn\_location\]

Data type: String

</td></tr><tr><td>

contactMedium.longitude

</td><td>

Longitude of the address.Data type: String

</td></tr><tr><td>

contactMedium.phoneNumber

</td><td>

Phone or fax number. Used when **contactType** is a phone or fax type.Data type: String

</td></tr><tr><td>

contactMedium.postCode

</td><td>

Postal code of the address.Data type: String

</td></tr><tr><td>

contactMedium.preferred

</td><td>

Flag that indicates whether this is the preferred contact medium.Valid values:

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

Period during which the contact medium is valid.Data type: Object

```
"validFor": {
  "startDateTime": "String"
}
```

</td></tr><tr><td>

contactMedium.validFor.startDateTime

</td><td>

Date and time from which the contact medium is valid, in ISO 8601 format. For example, `2017-03-15T07:49:25.246Z`.Data type: String

</td></tr><tr><td>

externalId

</td><td>

Identifier of the record in your source system or third-party application. Leading and trailing spaces are removed, and a blank value is ignored.On a PATCH request, you can't clear an external ID once it's set. If you send a blank value for a record that already has one, the existing value is kept and the response includes a warning.

Data type: String

</td></tr><tr><td>

externalReference

</td><td>

List of identifiers of the organization in external systems, such as social profiles. Each entry requires **externalIdentifierType** and **id**.Data type: Array of Objects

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

Name of the external system or social channel. For example, `Instagram` or `LinkedIn`.Data type: String

</td></tr><tr><td>

externalReference.id

</td><td>

Identifier of the party in the external system, such as a profile URL or handle.Data type: String

</td></tr><tr><td>

legalName

</td><td>

Legal name of the organization.Data type: String

</td></tr><tr><td>

name

</td><td>

Required. Name of the organization.Data type: String

</td></tr><tr><td>

organizationChildRelationship

</td><td>

List of child organizations to relate to this organization, such as partner, subsidiary, or branch accounts. Each entry requires **relationshipType** and **organization**.Data type: Array of Objects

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

Details about the child organization. Requires **id**, **name**, and **@type**.Data type: Object

```
"organization": {
  "@type": "String",
  "id": "String",
  "name": "String"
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

Type of relationship between this organization and the child organization.In requests, the value is converted to lowercase and must match a relationship type defined in your instance. If no match is found, the response includes a warning. Available values depend on your instance configuration.

Table: Account Relationship Type \[sn\_customerservice\_account\_relationship\_type\]

Data type: String

</td></tr><tr><td>

organizationParentRelationship

</td><td>

Parent organization to relate to this organization. Requires **relationshipType** and **organization**.Data type: Object

```
"organizationParentRelationship": {
  "relationshipType": "String",
  "organization": {Object}
}
```

</td></tr><tr><td>

organizationParentRelationship.organization

</td><td>

Details about the parent organization. Requires **id**, **name**, and **@type**.Data type: Object

```
"organization": {
  "@type": "String",
  "id": "String",
  "name": "String"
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

Type of relationship between this organization and its parent.The value is converted to lowercase and must match a relationship type defined in your instance. If no match is found, the response includes a warning. Available values depend on your instance configuration.

Table: Account Relationship Type \[sn\_customerservice\_account\_relationship\_type\]

Data type: String

</td></tr><tr><td>

organizationType

</td><td>

Account classification of the organization. Replaces **partyOrPartyRole.name** from v1. To set more than one classification, join them with underscores. The value is converted to lowercase.Possible values:

-   `customer`
-   `manufacturer`
-   `partner`
-   `vendor`

For example, `customer_partner`.

Data type: String

</td></tr><tr><td>

partyCharacteristic

</td><td>

List of characteristics of the organization, such as industry and number of employees. Each entry requires **name**, **value**, **valueType**, and **@type**.Data type: Array of Objects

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
-   `customer`: Request only.
-   `identificationNumber`
-   `industry`
-   `manufacturer`: Request only.
-   `marketCap`
-   `notes`
-   `numEmployees`
-   `partner`: Request only.
-   `profits`
-   `publiclyTraded`
-   `rankTier`
-   `registrationCode`
-   `revenuePerYear`
-   `stockPrice`
-   `stockSymbol`
-   `taxId`
-   `vendor`: Request only.
-   `vendorType`
-   `website`

**Note:** For the `industry` and `rankTier` characteristics, provide the display value of the choice, such as `Manufacturing` or `Valued Partner`. An invalid value returns a warning.

Data type: String

</td></tr><tr><td>

partyCharacteristic.value

</td><td>

Value of the characteristic. GET returns all values as strings, regardless of **valueType**. For example, `"false"` or `"10"`.Data type: String. Requests also accept a Boolean, or an Array of Strings for `vendorType`.

</td></tr><tr><td>

partyCharacteristic.valueType

</td><td>

Data type of the characteristic's value.Possible values:

-   `boolean`
-   `choice`
-   `currency`
-   `integer`
-   `list`
-   `string`
-   `url`

Data type: String

</td></tr><tr><td>

relatedParty

</td><td>

List of contacts to relate to the organization. Each entry requires **role** and **@type** set to `contact`.For each entry, the system links or creates a contact based on what you provide in **partyOrPartyRole**:

-   If the **id** matches an existing contact, the system links that contact to the organization.
-   If you omit **id**, or it doesn't match a contact, the system creates a new contact from **familyName**, **givenName**, and **contactMedium**. A supplied **id** is saved as the new contact's external ID.
-   If a new contact is missing **familyName** or a valid email entry in **contactMedium**, the contact isn't created and the response returns a warning.

Data type: Array of Objects

```
"relatedParty": [
 {
  "@type": "String",
  "role": "String",
  "partyOrPartyRole": {Object}
 }
]
```

</td></tr><tr><td>

relatedParty.@type

</td><td>

Type of the related party. Value is always `contact`. Required in each request entry.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole

</td><td>

Details about the contact to link or create. To link an existing contact, provide **id**. To create a new contact, provide **familyName** and a **contactMedium** entry with an email address.Data type: Object

```
"partyOrPartyRole": {
  "@type": "String",
  "contactMedium": [Array],
  "familyName": "String",
  "givenName": "String",
  "id": "String",
  "name": "String"
}
```

</td></tr><tr><td>

relatedParty.partyOrPartyRole.@type

</td><td>

Type of the related party record. For example, `Individual`.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.contactMedium

</td><td>

List of contact details for a new contact. Must include an entry with **contactType** set to `email` and a valid **emailAddress**. Address entries are ignored, and invalid email addresses or phone numbers return a warning.Data type: Array of Objects

```
"contactMedium": [
 {
  "@type": "String",
  "contactType": "String",
  "emailAddress": "String",
  "phoneNumber": "String"
 }
]
```

</td></tr><tr><td>

relatedParty.partyOrPartyRole.contactMedium.@type

</td><td>

Schema or subclass type of the contact medium. For example, `EmailContactMedium`.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.contactMedium.contactType

</td><td>

Type of contact channel.Possible values:

-   `businessPhone`: Business phone number.
-   `email`: Email address.
-   `homePhone`: Home phone number.
-   `mobilePhone`: Mobile phone number.

Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.contactMedium.emailAddress

</td><td>

Email address of the new contact. Used when **contactType** is `email`.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.contactMedium.phoneNumber

</td><td>

Phone number of the new contact. Used when **contactType** is a phone type.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.familyName

</td><td>

Last name of the new contact. Required to create a contact inline.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.givenName

</td><td>

First name of the new contact.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.id

</td><td>

Sys\_id of the related contact record. Requests also accept the contact's external\_id.Table: Contact \[customer\_contact\]

Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.name

</td><td>

Display name of the related contact.Data type: String

</td></tr><tr><td>

relatedParty.role

</td><td>

Role that the related contact plays for the organization. The value isn't case-sensitive.Possible values:

-   `other`: Other contact for the organization.
-   `primaryContact`: Primary contact for the organization. If you send more than one, only the first is used.

Data type: String

</td></tr><tr><td>

status

</td><td>

Status of the organization record. The value isn't case-sensitive.Valid values:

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

Successful. The request was successfully processed.**Note:** Response may include a **warnings** array if:

-   Invalid **relatedParty** IDs are provided \(related contact or party doesn't exist\).
-   Invalid **locationId** is provided in **contactMedium**. Example warning: `relatedParty[0] is incorrect. User does not exist`.

</td></tr></tbody>
</table>## Response body parameters \(JSON or XML\)

<table id="partymgmt-POST-org-v2-response-table"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

\{Response object\}

</td><td>

New Account record. The response returns the fields sent in the request, plus the record's **id**, **href**, and dates. Contacts that were linked or created inline include their sys\_id in **relatedParty.partyOrPartyRole.id**.```
{
  "id": "String",
  "href": "String",
  "@type": "String",
  "externalId": "String",
  "name": "String",
  "legalName": "String",
  "tradingName": "String",
  "organizationType": "String",
  "status": "String",
  "createdDate": "String",
  "lastModifiedDate": "String",
  "contactMedium": [Array],
  "externalReference": [Array],
  "partyCharacteristic": [Array],
  "relatedParty": [Array],
  "organizationChildRelationship": [Array],
  "organizationParentRelationship": {Object},
  "warnings": [Array]
}
```

</td></tr><tr><td>

@type

</td><td>

Type of the organization record. Value is always `Account`.Data type: String

</td></tr><tr><td>

contactMedium

</td><td>

List of ways to contact the organization, as sent in the request.Data type: Array of Objects

```
"contactMedium": [
 {
  "@type": "String",
  "city": "String",
  "contactType": "String",
  "country": "String",
  "emailAddress": "String",
  "latitude": "String",
  "locationId": "String",
  "longitude": "String",
  "phoneNumber": "String",
  "postCode": "String",
  "preferred": Boolean,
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

-   `EmailContactMedium`: Email address.
-   `FaxPhoneContactMedium`: Fax number.
-   `GeographicalAddressContactMedium`: Physical address.
-   `PhoneContactMedium`: Phone number.

Data type: String

</td></tr><tr><td>

contactMedium.city

</td><td>

City of the address.Data type: String

</td></tr><tr><td>

contactMedium.contactType

</td><td>

Type of contact channel. Replaces the v1 **mediumType** parameter.Valid values:

-   `email`: Email address.
-   `faxPhone`: Fax number.
-   `phone`: Phone number.
-   `postalAddress`: Physical address.

**Note:** Entries with any other value, such as `mobilePhone`, `businessPhone`, or `homePhone`, are ignored. The response doesn't return a warning for them.

Data type: String

</td></tr><tr><td>

contactMedium.country

</td><td>

Country of the address.Data type: String

</td></tr><tr><td>

contactMedium.emailAddress

</td><td>

Email address. Used when **contactType** is `email`.Data type: String

</td></tr><tr><td>

contactMedium.latitude

</td><td>

Latitude of the address.Data type: String

</td></tr><tr><td>

contactMedium.locationId

</td><td>

Sys\_id of the location record linked to the address.Table: Location \[cmn\_location\]

Data type: String

</td></tr><tr><td>

contactMedium.longitude

</td><td>

Longitude of the address.Data type: String

</td></tr><tr><td>

contactMedium.phoneNumber

</td><td>

Phone or fax number. Used when **contactType** is a phone or fax type.Data type: String

</td></tr><tr><td>

contactMedium.postCode

</td><td>

Postal code of the address.Data type: String

</td></tr><tr><td>

contactMedium.preferred

</td><td>

Flag that indicates whether this is the preferred contact medium.Valid values:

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

Period during which the contact medium is valid.Data type: Object

```
"validFor": {
  "startDateTime": "String"
}
```

</td></tr><tr><td>

contactMedium.validFor.startDateTime

</td><td>

Date and time from which the contact medium is valid, in ISO 8601 format. For example, `2017-03-15T07:49:25.246Z`.Data type: String

</td></tr><tr><td>

createdDate

</td><td>

Date and time when the organization record was created, in ISO 8601 format. For example, `2025-06-25T14:32:18.000Z`.Data type: String

</td></tr><tr><td>

externalId

</td><td>

Identifier of the record in your source system or third-party application. Returned only when the record has an external ID.Data type: String

</td></tr><tr><td>

externalReference

</td><td>

List of identifiers of the organization in external systems, as sent in the request.Data type: Array of Objects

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

Name of the external system or social channel. For example, `Instagram` or `LinkedIn`.Data type: String

</td></tr><tr><td>

externalReference.id

</td><td>

Identifier of the party in the external system, such as a profile URL or handle.Data type: String

</td></tr><tr><td>

href

</td><td>

Link to the Account record.Data type: String

</td></tr><tr><td>

id

</td><td>

Sys\_id of the Account record. Always the sys\_id, even when the record has an external ID.Table: Account \[customer\_account\]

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

List of child organizations related to this organization, such as partner, subsidiary, or branch accounts.Data type: Array of Objects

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

Details about the child organization. Requires **id**, **name**, and **@type**.Data type: Object

```
"organization": {
  "@type": "String",
  "id": "String",
  "name": "String"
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

Type of relationship between this organization and the child organization.In requests, the value is converted to lowercase and must match a relationship type defined in your instance. If no match is found, the response includes a warning. Available values depend on your instance configuration.

Table: Account Relationship Type \[sn\_customerservice\_account\_relationship\_type\]

Data type: String

</td></tr><tr><td>

organizationParentRelationship

</td><td>

Parent organization of this organization. Empty if the organization has no parent.Data type: Object

```
"organizationParentRelationship": {
  "relationshipType": "String",
  "organization": {Object}
}
```

</td></tr><tr><td>

organizationParentRelationship.organization

</td><td>

Details about the parent organization. Requires **id**, **name**, and **@type**.Data type: Object

```
"organization": {
  "@type": "String",
  "id": "String",
  "name": "String"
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

Type of relationship between this organization and its parent.The value is converted to lowercase and must match a relationship type defined in your instance. If no match is found, the response includes a warning. Available values depend on your instance configuration.

Table: Account Relationship Type \[sn\_customerservice\_account\_relationship\_type\]

Data type: String

</td></tr><tr><td>

organizationType

</td><td>

Account classification of the organization, such as `customer` or `customer_partner`. Multiple classifications are joined with underscores, in the order customer, partner, vendor, manufacturer. Returned only when the account has at least one classification.Data type: String

</td></tr><tr><td>

partyCharacteristic

</td><td>

List of characteristics of the organization, such as industry and number of employees.Data type: Array of Objects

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
-   `customer`: Request only.
-   `identificationNumber`
-   `industry`
-   `manufacturer`: Request only.
-   `marketCap`
-   `notes`
-   `numEmployees`
-   `partner`: Request only.
-   `profits`
-   `publiclyTraded`
-   `rankTier`
-   `registrationCode`
-   `revenuePerYear`
-   `stockPrice`
-   `stockSymbol`
-   `taxId`
-   `vendor`: Request only.
-   `vendorType`
-   `website`

**Note:** For the `industry` and `rankTier` characteristics, provide the display value of the choice, such as `Manufacturing` or `Valued Partner`. An invalid value returns a warning.

Data type: String

</td></tr><tr><td>

partyCharacteristic.value

</td><td>

Value of the characteristic. GET returns all values as strings, regardless of **valueType**. For example, `"false"` or `"10"`.Data type: String. Requests also accept a Boolean, or an Array of Strings for `vendorType`.

</td></tr><tr><td>

partyCharacteristic.valueType

</td><td>

Data type of the characteristic's value.Possible values:

-   `boolean`
-   `choice`
-   `currency`
-   `integer`
-   `list`
-   `string`
-   `url`

Data type: String

</td></tr><tr><td>

relatedParty

</td><td>

List of contacts related to the organization, as sent in the request.Data type: Array of Objects

```
"relatedParty": [
 {
  "@type": "String",
  "role": "String",
  "partyOrPartyRole": {Object}
 }
]
```

</td></tr><tr><td>

relatedParty.@type

</td><td>

Type of the related party. Value is always `contact`. Required in each request entry.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole

</td><td>

Details about the related contact, as sent in the request. For a contact that was linked or created, **id** holds the contact's sys\_id.Data type: Object

```
"partyOrPartyRole": {
  "@type": "String",
  "contactMedium": [Array],
  "familyName": "String",
  "givenName": "String",
  "id": "String",
  "name": "String"
}
```

</td></tr><tr><td>

relatedParty.partyOrPartyRole.@type

</td><td>

Type of the related party record. For example, `Individual`.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.contactMedium

</td><td>

List of contact details for an inline contact, as sent in the request.Data type: Array of Objects

```
"contactMedium": [
 {
  "@type": "String",
  "contactType": "String",
  "emailAddress": "String",
  "phoneNumber": "String"
 }
]
```

</td></tr><tr><td>

relatedParty.partyOrPartyRole.familyName

</td><td>

Last name of an inline contact, as sent in the request.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.givenName

</td><td>

First name of an inline contact, as sent in the request.Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.id

</td><td>

Sys\_id of the related contact record. Requests also accept the contact's external\_id.Table: Contact \[customer\_contact\]

Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.name

</td><td>

Display name of the related contact.Data type: String

</td></tr><tr><td>

relatedParty.role

</td><td>

Role that the related contact plays for the organization. The value isn't case-sensitive.Possible values:

-   `other`: Other contact for the organization.
-   `primaryContact`: Primary contact for the organization. If you send more than one, only the first is used.

Data type: String

</td></tr><tr><td>

status

</td><td>

Status of the organization record, as sent in the request.Data type: String

</td></tr><tr><td>

tradingName

</td><td>

Name that the organization trades under.Data type: String

</td></tr><tr><td>

warnings

</td><td>

List of warning messages about parts of the request that couldn't be processed. The request still succeeds, but the record is created or updated without the invalid values. Returned only when a warning occurs.Data type: Array of Strings

</td></tr></tbody>
</table>## cURL request

The following example creates an Account record, creates a location from the postal address, and creates two contacts inline.

```
curl "http://instance.service-now.com/api/sn_tmf_api/v2/party/organization" \
  --request POST \
  --header "Accept: application/json" \
  --header "Content-Type: application/json" \
  --user 'user:password' \
  --data '{
  "name": "SERVICENOW 144",
  "legalName": "Acme Corp Ltd.",
  "tradingName": "Acme Inc.",
  "contactMedium": [
    {
      "preferred": true,
      "contactType": "email",
      "emailAddress": "athammhd@email.com",
      "@type": "EmailContactMedium"
    },
    {
      "preferred": false,
      "contactType": "phone",
      "phoneNumber": "+1-202-555-0198",
      "@type": "PhoneContactMedium"
    },
    {
      "preferred": false,
      "contactType": "faxPhone",
      "phoneNumber": "+1-202-555-0199",
      "@type": "FaxPhoneContactMedium"
    },
    {
      "preferred": false,
      "contactType": "postalAddress",
      "validFor": {
        "startDateTime": "2017-03-15T07:49:25.246Z"
      },
      "@type": "GeographicalAddressContactMedium",
      "locationId": "12345678901234567",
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
      "name": "customer",
      "value": "true",
      "valueType": "boolean",
      "@type": "StringCharacteristics"
    },
    {
      "name": "registrationCode",
      "value": "003",
      "valueType": "string",
      "@type": "StringCharacteristics"
    },
    {
      "name": "vendorType",
      "value": ["Hardware"],
      "valueType": "array",
      "@type": "StringArrayCharacteristic"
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
      "name": "stockSymbol",
      "value": "Market",
      "valueType": "string",
      "@type": "StringCharacteristics"
    },
    {
      "name": "stockPrice",
      "value": "1000",
      "valueType": "string",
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
    },
    {
      "name": "marketCap",
      "value": "0",
      "valueType": "currency",
      "@type": "StringCharacteristics"
    },
    {
      "name": "profits",
      "value": "0",
      "valueType": "currency",
      "@type": "StringCharacteristics"
    },
    {
      "name": "revenuePerYear",
      "value": "0",
      "valueType": "currency",
      "@type": "StringCharacteristics"
    }
  ],
  "relatedParty": [
    {
      "role": "primaryContact",
      "@type": "contact",
      "partyOrPartyRole": {
        "givenName": "John",
        "familyName": "Doe",
        "contactMedium": [
          {
            "contactType": "email",
            "emailAddress": "john.doe@example.com",
            "@type": "EmailContactMedium"
          }
        ],
        "@type": "Individual"
      }
    },
    {
      "role": "other",
      "@type": "contact",
      "partyOrPartyRole": {
        "givenName": "Mary",
        "familyName": "Star",
        "contactMedium": [
          {
            "contactType": "email",
            "emailAddress": "mary.star@example.com",
            "@type": "EmailContactMedium"
          }
        ],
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
    "relationshipType": "Account",
    "organization": {
      "id": "9e2fd2ee11b43110f877366201dea674",
      "name": "Global Holdings Ltd.",
      "@type": "Organization"
    }
  },
  "status": "active",
  "@type": "Account"
}'
```

Response body.

```
{
  "id": "0fef075b2fe06a10b79db3bf42faf31c",
  "href": "http://instance.service-now.com/api/sn_tmf_api/v2/party/organization/0fef075b2fe06a10b79db3bf42faf31c",
  "name": "SERVICENOW 144",
  "legalName": "Acme Corp Ltd.",
  "tradingName": "Acme Inc.",
  "contactMedium": [
    {
      "preferred": true,
      "contactType": "email",
      "emailAddress": "athammhd@email.com",
      "@type": "EmailContactMedium"
    },
    {
      "preferred": false,
      "contactType": "phone",
      "phoneNumber": "+1-202-555-0198",
      "@type": "PhoneContactMedium"
    },
    {
      "preferred": false,
      "contactType": "faxPhone",
      "phoneNumber": "+1-202-555-0199",
      "@type": "FaxPhoneContactMedium"
    },
    {
      "preferred": false,
      "contactType": "postalAddress",
      "validFor": {
        "startDateTime": "2017-03-15T07:49:25.246Z"
      },
      "@type": "GeographicalAddressContactMedium",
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
      "name": "customer",
      "value": "true",
      "valueType": "boolean",
      "@type": "StringCharacteristics"
    },
    {
      "name": "registrationCode",
      "value": "003",
      "valueType": "string",
      "@type": "StringCharacteristics"
    },
    {
      "name": "vendorType",
      "value": ["Hardware"],
      "valueType": "array",
      "@type": "StringArrayCharacteristic"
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
      "name": "stockSymbol",
      "value": "Market",
      "valueType": "string",
      "@type": "StringCharacteristics"
    },
    {
      "name": "stockPrice",
      "value": "1000",
      "valueType": "string",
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
    },
    {
      "name": "marketCap",
      "value": "0",
      "valueType": "currency",
      "@type": "StringCharacteristics"
    },
    {
      "name": "profits",
      "value": "0",
      "valueType": "currency",
      "@type": "StringCharacteristics"
    },
    {
      "name": "revenuePerYear",
      "value": "0",
      "valueType": "currency",
      "@type": "StringCharacteristics"
    }
  ],
  "relatedParty": [
    {
      "role": "primaryContact",
      "@type": "contact",
      "partyOrPartyRole": {
        "id": "eaf68911c35420105252716b7d40ddde",
        "givenName": "John",
        "familyName": "Doe",
        "contactMedium": [
          {
            "contactType": "email",
            "emailAddress": "john.doe@example.com",
            "@type": "EmailContactMedium"
          }
        ],
        "name": "John Doe",
        "@type": "Individual"
      }
    },
    {
      "role": "other",
      "@type": "contact",
      "partyOrPartyRole": {
        "id": "776a22ea11f43110f877366201dea6b7",
        "givenName": "Mary",
        "familyName": "Star",
        "contactMedium": [
          {
            "contactType": "email",
            "emailAddress": "mary.star@example.com",
            "@type": "EmailContactMedium"
          }
        ],
        "name": "Mary Star",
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
    "relationshipType": "Account",
    "organization": {
      "id": "9e2fd2ee11b43110f877366201dea674",
      "name": "Global Holdings Ltd.",
      "@type": "Organization"
    }
  },
  "status": "active",
  "@type": "Account",
  "createdDate": "2025-06-25T14:32:18.000Z",
  "lastModifiedDate": "2025-06-25T14:32:18.000Z"
}
```

**Parent Topic:**[Party Management Open API v2](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/tmf-party-mgmt-API-v2.md)

