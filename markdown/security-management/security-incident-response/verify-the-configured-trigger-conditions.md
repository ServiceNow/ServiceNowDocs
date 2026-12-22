---
title: Verify the Trigger Condition Filters
description: Test the profile and verify that the trigger condition filters that you have configured are working as expected.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/verify-the-configured-trigger-conditions.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 1
keywords: [FireEye HX, integration verification, manual trigger]
breadcrumb: [Configure profile, FireEye Endpoint Security integration, Security Incident Response integrations, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Verify the Trigger Condition Filters

Test the profile and verify that the trigger condition filters that you have configured are working as expected.

## Before you begin

Role required: sn\_si.admin or sn\_si.analyst

Once you activate the profile, based on the configured trigger conditions you can view the query results in the ServiceNow AI Platform security incidents.

## Procedure

1.  Navigate to **Security Incidents** &gt; **Show All Incidents**.

2.  Select **New** to create a new security incident.

3.  Provide the filter conditions as given in the capability profile to trigger the respective profile.

    \[Omitted image "fireeye-security-incidents.png"\] Alt text: Security Incident Analysis state

4.  Click **Save**.

    \[Omitted image "fireeye-security-incidents-worknotes.png"\] Alt text: Security Incident work notes

5.  Review the work notes and activities section.

6.  View the profile initiated, profile completed, or profile failed tags.

7.  Click **Show all Related lists**.

8.  Click any related list \(tab\).

    For example, Host Details.

    \[Omitted image "fireeye-related-lists.png"\] Alt text: Host Details tab selected


