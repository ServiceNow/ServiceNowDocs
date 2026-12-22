---
title: Verify CrowdStrike Falcon Insight profile trigger conditions
description: Test the profile and verify that the trigger condition filters that you have configured work as expected.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/verify-integration-configuration.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 1
keywords: [CrowdStrike Falcon Insight, integration verification, manual trigger]
breadcrumb: [CrowdStrike Falcon Insight integration, Security Incident Response integrations, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Verify CrowdStrike Falcon Insight profile trigger conditions

Test the profile and verify that the trigger condition filters that you have configured work as expected.

## Before you begin

Role required: sn\_si.admin

## About this task

Activate the profile that is based on the configured trigger conditions you specified so that you can view the query results in the ServiceNow AI Platform security incidents.

## Procedure

1.  Navigate to **All** &gt; **Security Incidents** &gt; **Show All Incidents**.

2.  Select **New** to create a security incident.

3.  To create a security incident, fill in the required information and select **Save**.

4.  Review the work notes and activities section to view the profile-initiated and profile-completed tags.\[Omitted image "falcon-insight-test-work-notes.png"\] Alt text: Reviewing work notes for automation activity.

5.  Review the details in the CrowdStrike Falcon Insight Details related lists such as Get File, Host Details, Logged on Users, Running Processes, Running Services, Network Statistics, and so on.


