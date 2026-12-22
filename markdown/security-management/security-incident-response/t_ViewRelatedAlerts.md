---
title: View related events and alerts in security incidents
description: As a security incident is being worked on, you can view the details of the events. For alerts, you can view and acknowledge these alerts, and create incidents or security incidents from them as needed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/t\_ViewRelatedAlerts.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [View information in a security incident, Managing security incidents and inbound requests, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# View related events and alerts in security incidents

As a security incident is being worked on, you can view the details of the events. For alerts, you can view and acknowledge these alerts, and create incidents or security incidents from them as needed.

## Before you begin

You must activate the Event Management \(com.glideapp.itom.snac\) plugin. This plugin requires a separate subscription.

Role required: si.sn\_agent

## Procedure

1.  Navigate to any security incident list \(for example, **All** &gt; **Security Incident** &gt; **Incidents** &gt; **Unassigned Incidents**\).

2.  If the resources affected by the security incident you are viewing have received alerts or events within the previous 24 hours, one or both of the following related lists appear.

    -   Security Incident CI Alerts
    -   Security Incident CI Events
3.  Select the related list you want to view.

    |Related list|Description|
    |------------|-----------|
    |Security Incident CI Alerts|You can view details for alerts received within the previous 24 hours. You have the option of clicking **Acknowledge** to indicate that you are aware of the alert and it is being handled. Use **Close** to indicate that the alert is not important.|
    |Security Incident CI Events|You can view details for events received within the previous 24 hours.|


