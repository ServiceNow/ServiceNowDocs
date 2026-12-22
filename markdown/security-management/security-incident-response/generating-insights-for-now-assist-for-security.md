---
title: Exploring correlation insights
description: Generate correlation insights to avoid duplicating your investigation into affected users, configuration items, and observables and resolve the security incident that you're working on quickly. You select the criteria from a security incident that you want to base the correlation insights on.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/generating-insights-for-now-assist-for-security.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Use generative AI skills, Use, Security Incident Response Workspace, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Exploring correlation insights

Generate correlation insights to avoid duplicating your investigation into affected users, configuration items, and observables and resolve the security incident that you're working on quickly. You select the criteria from a security incident that you want to base the correlation insights on.

**Important:** Beginning with the December 2026 release, this generative AI skill is turned OFF by default.

## Generating correlation insights from the Security Incident Response Workspace

Starting with v3.0.0 of ServiceNow Otto for Security Incident Response \(SIR\), generate and view correlation insights and view the results in the Security Incident Response Workspace.

-   Previously, if you selected a configuration item \(CI\) or affected user to base your insights on, the lookup returned the primary affected user or primary CI associated with a security incident. Starting with v3.0.0 the agent asks you which CI or Affected user you would you like to correlate the security incident with from the related lists.
-   You can generate correlation insights from the **Investigation** tab for a security incident in any state in the Security Incident Response Workspace.
-   You can generate insights for multiple items simultaneously for **Associated Observables**, **Configuration items**, and **Affected Users**.
-   Results are displayed in a modeless dialog that you can resize and move.
-   Your time range for the lookup of correlation is 30 days.

    **Note:** After you generate an observable associated with a security incident, the insights are stored for that observable until you regenerate it with a different time range. Your insights for your new time range are displayed.


The correlation insights generation skill must be activated before you can see the **Generate correlation insights** option in the Security Incident Response Workspace. For more information, see [Configuring AI skills and agentic workflows for ServiceNow Otto for Security Incident Response \(SIR\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/configuring-now-assist-for-security-operations.md).

## Generating correlation insights from the ServiceNow Otto panel in the Security Incident Response Workspace and in UI \(UI16\)

The correlation insights generation skill must be activated before you can see the **Generate correlation insights** option in the ServiceNow Otto panel.

If you don't see the panel, you must activate it. For more information, see [Activate the ServiceNow Otto panel standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/activate-now-assist-panel.md).

-   You can generate correlation insights from a security incident record in any state in the Security Incident Response Workspace or in the legacy UI \(UI16\).
-   By default, correlation insights search for matching records from the last 30 days.
-   You can locate and review values for the **Configuration item**, **Affected user**, and **Observables** for correlation insights filters on the **Details** tab in the Security Incident Response Workspace, or on the Configuration Items, Affected Users, and Observables related lists in the legacy UI \(UI16\).
-   Your search criteria and results remain displayed in the panel until you reset the conversation. To reset your conversation, select the **More options** icon \(\[Omitted image "now-assist-reset-icon.png"\] Alt text: More options menu icon.\) in the panel and select **Reset Conversation**.
-   You must have access to the following tables to view these records in the generated correlation insights:
    -   Configuration item \[cmdb\_ci\] table.
    -   Incident \[incident\] table.
    -   Change request \[change\_request\] table.
    -   Problem \[problem\] table.
    -   Vulnerable item \[sn\_vul\_vulnerable\_item\] table.
    -   Associate observable \[sn\_ti\_observable\] table.
-   Your results for correlation insights are based on the tables that you have access to. For example, if you want to view vulnerable items \(VIT\)s in your correlation insights results, you must have the Vulnerability Response application installed and the read access role \(sn\_vul.read\_all\).

For the steps to generate correlation insights, see [Generate correlation insights](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/generate-correlation-insights-now-assist-sir-entry-points.md) and [Generate correlation insights in the ServiceNow Otto panel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/generate-correlation-insights-now-assist-for-security.md).

-   **[Generate correlation insights](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/generate-correlation-insights-now-assist-sir-entry-points.md)**  
Generate and view correlation insights in the Security Incident Response Workspace to help you connect past events to the security incident you're working on.
-   **[Generate correlation insights in the ServiceNow Otto panel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/generate-correlation-insights-now-assist-for-security.md)**  
Generate correlation insights from the ServiceNow Otto panel to help you connect past events to the security incident that you're working on.

**Parent Topic:**[Using ServiceNow Otto for Security Incident Response \(SIR\) generative AI skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/using-now-assist-for-security.md)

