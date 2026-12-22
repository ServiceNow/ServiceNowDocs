---
title: Disable automated alarm closure for LogRhythm
description: Disable the automated alarm closure capability if you no longer want to view the security incident closure information on the LogRhythm Web Console. Once deactivated, the ServiceNow AI Platform no longer closes alarms within the LogRhythm Web Console. This process is optional.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/disable-auto-alarm-logrhythm.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 1
keywords: [LogRhythm, incident updates, event ingestion]
breadcrumb: [Additional configurations for the LogRhythm integration, LogRhythm Overview, Security Incident Response integrations, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Disable automated alarm closure for LogRhythm

Disable the automated alarm closure capability if you no longer want to view the security incident closure information on the LogRhythm Web Console. Once deactivated, the ServiceNow AI Platform no longer closes alarms within the LogRhythm Web Console. This process is optional.

## Before you begin

Role required: sn\_si.admin

## About this task

Once disabled, the status notes and other closure information on the security incident are no longer displayed on the LogRhythm Web Console.

## Procedure

1.  Navigate to **All** &gt; **System definition** &gt; **Business Rules** and select the **Business Rules** module.

2.  If not displayed in the **Business Rules** list, enter **LogRhythm Close Alarm On SI Closure** in the search field and press **Enter**.

    \[Omitted image "lr-bus-list-search.png"\] Alt text: Business rule highlighted in search field.

3.  In the **Name** column, click the **LogRhythm Close Alarm On SI Closure** link to open the record.

4.  In the record that is displayed, clear the **Active** check box.

5.  Click **Update**.

    The automated alarm closure capability is now disabled.


**Parent Topic:**[Additional configurations for the LogRhythm integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/configure-system-and-troubleshooting-properties.md)

