---
title: Advanced Work Assignment for Security Incident Response
description: Advanced Work Assignment \(AWA\) intelligently routes and assigns security incidents to security analysts on the basis of their availability, capacity, and skills.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/awa-for-sir.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Advanced Work Assignment for Security Incident Response

Advanced Work Assignment \(AWA\) intelligently routes and assigns security incidents to security analysts on the basis of their availability, capacity, and skills.

AWA streamlines the assignment process, ensuring that critical incidents are handled by the most appropriate and available analysts. AWA improves overall response times and efficiency in security operations.

The ability to make configuration changes requires the AWA admin role \(awa\_admin\), which isn’t provided by default with SIR Workspace. For more information, see [Components installed with Security Incident Response](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/installed-with-sir.md).

## Key features

-   AWA uses service channels to route requests. Security incidents are placed in queues. You can create multiple queues for different priorities or groups. Routing conditions like priority or state determine which queue an incident enters.
-   AWA admins must configure assignment eligibility by adding groups and rules. Only eligible analysts receive assignment notifications.
-   AWA admins can set how many security incidents a security analyst can handle at once. The default value is 1.
-   AWA analysts can set their availability. Based on the AWA configuration, security analysts can either manually accept or reject incoming security incidents. Else, you can choose to have security incidents be auto-assigned to security analysts.

**Note:**

You can’t use multiple security incident assignment methods simultaneously. For more information, see [Assigning security analysts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/r_AgentAssignment.md).

## Before you use AWA

Choose one assignment method. To use AWA, set incident and task assignment in SIR to Manual. Go to **Security Incident** &gt; **Administration** &gt; **Configuration** and use the Assignment tab.

If you leave assignment on automatic, SIR can assign incidents before AWA routes them. Analysts then don’t receive offers in the Inbox.

-   Analysts need the awa\_agent role. No SIR role includes it, so an admin must assign it.
-   Admins need awa\_admin to configure AWA. Managers need awa\_manager to view waiting work, analyst availability and workload, and rejected offers. These roles apply to all AWA work on the instance.
-   The Security Incident service channel, queue, and assignment rule are in the SIR Workspace application scope. Switch to that scope to edit them.
-   Analysts receive work in the Inbox in SIR Workspace. Analysts who use only the classic UI can’t receive AWA work.
-   The incident activity shows only the final assignment. Rejected and timed-out offers, with reasons, are recorded in the Work Item Rejection list, which users with awa\_manager or awa\_admin can view.

