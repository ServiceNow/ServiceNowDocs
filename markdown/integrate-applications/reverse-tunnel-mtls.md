---
title: Reverse Tunnel mTLS authentication
description: Reverse Tunnel uses mutual TLS \(mTLS\) to authenticate private relays before any data is exchanged. Both the gateway and the relay verify each other's identity using X.509 certificates issued by the ServiceNow iPKI service.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/reverse-tunnel-mtls.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [mTLS, mutual TLS, gateway authentication, Reverse Tunnel, iPKI]
breadcrumb: [Explore, Reverse Tunnel, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Reverse Tunnel mTLS authentication

Reverse Tunnel uses mutual TLS \(mTLS\) to authenticate private relays before any data is exchanged. Both the gateway and the relay verify each other's identity using X.509 certificates issued by the ServiceNow iPKI service.

## Why mTLS is required

Only relays that present a valid iPKI-issued certificate can register with the gateway, which helps prevent unauthorized data access.

## Certificate issuance

When a private relay starts up for the first time, a certificate signing request \(CSR\) is generated and submitted to the instance. The instance processes the request and returns a signed certificate. The certificate is stored locally and used to authenticate with the gateway on every subsequent connection.

ServiceNow iPKI issues and renews relay certificates automatically; you don't manage them.

Certificate expiration is checked on startup and daily. If the certificate expires within 30 days or has been revoked, a new CSR is generated and submitted to the instance. The connection is re-established using the renewed certificate.

## Certificate revocation

Revoke a relay certificate when the relay host is compromised, or when you retire a relay and want its certificate to stop working before it expires. By default, a relay certificate is valid for 365 days.

Users with the sn\_zc\_tunnel.relay\_manager role can revoke a relay certificate. Revoke the certificate through the platform's iPKI certificate revocation. The Reverse Tunnel app doesn't have its own revoke action.

The relay checks the instance certificate revocation list \(CRL\) daily. If its certificate is revoked, the relay generates a new CSR and requests a replacement certificate by using its service account.

**Warning:** Revoking the certificate alone doesn't block a compromised relay. To block it, also deactivate the relay's service account or remove the sn\_zc\_tunnel.relay\_user role from that account. If the relay host stays in use, also change the service account password and update the **glide.relayUserPassword** setting in `config.yaml`.

