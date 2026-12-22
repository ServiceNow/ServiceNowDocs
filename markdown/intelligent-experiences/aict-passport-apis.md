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

The verifying system, such as a gateway, needs a ServiceNow account with the `ai_passport_verifier` role to call the APIs that require authentication.

|API|Method and path|What it does|Authentication|
|---|---------------|------------|--------------|
|Get Passport By Binding|`GET /api/sn_ai_passport/runtime`|Returns the signed passport for the agent that the gateway authenticated.|`ai_passport_verifier` role|
|Get Public Keys|`GET /api/sn_ai_passport/jwks`|Returns the public keys that verify the passport's signature.|None|
|Get Revocation Status|`GET /api/sn_ai_passport/runtime/revocation`|Returns whether the agent is revoked and whether the issuer still accepts this version of the passport.|`ai_passport_verifier` role|

For an example of how a gateway uses these APIs together, see [How AI Passport works: an end-to-end example](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-passport-end-to-end.md).

Get Passport By Binding takes the `authority` and `identifier` that the gateway got when it authenticated the agent. Get Revocation Status takes the `subject` of the passport. The APIs are available only while `sn_ai_passport.enabled` is true. See [AI Passport properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-passport-properties.md).

**Parent Topic:**[AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-agent-passport.md)

**Related topics**  


[How AI Passport works: an end-to-end example](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-passport-end-to-end.md)

[AI Passport properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-passport-properties.md)

