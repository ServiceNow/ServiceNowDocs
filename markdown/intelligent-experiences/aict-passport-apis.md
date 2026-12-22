---
title: AI Passport APIs
description: A system that verifies an AI agent calls the AI Passport APIs to get the agent's signed passport, the keys that verify it, and its revocation status.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-passport-apis.html
release: brazil
topic_type: reference
last_updated: "2026-12-14"
reading_time_minutes: 1
keywords: [AI Passport, passport API, passport verification]
breadcrumb: [AI Passport, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# AI Passport APIs

A system that verifies an AI agent calls the AI Passport APIs to get the agent's signed passport, the keys that verify it, and its revocation status.

## APIs

The verifying system, such as a gateway, needs a ServiceNow account with the `sn_ai_passport.verifier` role to call the APIs that require authentication.

-   **Identity**

    The agent's ID. In the `alm_ai_system_digital_asset` table, this refers to the External reference ID or ServiceNow reference ID field.

-   **Authority**

    The issuer of the agent.

-   **Subject**

    An opaque ID that the issuer gives you as part of the passport response.


<table id="table_passport_apis"><thead><tr><th>

API

</th><th>

Method and path

</th><th>

What it does

</th><th>

Authentication

</th></tr></thead><tbody><tr><td>

Get Passport By Binding

</td><td>

`GET /api/sn_ai_passport/passports/runtime` Input parameters: Identity, Authority \(optional\)

</td><td>

Returns the signed passport for the agent that the gateway authenticated.

</td><td>

`sn_ai_passport.verifier` role

</td></tr><tr><td>

Get Public Keys

</td><td>

`GET /api/sn_ai_passport/passports/jwks`

</td><td>

Returns the public keys that verify the passport's signature.

</td><td>

None

</td></tr><tr><td>

Get Revocation Status

</td><td>

`GET /api/sn_ai_passport/passports/runtime/revocation` Input parameter: Subject

</td><td>

Returns whether the agent is revoked and whether the issuer still accepts this version of the passport.

</td><td>

`sn_ai_passport.verifier` role

</td></tr></tbody>
</table>Get Passport By Binding takes `identifier` as the mandatory parameter and `authority` as the optional parameter. Get Revocation Status takes the `subject` of the passport. The APIs are available only while `sn_ai_passport.enabled` is true. See [AI Passport properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-passport-properties.md).

**Parent Topic:**[AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-agent-passport.md)

**Related topics**  


[AI Passport properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-passport-properties.md)

