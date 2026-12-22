---
title: Party Management v2 – GET /api/sn\_tmf\_api/v2/party/individual
description: Retrieves a list of all individual \(party\) records with a relationship to the enterprise. You can filter results by specific fields or IDs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/api-reference/rest-apis/partymgmt-GET-individual-v2.html
release: australia
product: REST APIs
classification: rest-apis
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 9
breadcrumb: [Party Management Open API v2, Party Management Open API, REST API reference, API reference, API implementation and reference]
---

# Party Management v2 – GET /api/sn\_tmf\_api/v2/party/individual

Retrieves a list of all individual \(party\) records with a relationship to the enterprise. You can filter results by specific fields or IDs.

## URL format

Versioned URL: `/api/sn_tmf_api/{version_number}/party/individual`

Default URL: `/api/sn_tmf_api/v2/party/individual`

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
</table><table class="rest_api_query_parameters"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

@type

</td><td>

Filter the list by record type. The value isn't case-sensitive. Replaces the v1 **role** query parameter. A request that includes **role** returns an error.Valid values:

-   `Consumer`: Return only Consumer records.
-   `Contact`: Return only Contact records.

Data type: String

Default: Returns only Consumer records.

</td></tr><tr><td>

fields

</td><td>

List of fields to return in the response. Invalid fields are ignored.Valid fields:

-   `@type`
-   `familyName`
-   `gender`
-   `givenName`
-   `href`
-   `id`
-   `middleName`
-   `name`
-   `nationality`
-   `status`
-   `title`

Data type: String

Default: Returns all fields.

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

Starting index at which to begin retrieving records. Use this value to paginate record retrieval.Data type: Number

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
</table><table class="rest_api_response_headers"><thead><tr><th>

Header

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Content-Range

</td><td>

Range of content returned in a paginated call.For example, if offset=2 and limit=3, the value of the Content-Range header is items 3-5.

</td></tr><tr><td>

Content-Type

</td><td>

Data format of the response body. Only supports application/json.

</td></tr><tr><td>

Link

</td><td>

Contains the following links to navigate through query results:

-   first
-   last
-   next
-   previous

</td></tr><tr><td>

X-Total-Count

</td><td>

For paginated queries, this header specifies the total number of records available on the server.

</td></tr></tbody>
</table>## Status codes

The following status codes apply to this HTTP action. For a list of possible status codes used in the REST API, see [REST API HTTP response codes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-api-explorer/c_RESTAPI.md).

<table><thead><tr><th>

Status code

</th><th>

Description

</th></tr></thead><tbody><tr><td>

200

</td><td>

Request successfully processed. Full resource returned in response \(no pagination\).

</td></tr><tr><td>

206

</td><td>

Partial resource returned in response \(with pagination\).

</td></tr><tr><td>

400

</td><td>

Bad request. Possible reasons:-   Invalid path parameter
-   Invalid URI

</td></tr><tr><td>

404

</td><td>

Record not found. No records matching the query parameters are found in the table.

</td></tr></tbody>
</table>## Response body parameters \(JSON or XML\)

<table id="partymgmt-GET-individual-v2-response-table"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

\{Response object\}

</td><td>

List of Consumer or Contact records. Each record in the array has the following structure. Consumers don't return **name**, and Contacts don't return **nationality**.```
[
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
   "relatedParty": [Array]
 }
]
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

List of ways to contact the individual. Always includes business, home, and mobile phone entries, even when they're empty. Consumers also include a fax entry. A fax number saved on a Contact isn't returned. Email and address entries are included only when the record has them.Data type: Array of Objects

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
  "street2": "String"
 }
]
```

</td></tr><tr><td>

contactMedium.@type

</td><td>

Schema or subclass type of the contact medium.Possible values:

-   `BusinessPhoneContactMedium`: Business phone number.
-   `EmailContactMedium`: Email address.
-   `FaxContactMedium`: Fax number. Consumers only.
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
-   `faxPhone`: Fax number. Consumers only.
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

Flag that indicates whether this is the preferred contact medium. Always `false` in GET responses.Data type: Boolean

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

externalId

</td><td>

Identifier of the record in your source system or third-party application. Returned only when the record has an external ID.Data type: String

</td></tr><tr><td>

externalReference

</td><td>

List of identifiers of the individual in external systems, such as social profiles. Empty if the individual has none.Data type: Array of Objects

```
"externalReference": [
 {
  "@type": "String",
  "externalIdentifierType": "String",
  "id": "String"
 }
]
```

</td></tr><tr><td>

externalReference.@type

</td><td>

Type of the external reference. Value is always `ExternalIdentifier`.Data type: String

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

</td></tr></tbody>
</table>## cURL request

Retrieves a list of all party management records in the instance.

```
curl "http://instance.service-now.com/api/sn_tmf_api/v2/party/individual" \
  --request GET \
  --header "Accept: application/json" \
  --user 'user:password'
```

Response body for a Contact record.

```
[
{
   "id": "a1b2c3d4e5f6478990abcdef12345678",
   "href": "http://instance.service-now.com/api/sn_tmf_api/v2/party/individual/a1b2c3d4e5f6478990abcdef12345678",
   "name": "carlos.star",
   "givenName": "Carlos",
   "middleName": "",
   "familyName": "Star",
   "gender": "",
   "title": "",
   "partyCharacteristic": [
     {
       "name": "notification",
       "value": "Enable",
       "valueType": "string",
       "@type": "StringCharacteristic"
     },
     {
       "name": "preferredLanguage",
       "value": "",
       "valueType": "string",
       "@type": "StringCharacteristic"
     },
     {
       "name": "dateFormat",
       "value": "",
       "valueType": "string",
       "@type": "StringCharacteristic"
     },
     {
       "name": "timeFormat",
       "value": "",
       "valueType": "string",
       "@type": "StringCharacteristic"
     },
     {
       "name": "timeZone",
       "value": "",
       "valueType": "string",
       "@type": "StringCharacteristic"
     },
     {
       "name": "vip",
       "value": false,
       "valueType": "boolean",
       "@type": "BooleanCharacteristic"
     },
     {
       "name": "webServiceAccessOnly",
       "value": false,
       "valueType": "boolean",
       "@type": "BooleanCharacteristic"
     },
     {
       "name": "source",
       "value": "",
       "valueType": "string",
       "@type": "StringCharacteristic"
     },
     {
       "name": "eduStatus",
       "value": "Faculty",
       "valueType": "string",
       "@type": "StringCharacteristic"
     }
   ],
   "contactMedium": [
     {
       "preferred": false,
       "contactType": "email",
       "emailAddress": "carlos.star@example.com",
       "@type": "EmailContactMedium"
     },
     {
       "preferred": false,
       "contactType": "businessPhone",
       "phoneNumber": "",
       "@type": "BusinessPhoneContactMedium"
     },
     {
       "preferred": false,
       "contactType": "homePhone",
       "phoneNumber": "",
       "@type": "HomePhoneContactMedium"
     },
     {
       "preferred": false,
       "contactType": "mobilePhone",
       "phoneNumber": "",
       "@type": "MobilePhoneContactMedium"
     }
   ],
   "externalReference": [],
   "relatedParty": [
     {
       "role": "Account",
       "@type": "Account",
       "partyOrPartyRole": {
         "id": "9e2fd2ee11b43110f877366201dea674",
         "name": "Startech svcs",
         "@type": "Organization"
       }
     }
   ],
   "status": "active",
   "@type": "Contact"
 }
]
```

Response body for a Consumer record.

```
[
{
   "id": "168bfc6953a46210132bddeeff7b129f",
   "href": "http://instance.service-now.com/api/sn_tmf_api/v2/party/individual/168bfc6953a46210132bddeeff7b129f",
   "givenName": "Priya",
   "middleName": "",
   "familyName": "Patel",
   "gender": "",
   "nationality": "",
   "title": "",
   "partyCharacteristic": [
     {
       "name": "notes",
       "value": "",
       "valueType": "string",
       "@type": "StringCharacteristic"
     },
     {
       "name": "user",
       "value": "",
       "valueType": "string",
       "@type": "StringCharacteristic"
     },
     {
       "name": "notification",
       "value": "Enable",
       "valueType": "string",
       "@type": "StringCharacteristic"
     },
     {
       "name": "preferredLanguage",
       "value": "",
       "valueType": "string",
       "@type": "StringCharacteristic"
     },
     {
       "name": "dateFormat",
       "value": "",
       "valueType": "string",
       "@type": "StringCharacteristic"
     },
     {
       "name": "timeFormat",
       "value": "",
       "valueType": "string",
       "@type": "StringCharacteristic"
     },
     {
       "name": "timeZone",
       "value": "",
       "valueType": "string",
       "@type": "StringCharacteristic"
     }
   ],
   "contactMedium": [
     {
       "preferred": false,
       "contactType": "businessPhone",
       "phoneNumber": "",
       "@type": "BusinessPhoneContactMedium"
     },
     {
       "preferred": false,
       "contactType": "homePhone",
       "phoneNumber": "",
       "@type": "HomePhoneContactMedium"
     },
     {
       "preferred": false,
       "contactType": "mobilePhone",
       "phoneNumber": "",
       "@type": "MobilePhoneContactMedium"
     },
     {
       "preferred": false,
       "contactType": "faxPhone",
       "phoneNumber": "",
       "@type": "FaxContactMedium"
     },
     {
       "preferred": false,
       "contactType": "postalAddress",
       "@type": "GeographicalAddressContactMedium",
       "city": "Austin",
       "locationId": "a39bfc6953a46210132bddeeff7b12b7",
       "country": "USA",
       "postCode": "78701",
       "stateOrProvince": "Texas",
       "street1": "500 Congress Ave",
       "street2": ""
     }
   ],
   "externalReference": [],
   "relatedParty": [
     {
       "role": "User",
       "@type": "User",
       "partyOrPartyRole": {
         "id": "",
         "name": "",
         "@type": "Individual"
       }
     }
   ],
   "status": "active",
   "@type": "Consumer"
 }
]
```

**Parent Topic:**[Party Management Open API v2](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/tmf-party-mgmt-API-v2.md)

