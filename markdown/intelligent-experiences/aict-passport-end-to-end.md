---
title: How AI Passport works: an end-to-end example
description: This example follows one AI agent from the moment its passport is issued to the moment a third-party system accepts or rejects its request. It shows what each party does, which APIs the third-party system calls, and what it checks before it trusts the agent.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-passport-end-to-end.html
release: brazil
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 4
keywords: [AI Passport, passport verification, end-to-end example]
breadcrumb: [AI Passport, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# How AI Passport works: an end-to-end example

This example follows one AI agent from the moment its passport is issued to the moment a third-party system accepts or rejects its request. It shows what each party does, which APIs the third-party system calls, and what it checks before it trusts the agent.

## The scenario

A company uses a tuition reimbursement agent to pay employees back for course fees. The agent sends each reimbursement to a third-party payroll system. Before the payroll system pays anything, its gateway confirms three things: the agent is who it claims to be, its passport is available, signed, and current, and the agent hasn't been revoked.

Three parties take part:

-   Super Intelligence Control Tower issues and signs the tuition reimbursement agent's passport, publishes the public keys that verify it, and answers revocation checks.
-   The tuition reimbursement agent submits the reimbursements.
-   The payroll system's gateway checks the passport before it accepts each one.

The passport doesn't let the agent in by itself. The gateway authenticates the agent the way it authenticates any caller. It then uses the passport to confirm the facts it needs before it accepts the request.

## Before you start

The agent needs an Active passport, and the gateway needs a ServiceNow account with the `ai_passport_verifier` role. The gateway calls three APIs. See [AI Passport APIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-passport-apis.md).

## Step by step

1.  **Issue the passport.** In Super Intelligence Control Tower, the AI steward reviews the agent's draft passport. On the agent's asset record, the AI steward selects **Issue passport** for the agent. The passport is Active. It records who the agent is, what it's built to do, what it relies on, and how risky it is.
2.  **Get the signed passport.** The agent submits a reimbursement. The gateway authenticates it, which gives the gateway the agent's authority \(the system its identity comes from\) and identifier. The gateway then calls Get Passport By Binding with both values:

    ```
    GET /api/sn_ai_passport/runtime?authority=<authority>&identifier=<identifier>
    ```

    Super Intelligence Control Tower finds the passport bound to that identity, signs it at that moment, and returns it.

3.  **Verify the signature.** The gateway gets the public keys from Get Public Keys. The passport's signature names the key it was signed with, so the gateway uses that key to verify the signature. If verification fails, either the passport was changed or it didn't come from your ServiceNow instance. In both cases, the gateway rejects the request.
4.  **Check the contents.** The gateway confirms that the passport:

    1.  is in a supported format
    2.  comes from ServiceNow's Super Intelligence Control Tower
    3.  is within its validity period
    4.  is bound to the identity the agent signed in with
    The binding check stops one agent from presenting another agent's passport.

5.  **Check revocation.** The gateway calls Get Revocation Status with the passport's subject:

    ```
    GET /api/sn_ai_passport/runtime/revocation?subject=<subject>
    ```

    The response must show that the agent isn't revoked and that the issuer still accepts this version of the passport.

6.  **Accept or reject the request.** If every check passes, the gateway accepts the reimbursement. It can also use the passport's business context, such as the accountable manager, in its own policy decisions. The gateway rejects the request if any check fails. It also rejects the request if it can't complete a check because of an error, a redirect, or a timeout. When the gateway can't tell, the answer is no.

## When the agent is revoked

If the tuition reimbursement agent is compromised, its passport is revoked in Super Intelligence Control Tower. The next time the agent submits a reimbursement, step 5 fails and the gateway rejects it. The gateway rejects every reimbursement the agent sends while it's revoked.

## Sample code

A Python sample of the gateway check is in the `ServiceNow/ai-passport` repository at `conformance/examples/gateway_check.py`. Its comments match the steps above. The sample assumes a single ServiceNow instance as the trusted issuer and covers the common case only. It rejects any response other than 200 and any redirect.

**Parent Topic:**[AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-agent-passport.md)

**Related topics**  


[AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-agent-passport.md)

[AI Passport APIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-passport-apis.md)

[How to revoke an AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-revoke-an-agent-passport.md)

