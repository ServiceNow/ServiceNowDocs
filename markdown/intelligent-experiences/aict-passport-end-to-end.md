---
title: How AI Passport works: an end-to-end example
description: This example follows one AI agent from the moment its passport is issued to the moment a third-party system accepts or rejects its request. It shows what each party does, which APIs the third-party system calls, and what it checks before it trusts the agent.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/aict-passport-end-to-end.html
release: australia
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 8
keywords: [AI Passport, passport verification, end-to-end example]
breadcrumb: [AI Passport, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Enable AI experiences]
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

The agent needs an Active passport, and the gateway needs a ServiceNow account with the `sn_ai_passport.verifier` role. You need to use OAuth to set up the connection. For more information, see [OAuth 2.0 setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/c_OAuthApplications.md).

The gateway calls three APIs:

|API|Method and path|Used in|Authentication|
|---|---------------|-------|--------------|
|Get Passport By Binding|`GET /api/sn_ai_passport/passports/runtime`|Step 2|`sn_ai_passport.verifier` role|
|Get Public Keys|`GET /api/sn_ai_passport/passports/jwks`|Step 3|None|
|Get Revocation Status|`GET /api/sn_ai_passport/passports/runtime/revocation`|Step 5|`sn_ai_passport.verifier` role|

For more information about the APIs, see [AI Passport APIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-passport-apis.md).

## Step by step

1.  **Issue the passport**: In Super Intelligence Control Tower, the AI steward reviews the agent's draft passport. On the agent's asset record, the AI steward selects **Issue passport** for the agent. The passport is Active. It records who the agent is, what it's built to do, what it relies on, and how risky it is.
2.  **Get the signed passport**: The agent submits a reimbursement. The gateway authenticates it, which gives the gateway the agent's authority \(the system its identity comes from\) and identifier. The gateway then calls Get Passport By Binding with both values:

    ```
    GET /api/sn_ai_passport/passports/runtime?identifier=<identifier>[&authority=<authority>]
    ```

    Super Intelligence Control Tower finds the passport bound to that identity, signs it at that moment, and returns it.

3.  **Verify the signature**: The gateway gets the public keys from Get Public Keys. The passport's signature names the key it was signed with, so the gateway uses that key to verify the signature. If verification fails, either the passport was changed or it didn't come from your ServiceNow instance. In both cases, the gateway rejects the request.
4.  **Check the contents**: The gateway confirms that the passport:

    1.  is in a supported format
    2.  comes from ServiceNow's Super Intelligence Control Tower
    3.  is within its validity period
    4.  is bound to the identity the agent signed in with
    The binding check stops one agent from presenting another agent's passport.

5.  **Check revocation**: The gateway calls Get Revocation Status with the passport's subject:

    ```
    GET /api/sn_ai_passport/passports/runtime/revocation?subject=<subject>
    ```

    This revocation URI is also part of the passport JSON reference.

    The response must show that the agent isn't revoked and that the issuer still accepts this version of the passport.

6.  **Accept or reject the request**: If every check passes, the gateway accepts the reimbursement. It can also use the passport's business context, such as the accountable manager, in its own policy decisions. The gateway rejects the request if any check fails. It also rejects the request if it can't complete a check because of an error, a redirect, or a timeout. When the gateway can't tell, the answer is no.

## When the agent is revoked

If the tuition reimbursement agent is compromised, its passport is revoked in Super Intelligence Control Tower. The next time the agent submits a reimbursement, step 5 fails and the gateway rejects it. The gateway rejects every reimbursement the agent sends while it's revoked.

## Sample code

The following Python sample is the core of the gateway's check. Its comments match the steps above. Call `check()` after the gateway authenticates the agent. It returns the passport's business context if every check passes, or `None` if the gateway should reject the request.

The sample assumes a single ServiceNow instance as the trusted issuer and covers the common case only. It leaves out refetching, multiple issuers, caching, and I-JSON character checks. It does reject any response other than 200 and any redirect.

Before you run it, set two values:

-   `INSTANCE`: your instance URL, for example `https://<instance>.service-now.com`, with no trailing slash. The sample uses it as the API base and as the trusted issuer.
-   The `SN_TOKEN` environment variable: an OAuth token for an account with the `sn_ai_passport.verifier` role.

Python code:

-   No caching in the sample. It fetches the JWKS once at import, and fetches the passport and revocation status on every `check()` call.
-   Lifetimes to respect. The passport and the JWKS are each `max-age=3600` \(the passport also has an ETag\). Revocation is `max-age=60`.
-   Revocation lag. Caching revocation longer than 60 seconds delays enforcement of a revoke by that long.

```
# Core of a gateway's AI Passport check, corrected to match the sn_ai_passport implementation.
#
# Single trusted issuer; the presenter has already authenticated as (authority, identifier).
# Covers the common case only: no refetch, no multi-issuer ranking, no caching, no I-JSON character checks.
# Fails closed on any status other than 200 and on redirects.
#
# pip install requests rfc8785 cryptography
#
# Set before running:
# INSTANCE e.g. https://<instance>.service-now.com (no trailing slash; it is also the passports' "issuer")
# SN_TOKEN OAuth bearer token of an account with the sn_ai_passport.verifier role
import base64, json, os, requests, rfc8785
from datetime import datetime, timezone
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import ec, utils

INSTANCE = os.environ["INSTANCE"].rstrip("/")
ISSUER = INSTANCE  # configured, never taken from a passport
API = INSTANCE + "/api/sn_ai_passport/passports"
AUTH = {"Authorization": "Bearer " + os.environ["SN_TOKEN"]}


def b64(s):
    return base64.urlsafe_b64decode(s + "=" * (-len(s) % 4))


def ts(s):
    return datetime.fromisoformat(
        s.replace("Z", "+00:00")
    )  # also parses "Z" before Python 3.11


def need(ok):
    if not ok:
        raise PermissionError


def strict(kv):
    need(len({k for k, _ in kv}) == len(kv))
    return dict(kv)  # no duplicate members


def get(uri, auth=True, **params):  # 200 only, no redirects followed
    resp = requests.get(
        uri,
        params=params,
        headers=AUTH if auth else {},
        timeout=2,
        allow_redirects=False,
    )
    need(resp.status_code == 200)
    return json.loads(resp.text, object_pairs_hook=strict)


# Step 3 (keys): Get Public Keys needs no authentication.
JWKS = get(API + "/jwks", auth=False)


def verify(p):  # Step 3: verify the signature
    [sig] = p.pop("signatures")  # exactly one signature
    hdr = json.loads(b64(sig["protected"]), object_pairs_hook=strict)
    need(hdr["alg"] == "ES256" and "crit" not in hdr)
    need(
        hdr.get("typ", "jose").lower()
        in {
            "ai-passport+jws",
            "application/ai-passport+jws",
            "jose",
            "application/jose",
        }
    )
    k = next(k for k in JWKS["keys"] if k["kid"] == hdr["kid"])
    key = ec.EllipticCurvePublicNumbers(
        int.from_bytes(b64(k["x"]), "big"),
        int.from_bytes(b64(k["y"]), "big"),
        ec.SECP256R1(),
    ).public_key()
    raw, body = b64(sig["signature"]), base64.urlsafe_b64encode(
        rfc8785.dumps(p)
    ).rstrip(b"=")
    key.verify(
        utils.encode_dss_signature(
            int.from_bytes(raw[:32], "big"), int.from_bytes(raw[32:], "big")
        ),
        sig["protected"].encode() + b"." + body,
        ec.ECDSA(hashes.SHA256()),
    )
    return p


def check(identifier, authority=None):
    """Business context for the agent you authenticated as, or None: deny.
    identifier: the agent's ServiceNow or external reference id (required).
    authority: the asset's vendor name (optional); narrows the match and is checked against the binding.
    """
    try:
        # Step 2: Get Passport By Binding returns the signed passport.
        params = {"identifier": identifier}
        if authority:
            params["authority"] = authority
        p = verify(get(API + "/runtime", **params))

        # Step 4: check the contents.
        now = datetime.now(timezone.utc)
        need(p["schema_version"] == "1" and p["issuer"] == ISSUER)
        need(p["subject_type"] in {"agent", "harness", "tool_server", "model_endpoint"})
        need(p.get("issuance_class") in {None, "owned", "proxy"})
        need(
            p.get("parent") is None
            or (p["parent"].get("issuer") == ISSUER and p["parent"].get("subject"))
        )
        need(ts(p["valid_from"]) <= now <= ts(p["valid_to"]))
        need(
            any(
                a["role"] == "manager" and (a.get("principal") or a.get("name"))
                for a in p["business_context"]["accountable"]
            )
        )
        # The binding carries authority as {"name": ...} (the vendor name), not {"id": ...}, and it may be absent.
        need(
            any(
                b.get("identifier") == identifier
                and (
                    authority is None
                    or (b.get("authority") or {}).get("name") == authority
                )
                for b in p["bindings"]
            )
        )

        # Step 5: Get Revocation Status, at the URI the passport carries (the subject is already in it).
        uri = p["status"]["revocation_check"]["uri"]
        need(uri.startswith(ISSUER + "/"))
        r = get(uri)
        need(
            r["revoked"] is False
            and r["revoked_scopes"] == []
            and r["subject"] == p["subject"]
        )
        need(r["min_required_revision"] <= p["revision"])

        return p["business_context"]  # Step 6: accept
    except Exception:
        return None  # Step 6: unable to tell means deny


if __name__ == "__main__":
    import sys

    ctx = check(sys.argv[1], sys.argv[2] if len(sys.argv) > 2 else None)
    print("ACCEPT" if ctx is not None else "DENY")
    if ctx is not None:
        print(json.dumps(ctx.get("accountable"), indent=2))
```

**Parent Topic:**[AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-agent-passport.md)

**Related topics**  


[AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-agent-passport.md)

[AI Passport APIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-passport-apis.md)

[How to revoke an AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-revoke-an-agent-passport.md)

