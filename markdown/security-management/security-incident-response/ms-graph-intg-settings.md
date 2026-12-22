---
title: Microsoft Graph Security API integration configuration settings
description: Use this option to modify the Microsoft Graph Security API ingestion integration default system properties.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/ms-graph-intg-settings.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 1
keywords: [Microsoft Graph Security API, configuration, security incident response]
breadcrumb: [Microsoft Graph Security API alert ingestion integration, Security Incident Response integrations, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Microsoft Graph Security API integration configuration settings

Use this option to modify the Microsoft Graph Security API ingestion integration default system properties.

## Before you begin

Role required: sn\_si.admin

## About this task

Modify the default configuration properties to limit the number of security incidents that can be created during a 24 hour period or the number of alerts that can be aggregated in one security incident.

To modify the system properties, log in as a user with the `sn_si.admin` role and navigate to **Microsoft Graph Security API Integration** &gt; **Microsoft Graph Security API Integration Settings**.

The default configuration settings are displayed. You can modify these settings if required.

\[Omitted image "ms-graph-intg-settings.png"\] Alt text: Microsoft Graph Security API: Integration Settings

Any modified integration settings will be applied during the next polling interval as defined in the profile.

