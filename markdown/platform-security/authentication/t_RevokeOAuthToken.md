---
title: Revoke an OAuth token
description: You might want to revoke an OAuth access or refresh token for security reasons.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-security/authentication/t\_RevokeOAuthToken.html
release: australia
product: Authentication
classification: authentication
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Manage OAuth tokens, OAuth Inbound, OAuth authentication, Authentication, Access Management]
---

# Revoke an OAuth token

You might want to revoke an OAuth access or refresh token for security reasons.

## Before you begin

Role required: oauth\_admin

## About this task

Revoking the token pertains to the situation where your instance acts as the OAuth resource server. You can revoke the token through a URL.

## Procedure

-   Access your instance using `oauth_revoke_token.do` and append the access or refresh token.

    For example: `https://[Your_ServiceNow_Instance]:[port]/oauth_revoke_token.do?token=[access or refresh token]` without the brackets `[ ]`.


## Result

This endpoint access does not require authentication. The token in this request is marked as expired.

## Opaque token

An opaque token is a random string with no readable content. The instance checks it on the server to decide whether it's valid.

```
https://[Your_ServiceNow_Instance]:[port]/oauth_revoke_token.do?token=Xk3p9Qw2vLr7sTf1bN8cZ4mHy0RaEu6Vd
```

`Xk3p9Qw2vLr7sTf1bN8cZ4mHy0RaEu6Vd` is a placeholder. Use your own token. If it contains characters that aren't URL-safe, URL-encode it first.

## JWT \(JSON Web Token\)

A JWT has three parts separated by dots: a header, a payload, and a signature. Each part is Base64URL-encoded. JWTs contain only URL-safe characters, so you don't need to encode them. Paste the full token, including all three parts.

```
https://[Your_ServiceNow_Instance]:[port]/oauth_revoke_token.do?token=eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJqc21pdGgifQ.<signature>
```

The values above are shortened placeholders. A real JWT is much longer.

