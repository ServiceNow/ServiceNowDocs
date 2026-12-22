---
title: Handle security incidents using Advanced Work Assignment
description: Handle security incidents assigned to you in SIR Workspace using Advanced Work Assignment.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/handle-incidents-using-awa.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Use, Security Incident Response Workspace, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Handle security incidents using Advanced Work Assignment

Handle security incidents assigned to you in SIR Workspace using Advanced Work Assignment.

## Before you begin

Role required: sn\_si.analyst and awa\_agent

The sn\_si.analyst role doesn’t include awa\_agent. Ask your admin to assign it to you.

## Procedure

1.  Navigate to **Workspaces** &gt; **Security Incident Response Workspace**.

2.  Select the **Inbox** button.

3.  Indicate your availability status by selecting your presence state in the **Status** field.

    The available presence states are:

    -   Available: You’re available and can accept security incidents. Whether you’ll be assigned incoming incidents is based on the configured service channel, queues and assignment rules.

        **Note:** If auto-assignment has been enabled, security incidents are directly assigned to you.

    -   Away: You aren’t available to accept assignments of incoming incidents.
    -   Offline \(the default\): You’re offline and aren’t available to accept assignments of incoming incidents.
4.  Accept or reject a security incident assignment.

    **Note:** If rejection handling hasn’t been enabled in AWA, the Reject option isn’t available.

    -   Accept the incident by selecting **Accept**.

        The incident is assigned to you.

    -   Reject the incident by selecting **Reject** and select a reason for the rejection.

**Parent Topic:**[Using SIR Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/using-sir-workspace.md)

**Related topics**  


[Using ServiceNow Otto for Security Incident Response \(SIR\) generative AI skills]()

[Using agentic AI workflows]()

[Working with Security Incident Records]()

[Security Incident Playbook]()

[Prerequisites for the Playbooks]()

[Rebuilding existing playbooks in Workflow Studio]()

[Activity Definitions]()

[Sample Playbooks for SIR Workspace]()

[Working with MSI Records]()

[Working with Form UI actions]()

[Security Incident Closure workflow]()

