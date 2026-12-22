---
title: Party Management v2 – PATCH/api/sn\_tmf\_api/v2/party/individual/\{id\}
description: Updates an existing individual party record in the Consumer \[csm\_consumer\] or Contact \[customer\_contact\] table without replacing the entire resource.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/api-reference/rest-apis/partymgmt-PATCH-id-v2.html
release: australia
product: REST APIs
classification: rest-apis
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 14
breadcrumb: [Party Management Open API v2, Party Management Open API, REST API reference, API reference, API implementation and reference]
---

# Party Management v2 – PATCH/api/sn\_tmf\_api/v2/party/individual/\{id\}

Updates an existing individual party record in the Consumer \[csm\_consumer\] or Contact \[customer\_contact\] table without replacing the entire resource.

## URL format

Versioned URL: `/api/sn_tmf_api/{version_number}/party/individual/{id}`

Default URL: `/api/sn_tmf_api/v2/party/individual/{id}`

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

Sys\_id of the Consumer or Contact record to update. External IDs aren't accepted.Tables: Consumer \[csm\_consumer\] or Contact \[customer\_contact\]

Data type: String

</td></tr></tbody>
</table>|Name|Description|
|----|-----------|
|None| |

<table id="partymgmt-PATCH-id-v2-request-table" class="rest_api_request_body"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

\{Request object\}

</td><td>

Fields to update on the Consumer or Contact record. Include only the fields to change, plus the required **@type**. The **@type** value must match the record type.```
{
  "@type": "String",
  "externalId": "String",
  "name": "String",
  "givenName": "String",
  "middleName": "String",
  "familyName": "String",
  "gender": "String",
  "nationality": "String",
  "title": "String",
  "status": "String",
  "contactMedium": [Array],
  "externalReference": [Array],
  "partyCharacteristic": [Array],
  "relatedParty": [Array]
}
```

</td></tr><tr><td>

@type

</td><td>

Required. Type of individual record to create or update. Replaces the root **partyOrPartyRole** object from v1. The value isn't case-sensitive.Valid values:

-   `Consumer`: Consumer record.
-   `Contact`: Contact record.

Any other value, including `Account`, returns an error.

Data type: String

</td></tr><tr><td>

contactMedium

</td><td>

List of ways to contact the individual.For a Contact, a POST request must include an entry with **contactType** set to `email` and a valid **emailAddress**.

Data type: Array of Objects

```
"contactMedium": [
 {
  "@type": "String",
  "city": "String",
  "contactType": "String",
  "country": "String",
  "emailAddress": "String",
  "locationId": "String",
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

-   `BusinessPhoneContactMedium`: Business phone number.
-   `EmailContactMedium`: Email address.
-   `FaxContactMedium`: Fax number.
-   `GeographicalAddressContactMedium`: Physical address.
-   `HomePhoneContactMedium`: Home phone number.
-   `MobilePhoneContactMedium`: Mobile phone number.

Data type: String

</td></tr><tr><td>

contactMedium.city

</td><td>

City of the address.Data type: String

</td></tr><tr><td>

contactMedium.contactType

</td><td>

Type of contact channel. Replaces the v1 **mediumType** parameter.Possible values:

-   `businessPhone`: Business phone number.
-   `email`: Email address.
-   `faxPhone`: Fax number.
-   `homePhone`: Home phone number.
-   `mobilePhone`: Mobile phone number.
-   `postalAddress`: Physical address.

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

contactMedium.locationId

</td><td>

Sys\_id or external\_id of an existing location record to link to the individual. Used when **contactType** is `postalAddress`.How the location is handled depends on the record type:

-   Consumer: If you provide a locationId that doesn't exist, the system creates a new location from the address fields and returns a warning. If you omit locationId, the system creates a new location from the address fields.
-   Contact: The locationId must match an existing location. If it doesn't, the address is skipped and the response returns a warning.

Table: Location \[cmn\_location\]

Data type: String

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

List of identifiers of the individual in external systems, such as social profiles. Each entry requires **externalIdentifierType** and **id**.Data type: Array of Objects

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

familyName

</td><td>

Last name of the individual.Data type: String

</td></tr><tr><td>

gender

</td><td>

Gender of the individual. Must match a choice value on the record. For a Contact created without a gender, the value is set to `Not Specified`.Data type: String

</td></tr><tr><td>

givenName

</td><td>

First name of the individual.Data type: String

</td></tr><tr><td>

middleName

</td><td>

Middle name of the individual.Data type: String

</td></tr><tr><td>

name

</td><td>

User name of the individual. For a Contact, the user name must be unique.Data type: String

</td></tr><tr><td>

nationality

</td><td>

Nationality of the individual.Data type: String

</td></tr><tr><td>

partyCharacteristic

</td><td>

List of characteristics of the individual, such as notification and date format preferences. Each entry requires **name**, **valueType**, and **@type**.Data type: Array of Objects

```
"partyCharacteristic": [
 {
  "@type": "String",
  "name": "String",
  "value": "String or Boolean",
  "valueType": "String"
 }
]
```

</td></tr><tr><td>

partyCharacteristic.@type

</td><td>

Subclass type of the characteristic.Possible values:

-   `BooleanCharacteristic`
-   `StringCharacteristic`

Data type: String

</td></tr><tr><td>

partyCharacteristic.name

</td><td>

Name of the characteristic.Possible values for a Consumer:

-   `dateFormat`
-   `notes`
-   `notification`
-   `preferredLanguage`
-   `timeFormat`
-   `timeZone`
-   `user`

Possible values for a Contact:

-   `dateFormat`
-   `eduStatus`
-   `notification`
-   `preferredLanguage`
-   `source`
-   `timeFormat`
-   `timeZone`
-   `vip`
-   `webServiceAccessOnly`

Data type: String

</td></tr><tr><td>

partyCharacteristic.value

</td><td>

Value of the characteristic. Choice characteristics, such as `dateFormat` and `timeZone`, take the display value. An invalid choice value returns a warning.Data type: String, or Boolean for `vip` and `webServiceAccessOnly`

</td></tr><tr><td>

partyCharacteristic.valueType

</td><td>

Data type of the characteristic's value.Possible values:

-   `boolean`
-   `string`

Data type: String

</td></tr><tr><td>

relatedParty

</td><td>

List of parties related to the individual. The rules depend on the record type:-   Consumer: Optional. Use the `User` role to link a user. Each `User` entry requires **@type** set to `User`, or the request fails. Entries with any other role are ignored and return a warning.
-   Contact: Required on POST. Must include an entry with the `Account` role, **@type** set to `Account`, and a **partyOrPartyRole** object with **@type** and the **id** of an existing account. Only the first `Account` entry is used. On PATCH, omit this object to keep the current account. An empty array returns an error.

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

Type of the related party.Possible values:

-   `Account`: Account of a Contact.
-   `User`: User linked to a Consumer.

Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole

</td><td>

Details about the related party.Data type: Object

```
"partyOrPartyRole": {
  "@type": "String",
  "id": "String",
  "name": "String"
}
```

</td></tr><tr><td>

relatedParty.partyOrPartyRole.@type

</td><td>

Type of the related party record.Possible values:

-   `Individual`: Related party is a user.
-   `Organization`: Related party is an account.

Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.id

</td><td>

Sys\_id of the related record. For a Contact's account, requests also accept the account's external\_id, and the response returns the sys\_id.Table: Depends on the role:

-   Account: Account \[customer\_account\]
-   User: User \[sys\_user\]

Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.name

</td><td>

Display name of the related party.Data type: String

</td></tr><tr><td>

relatedParty.role

</td><td>

Role that the related party plays for the individual.Possible values:

-   `Account`: Account of a Contact.
-   `User`: User linked to a Consumer.

Data type: String

</td></tr><tr><td>

status

</td><td>

Status of the individual record. The value isn't case-sensitive. Any value other than `inactive` sets the record to active.Valid values:

-   `active`: Record is active.
-   `inactive`: Record is inactive.

Data type: String

</td></tr><tr><td>

title

</td><td>

Prefix or title of the individual. For example, `Mr`, `Ms`, or `Dr`.Data type: String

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

|Status code|Description|
|-----------|-----------|
|200|Successful. The request was successfully processed.|

## Response body parameters \(JSON or XML\)

<table id="partymgmt-PATCH-id-v2-response-table"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

\{Response object\}

</td><td>

Updated Consumer or Contact record. The response returns the fields sent in the request, plus the record's **id** and **href**.```
{
  "id": "String",
  "href": "String",
  "@type": "String",
  "externalId": "String",
  "name": "String",
  "givenName": "String",
  "middleName": "String",
  "familyName": "String",
  "gender": "String",
  "nationality": "String",
  "title": "String",
  "status": "String",
  "contactMedium": [Array],
  "externalReference": [Array],
  "partyCharacteristic": [Array],
  "relatedParty": [Array],
  "warning": [Array]
}
```

</td></tr><tr><td>

@type

</td><td>

Type of the individual record.Possible values:

-   `Consumer`
-   `Contact`

Data type: String

</td></tr><tr><td>

contactMedium

</td><td>

List of ways to contact the individual, as sent in the request. Address entries include the **locationId** of the linked location.Data type: Array of Objects

```
"contactMedium": [
 {
  "@type": "String",
  "city": "String",
  "contactType": "String",
  "country": "String",
  "emailAddress": "String",
  "locationId": "String",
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

-   `BusinessPhoneContactMedium`: Business phone number.
-   `EmailContactMedium`: Email address.
-   `FaxContactMedium`: Fax number.
-   `GeographicalAddressContactMedium`: Physical address.
-   `HomePhoneContactMedium`: Home phone number.
-   `MobilePhoneContactMedium`: Mobile phone number.

Data type: String

</td></tr><tr><td>

contactMedium.city

</td><td>

City of the address.Data type: String

</td></tr><tr><td>

contactMedium.contactType

</td><td>

Type of contact channel. Replaces the v1 **mediumType** parameter.Possible values:

-   `businessPhone`: Business phone number.
-   `email`: Email address.
-   `faxPhone`: Fax number.
-   `homePhone`: Home phone number.
-   `mobilePhone`: Mobile phone number.
-   `postalAddress`: Physical address.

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

contactMedium.locationId

</td><td>

Sys\_id of the location record linked to the address.Table: Location \[cmn\_location\]

Data type: String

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

Identifier of the record in your source system or third-party application. Returned only when the record has an external ID.Data type: String

</td></tr><tr><td>

externalReference

</td><td>

List of identifiers of the individual in external systems, as sent in the request.Data type: Array of Objects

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

familyName

</td><td>

Last name of the individual.Data type: String

</td></tr><tr><td>

gender

</td><td>

Gender of the individual. Must match a choice value on the record. For a Contact created without a gender, the value is set to `Not Specified`.Data type: String

</td></tr><tr><td>

givenName

</td><td>

First name of the individual.Data type: String

</td></tr><tr><td>

href

</td><td>

Link to the Consumer or Contact record.Data type: String

</td></tr><tr><td>

id

</td><td>

Sys\_id of the Consumer or Contact record. Always the sys\_id, even when the record has an external ID.Table: Consumer \[csm\_consumer\] or Contact \[customer\_contact\]

Data type: String

</td></tr><tr><td>

middleName

</td><td>

Middle name of the individual.Data type: String

</td></tr><tr><td>

name

</td><td>

User name of the individual. For a Contact, the user name must be unique.Data type: String

</td></tr><tr><td>

nationality

</td><td>

Nationality of the individual.Data type: String

</td></tr><tr><td>

partyCharacteristic

</td><td>

List of characteristics of the individual, such as notification and date format preferences.Data type: Array of Objects

```
"partyCharacteristic": [
 {
  "@type": "String",
  "name": "String",
  "value": "String or Boolean",
  "valueType": "String"
 }
]
```

</td></tr><tr><td>

partyCharacteristic.@type

</td><td>

Subclass type of the characteristic.Possible values:

-   `BooleanCharacteristic`
-   `StringCharacteristic`

Data type: String

</td></tr><tr><td>

partyCharacteristic.name

</td><td>

Name of the characteristic.Possible values for a Consumer:

-   `dateFormat`
-   `notes`
-   `notification`
-   `preferredLanguage`
-   `timeFormat`
-   `timeZone`
-   `user`

Possible values for a Contact:

-   `dateFormat`
-   `eduStatus`
-   `notification`
-   `preferredLanguage`
-   `source`
-   `timeFormat`
-   `timeZone`
-   `vip`
-   `webServiceAccessOnly`

Data type: String

</td></tr><tr><td>

partyCharacteristic.value

</td><td>

Value of the characteristic. Choice characteristics, such as `dateFormat` and `timeZone`, take the display value. An invalid choice value returns a warning.Data type: String, or Boolean for `vip` and `webServiceAccessOnly`

</td></tr><tr><td>

partyCharacteristic.valueType

</td><td>

Data type of the characteristic's value.Possible values:

-   `boolean`
-   `string`

Data type: String

</td></tr><tr><td>

relatedParty

</td><td>

List of parties related to the individual. A Consumer returns its linked user. A Contact returns its account.Data type: Array of Objects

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

Type of the related party.Possible values:

-   `Account`: Account of a Contact.
-   `User`: User linked to a Consumer.

Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole

</td><td>

Details about the related party.Data type: Object

```
"partyOrPartyRole": {
  "@type": "String",
  "id": "String",
  "name": "String"
}
```

</td></tr><tr><td>

relatedParty.partyOrPartyRole.@type

</td><td>

Type of the related party record.Possible values:

-   `Individual`: Related party is a user.
-   `Organization`: Related party is an account.

Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.id

</td><td>

Sys\_id of the related record. For a Contact's account, requests also accept the account's external\_id, and the response returns the sys\_id.Table: Depends on the role:

-   Account: Account \[customer\_account\]
-   User: User \[sys\_user\]

Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.name

</td><td>

Display name of the related party.Data type: String

</td></tr><tr><td>

relatedParty.role

</td><td>

Role that the related party plays for the individual.Possible values:

-   `Account`: Account of a Contact.
-   `User`: User linked to a Consumer.

Data type: String

</td></tr><tr><td>

status

</td><td>

Status of the individual record.Possible values:

-   `active`: Record is active.
-   `inactive`: Record is inactive.

Data type: String

</td></tr><tr><td>

title

</td><td>

Prefix or title of the individual. For example, `Mr`, `Ms`, or `Dr`.Data type: String

</td></tr><tr><td>

warning

</td><td>

List of warning messages about parts of the request that couldn't be processed. The request still succeeds, but the record is created or updated without the invalid values. Returned only when a warning occurs.Data type: Array of Strings

</td></tr></tbody>
</table>## cURL request

The following example updates the Consumer record with sys\_id a1b2c3d4e5f6478990abcdef12345678 without replacing the entire resource.

```
curl "http://instance.service-now.com/api/sn_tmf_api/v2/party/individual/a1b2c3d4e5f6478990abcdef12345678" \
  --request PATCH \
  --header "Accept: application/json" \
  --header "Content-Type: application/json" \
  --user 'user:password' \
  --data '{
  "@type": "Consumer",
  "givenName": "John",
  "middleName": "A.",
  "familyName": "Doe",
  "title": "Dr.",
  "gender": "Male",
  "nationality": "American",
  "status": "Active",
  "contactMedium": [
    {
      "preferred": true,
      "contactType": "email",
      "@type": "EmailContactMedium",
      "emailAddress": "john.doe@example.com"
    },
    {
      "preferred": false,
      "contactType": "mobilePhone",
      "@type": "MobilePhoneContactMedium",
      "phoneNumber": "+1-202-555-0111"
    },
    {
      "preferred": false,
      "contactType": "homePhone",
      "@type": "HomePhoneContactMedium",
      "phoneNumber": "+1-202-555-0112"
    },
    {
      "preferred": false,
      "contactType": "businessPhone",
      "@type": "BusinessPhoneContactMedium",
      "phoneNumber": "+1-202-555-0113"
    },
    {
      "preferred": false,
      "contactType": "faxPhone",
      "@type": "FaxContactMedium",
      "phoneNumber": "+1-202-555-0114"
    },
    {
      "preferred": false,
      "contactType": "postalAddress",
      "@type": "GeographicalAddressContactMedium",
      "street1": "240 Headquarters Plaza",
      "street2": "East Tower - 10th Floor",
      "city": "Morristown",
      "country": "US",
      "postCode": "07960",
      "stateOrProvince": "NJ"
    }
  ],
  "partyCharacteristic": [
    {
      "name": "notification",
      "value": "Disable",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "notes",
      "value": "Updated mailing address.",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "dateFormat",
      "value": "yyyy-mm-dd",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "timeFormat",
      "value": "hh:mm:ss (24 hour)",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "timeZone",
      "value": "US/Eastern",
      "valueType": "string",
      "@type": "StringCharacteristic"
    }
  ]
}'
```

Response body.

```
{
  "id": "a1b2c3d4e5f6478990abcdef12345678",
  "href": "http://instance.service-now.com/api/sn_tmf_api/v2/party/individual/a1b2c3d4e5f6478990abcdef12345678",
  "@type": "Consumer",
  "givenName": "John",
  "middleName": "A.",
  "familyName": "Doe",
  "title": "Dr.",
  "gender": "Male",
  "nationality": "American",
  "status": "Active",
  "contactMedium": [
    {
      "preferred": true,
      "contactType": "email",
      "@type": "EmailContactMedium",
      "emailAddress": "john.doe@example.com"
    },
    {
      "preferred": false,
      "contactType": "mobilePhone",
      "@type": "MobilePhoneContactMedium",
      "phoneNumber": "+1-202-555-0111"
    },
    {
      "preferred": false,
      "contactType": "homePhone",
      "@type": "HomePhoneContactMedium",
      "phoneNumber": "+1-202-555-0112"
    },
    {
      "preferred": false,
      "contactType": "businessPhone",
      "@type": "BusinessPhoneContactMedium",
      "phoneNumber": "+1-202-555-0113"
    },
    {
      "preferred": false,
      "contactType": "faxPhone",
      "@type": "FaxContactMedium",
      "phoneNumber": "+1-202-555-0114"
    },
    {
      "preferred": false,
      "contactType": "postalAddress",
      "@type": "GeographicalAddressContactMedium",
      "locationId": "25ab9e240a0a0bb3009eb9ef8dd0a2c0",
      "street1": "240 Headquarters Plaza",
      "street2": "East Tower - 10th Floor",
      "city": "Morristown",
      "country": "US",
      "postCode": "07960",
      "stateOrProvince": "NJ"
    }
  ],
  "partyCharacteristic": [
    {
      "name": "notification",
      "value": "Disable",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "notes",
      "value": "Updated mailing address.",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "dateFormat",
      "value": "yyyy-mm-dd",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "timeFormat",
      "value": "hh:mm:ss (24 hour)",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "timeZone",
      "value": "US/Eastern",
      "valueType": "string",
      "@type": "StringCharacteristic"
    }
  ]
}
```

**Parent Topic:**[Party Management Open API v2](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/tmf-party-mgmt-API-v2.md)

