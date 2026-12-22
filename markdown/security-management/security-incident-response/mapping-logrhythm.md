---
title: Mapping
description: After selecting the LogRhythm source that you want to ingest, you need to map individual LogRhythm alarm fields to the ServiceNow AI Platform security incident fields.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/mapping-logrhythm.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: concept
last_updated: "2026-12-04"
reading_time_minutes: 2
keywords: [LogRhythm, field mapping, security incident response]
breadcrumb: [Create an alarm profile, LogRhythm Overview, Security Incident Response integrations, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Mapping

After selecting the LogRhythm source that you want to ingest, you need to map individual LogRhythm alarm fields to the ServiceNow AI Platform security incident fields.

Mapping alarms includes the following tasks:

-   Map LogRhythm alarms. For this task, you list and ingest \(Pull\) sample alarms using the alarm IDs or most recent alarms from the LogRhythm client console.
-   The Sample Alarm fields are categorized into three groups:
    -   Alarm fields: The alarm fields that are available and their corresponding values are displayed.
    -   Event fields: The event fields that are available and their corresponding values are displayed.
    -   DrillDownLog fields: The drilldown log fields that are available and their corresponding values are displayed.
-   Each Alarm ID that you pulled is displayed as a tab. On the Alarm ID tabs, verify that all critical alarm fields from the Alarm Sample Ingestion section on the left of the form are mapped to the SIR Incident Field Mapping section on the right of the form.
-   After you map the alarms to the SIR Incident Field Mapping field, you can see the alarm category also being display in the Input Expression field. For example, `${Alarm: alarmid}$`.
-   You can modify the configuration by adding or removing fields on the security incident. Track overlooked or duplicated fields with the color coding that is provided.
-   You can filter alarms to specify which alarms are ingested into the SIR application. You can either filter the alarms directly or use the alarm categories to drill down your search based on Alarms, Events, or DrillDownLogs.
-   Use the script editor if you want to format values for the Priority and Category fields on the security incident.

The next step is to [Map LogRhythm alarm fields to security incident fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/logrhythm-map-alarms.md).

-   **[Map LogRhythm alarm fields to security incident fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/logrhythm-map-alarms.md)**  
You map individual alarm fields to the security incident fields. The preconfigured mapping can be edited, and color coding provided for the fields helps you monitor alarms you have already mapped. This step helps you visualize how your edits impact the fields on the security incident.

**Parent Topic:**[Creating an alarm profile for LogRhythm](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/create-alarm-profile-logrhythm.md)

**Related topics**  


[Map LogRhythm alarm fields to security incident fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/logrhythm-map-alarms.md)

[Use the script editor to format LogRhythm values](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/add-scripted-values-logrhythm.md)

[Filter alarms for LogRhythm](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/filter-alarms-logrhythm.md)

