---
title: Configure the JWT signing key for MS Teams
description: Create a JSON Web Token \(JWT\) signing key to assign to your Java Key Store certificate.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/configure-the-jwt-signing-key-for-ms-teams.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Use certificate for authentication, Establish Microsoft Teams Graph connection on ServiceNow AI Platform, Integrate, Major Security Incident Management, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Configure the JWT signing key for MS Teams

Create a JSON Web Token \(JWT\) signing key to assign to your Java Key Store certificate.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **System OAuth** &gt; **JWT Keys**.

2.  Open the record **Microsoft Teams Connector JWT**.

3.  Enter the password that is used to encrypt private key to generate the .PFX file and .CER file in **Signing Key Password**.

4.  Select **Update**.


**Parent Topic:**[Use certificate for authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/using-certificates-for-authentication.md)

