---
title: Party Management v1 – PATCH/api/sn\_tmf\_api/v1/party/individual/\{id\}
description: Updates an existing individual party record in the Consumer \[csm\_consumer\] or Contact \[customer\_contact\] table without replacing the entire resource.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/api-reference/rest-apis/partymgmt-PATCH-id-v1.html
release: australia
product: REST APIs
classification: rest-apis
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 10
breadcrumb: [Party Management Open API v1, Party Management Open API, REST API reference, API reference, API implementation and reference]
---

# Party Management v1 – PATCH/api/sn\_tmf\_api/v1/party/individual/\{id\}

Updates an existing individual party record in the Consumer \[csm\_consumer\] or Contact \[customer\_contact\] table without replacing the entire resource.

## URL format

Versioned URL: `/api/sn_tmf_api/v1/party/individual`

Default URL: `/api/sn_tmf_api/v1/party/individual`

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

Sys\_id of the consumer or contact.Tables: Consumer \[csm\_consumer\] or Contact \[customer\_contact\]

Data type: String

</td></tr></tbody>
</table>|Name|Description|
|----|-----------|
|None| |

<table id="partymgmt-PATCH-id-request-table" class="rest_api_request_body"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

\{Request object\}

</td><td>

Request object structure for the v1 request. Include only the fields to update.```
{
  "@type": "String",
  "name": "String",
  "givenName": "String",
  "middleName": "String",
  "familyName": "String",
  "gender": "String",
  "nationality": "String",
  "title": "String",
  "status": "String",
  "partyOrPartyRole": {Object},
  "contactMedium": [Array],
  "partyCharacteristic": [Array],
  "relatedParty": [Array]
}
```

</td></tr><tr><td>

@type

</td><td>

Type of the individual record.Possible values:

-   `Consumer`: Consumer record.
-   `Contact`: Contact record.

Data type: String

</td></tr><tr><td>

contactMedium

</td><td>

List of means for contacting the individual.Data type: Array of Objects

```
"contactMedium": [
 {
  "@type": "String",
  "city": "String",
  "country": "String",
  "emailAddress": "String",
  "mediumType": "String",
  "phoneNumber": "String",
  "postCode": "String",
  "preferred": "Boolean",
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

familyName

</td><td>

Last name of the individual.Data type: String

</td></tr><tr><td>

gender

</td><td>

Gender of the individual.Data type: String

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

User name of the individual.Data type: String

</td></tr><tr><td>

nationality

</td><td>

Nationality of the individual.Data type: String

</td></tr><tr><td>

partyCharacteristic

</td><td>

List of characteristics associated with the individual.Data type: Array of Objects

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
-   `StringCharacteristic`

Data type: String

</td></tr><tr><td>

partyCharacteristic.name

</td><td>

Name of the characteristic. For example, `notes`, `dateFormat`, `timeZone`, `vip`, or `notification`.Data type: String

</td></tr><tr><td>

partyCharacteristic.value

</td><td>

Value of the characteristic.Data type: Depends on **valueType**. For example, String or Boolean.

</td></tr><tr><td>

partyCharacteristic.valueType

</td><td>

Data type of the characteristic's value. For example, `string` or `boolean`.Data type: String

</td></tr><tr><td>

partyOrPartyRole

</td><td>

Party type and role of the individual record. In POST requests, determines whether the request creates a Consumer or Contact record.Data type: Object

```
"partyOrPartyRole": {
  "@type": "String",
  "role": "String"
}
```

</td></tr><tr><td>

partyOrPartyRole.@type

</td><td>

Type of party.Possible values:

-   `Consumer`
-   `Contact`

Data type: String

</td></tr><tr><td>

partyOrPartyRole.role

</td><td>

Role of the individual.Possible values:

-   `Consumer`: Consumer record.
-   `Contact`: Contact record.

Data type: String

</td></tr><tr><td>

relatedParty

</td><td>

List of parties related to the individual.Data type: Array of Objects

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

Details about the related party.Data type: Object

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

Type of the related party.Possible values:

-   `Individual`: Related party is a user.
-   `Organization`: Related party is a company or department.

Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.id

</td><td>

Sys\_id of the related party record.Table: Depends on the related party role:

-   Company: Company \[core\_company\]
-   Department: Department \[cmn\_department\]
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

-   `Company`: Company associated with the individual.
-   `Department`: Department associated with the individual.
-   `User`: User associated with the consumer.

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

<table id="partymgmt-PATCH-id-response-table"><thead><tr><th>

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
  "givenName": "String",
  "middleName": "String",
  "familyName": "String",
  "gender": "String",
  "nationality": "String",
  "title": "String",
  "status": "String",
  "partyOrPartyRole": {Object},
  "contactMedium": [Array],
  "partyCharacteristic": [Array],
  "relatedParty": [Array]
}
```

</td></tr><tr><td>

@type

</td><td>

Type of the individual record.Possible values:

-   `Consumer`: Consumer record.
-   `Contact`: Contact record.

Data type: String

</td></tr><tr><td>

contactMedium

</td><td>

List of means for contacting the individual.Data type: Array of Objects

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

familyName

</td><td>

Last name of the individual.Data type: String

</td></tr><tr><td>

gender

</td><td>

Gender of the individual.Data type: String

</td></tr><tr><td>

givenName

</td><td>

First name of the individual.Data type: String

</td></tr><tr><td>

href

</td><td>

Relative link to the Consumer or Contact record.Data type: String

</td></tr><tr><td>

id

</td><td>

Sys\_id of the Consumer or Contact record.Table: Consumer \[csm\_consumer\] or Contact \[customer\_contact\]

Data type: String

</td></tr><tr><td>

middleName

</td><td>

Middle name of the individual.Data type: String

</td></tr><tr><td>

name

</td><td>

User name of the individual.Data type: String

</td></tr><tr><td>

nationality

</td><td>

Nationality of the individual.Data type: String

</td></tr><tr><td>

partyCharacteristic

</td><td>

List of characteristics associated with the individual.Data type: Array of Objects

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
-   `StringCharacteristic`

Data type: String

</td></tr><tr><td>

partyCharacteristic.name

</td><td>

Name of the characteristic. For example, `notes`, `dateFormat`, `timeZone`, `vip`, or `notification`.Data type: String

</td></tr><tr><td>

partyCharacteristic.value

</td><td>

Value of the characteristic.Data type: Depends on **valueType**. For example, String or Boolean.

</td></tr><tr><td>

partyCharacteristic.valueType

</td><td>

Data type of the characteristic's value. For example, `string` or `boolean`.Data type: String

</td></tr><tr><td>

partyOrPartyRole

</td><td>

Party type and role of the individual record. In POST requests, determines whether the request creates a Consumer or Contact record.Data type: Object

```
"partyOrPartyRole": {
  "@type": "String",
  "role": "String"
}
```

</td></tr><tr><td>

partyOrPartyRole.@type

</td><td>

Type of party.Possible values:

-   `Consumer`
-   `Contact`

Data type: String

</td></tr><tr><td>

partyOrPartyRole.role

</td><td>

Role of the individual.Possible values:

-   `Consumer`: Consumer record.
-   `Contact`: Contact record.

Data type: String

</td></tr><tr><td>

relatedParty

</td><td>

List of parties related to the individual.Data type: Array of Objects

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

Details about the related party.Data type: Object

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

Type of the related party.Possible values:

-   `Individual`: Related party is a user.
-   `Organization`: Related party is a company or department.

Data type: String

</td></tr><tr><td>

relatedParty.partyOrPartyRole.id

</td><td>

Sys\_id of the related party record.Table: Depends on the related party role:

-   Company: Company \[core\_company\]
-   Department: Department \[cmn\_department\]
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

-   `Company`: Company associated with the individual.
-   `Department`: Department associated with the individual.
-   `User`: User associated with the consumer.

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

The following example updates the Consumer record with sys\_id a1b2c3d4e5f6478990abcdef12345678 without replacing the entire resource.

```
curl "http://instance.service-now.com/api/sn_tmf_api/v1/party/individual/a1b2c3d4e5f6478990abcdef12345678" \
  --request PATCH \
  --header "Accept: application/json" \
  --header "Content-Type: application/json" \
  --user 'user:password' \
  --data '{
  "@type": "Consumer",
  "name": "John.Doe",
  "givenName": "John",
  "middleName": "A.",
  "familyName": "Doe",
  "gender": "male",
  "nationality": "American",
  "title": "Mr",
  "status": "active",
  "partyOrPartyRole": {
    "@type": "Consumer",
    "role": "Consumer"
  },
  "contactMedium": [
    {
      "preferred": true,
      "mediumType": "email",
      "emailAddress": "john.doe@example.com",
      "@type": "EmailContactMedium"
    },
    {
      "preferred": false,
      "mediumType": "businessPhone",
      "phoneNumber": "+1-202-555-0188",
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
      "@type": "GeographicAddressContactMedium",
      "city": "Morristown",
      "country": "USA",
      "postCode": "07960",
      "stateOrProvince": "New Jersey",
      "street1": "240 Headquarters Plaza",
      "street2": "East Tower - 10th Floor"
    }
  ],
  "partyCharacteristic": [
    {
      "name": "notification",
      "value": "enable",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "dateFormat",
      "value": "MM/DD/YYYY",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "timeFormat",
      "value": "12-hour",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "timeZone",
      "value": "EST",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "vip",
      "value": true,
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
      "value": "Third-party system",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "eduStatus",
      "value": "Graduated",
      "valueType": "string",
      "@type": "StringCharacteristic"
    }
  ],
  "relatedParty": [
    {
      "role": "Company",
      "partyOrPartyRole": {
        "id": "86c1f3193790200044e0bfc8bcbe5d95",
        "name": "Acme Corporation",
        "@type": "Organization"
      }
    },
    {
      "role": "Department",
      "partyOrPartyRole": {
        "id": "c3fdd27a7b9822105e0d5494548cb6b0",
        "name": "Sales",
        "@type": "Organization"
      }
    }
  ]
}'
```

Response body.

```
{
  "id": "a1b2c3d4e5f6478990abcdef12345678",
  "href": "api/sn_tmf_api/party/individual/a1b2c3d4e5f6478990abcdef12345678",
  "@type": "Consumer",
  "name": "John.Doe",
  "givenName": "John",
  "middleName": "A.",
  "familyName": "Doe",
  "gender": "male",
  "nationality": "American",
  "title": "Mr",
  "status": "active",
  "partyOrPartyRole": {
    "@type": "Consumer",
    "role": "Consumer"
  },
  "contactMedium": [
    {
      "preferred": true,
      "mediumType": "email",
      "emailAddress": "john.doe@example.com",
      "@type": "EmailContactMedium"
    },
    {
      "preferred": false,
      "mediumType": "businessPhone",
      "phoneNumber": "+1-202-555-0188",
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
      "@type": "GeographicAddressContactMedium",
      "locationId": "25ab9e240a0a0bb3009eb9ef8dd0a2c0",
      "city": "Morristown",
      "country": "USA",
      "postCode": "07960",
      "stateOrProvince": "New Jersey",
      "street1": "240 Headquarters Plaza",
      "street2": "East Tower - 10th Floor"
    }
  ],
  "partyCharacteristic": [
    {
      "name": "notification",
      "value": "enable",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "dateFormat",
      "value": "MM/DD/YYYY",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "timeFormat",
      "value": "12-hour",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "timeZone",
      "value": "EST",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "vip",
      "value": true,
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
      "value": "Third-party system",
      "valueType": "string",
      "@type": "StringCharacteristic"
    },
    {
      "name": "eduStatus",
      "value": "Graduated",
      "valueType": "string",
      "@type": "StringCharacteristic"
    }
  ],
  "relatedParty": [
    {
      "role": "Company",
      "partyOrPartyRole": {
        "id": "86c1f3193790200044e0bfc8bcbe5d95",
        "name": "Acme Corporation",
        "@type": "Organization"
      }
    },
    {
      "role": "Department",
      "partyOrPartyRole": {
        "id": "c3fdd27a7b9822105e0d5494548cb6b0",
        "name": "Sales",
        "@type": "Organization"
      }
    }
  ]
}
```

**Parent Topic:**[Party Management Open API v1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/rest-apis/tmf-party-mgmt-API-v1.md)

