---
title: Bulk edit risk modification restrictions
description: Risk modification in the Bulk Edit dialog is restricted in specific scenarios based on the vulnerabilities mapped to the selected items and the vulnerability configuration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/bulk-edit-risk-restrictions.html
release: brazil
topic_type: reference
last_updated: "2026-09-30"
reading_time_minutes: 1
keywords: [bulk edit, risk modification, restrictions, Security Exposure Management]
breadcrumb: [Using bulk edit, Bulk edit in the Security Exposure Management Workspace, Use, Unified Security Exposure Management, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Bulk edit risk modification restrictions

Risk modification in the Bulk Edit dialog is restricted in specific scenarios based on the vulnerabilities mapped to the selected items and the vulnerability configuration.

## Selection and configuration restrictions

|Restriction|Behavior|Resolution|
|-----------|--------|----------|
|Risk modification inactive on the vulnerability|The **Risk rating** field does not appear in the Bulk Edit dialog.|**Enable risk change** on the vulnerability record before requesting a risk change for its associated items.|

## Application support

Bulk edit risk modification is supported in the host vulnerability and CVE-based vulnerable items applications. It is not supported in the Configuration Compliance application.

