---
title: Activate a Security Incident Response flow
description: Security administrators and flow designers can use the Security Incident Response flows to automate the process of resolving security incidents in the organization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/getting-started-phishing-playbook.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Playbook Resources, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Activate a Security Incident Response flow

Security administrators and flow designers can use the Security Incident Response flows to automate the process of resolving security incidents in the organization.

## Before you begin

Role required: flow\_designer

## About this task

The flows provided with the base system are in an inactive state. Activate these flows before you use them.

## Procedure

1.  [Download and install](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/download-app-first-time.md) the Security Operations Spoke application.

    This Spoke application provides security operations actions that you can use while defining Security Incident Response flows.

2.  Navigate to **Process Automation** &gt; **Flow Designer** and search for the Security Operations Spoke application to view the Security Incident related flows.

    \[Omitted image "cj-sir-flow-phishing.png"\] Alt text: Security Incident Management SpokesNotice that the flows have a published status and are inactive.

3.  For example, if you want to activate the Automated Phishing Playbook flow, select the **Security Incident - Automated Phishing Playbook - Template V1** link to view the flow.

    \[Omitted image "cj-sir-flow-auto.png"\] Alt text: Automated Phishing Playbook Template

    **Note:** You can't edit the flows provided with the base system as they are read-only flows. You can use these flows as they are or make a copy and modify them as required.

4.  Select **Activate** to activate the flow.


## Result

The Automated Phishing Playbook flow is active and ready to use.

