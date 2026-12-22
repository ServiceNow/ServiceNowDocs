---
title: View enrichment data for a security incident
description: You can view enrichment data, such as running processes, running services, and network statistics associated with a security incident.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/show-enrich-data-for-si.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
keywords: [enrichment data, view enrichment data for SIR, running processes and services, network statistics for incident]
breadcrumb: [View information in a security incident, Managing security incidents and inbound requests, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# View enrichment data for a security incident

You can view enrichment data, such as running processes, running services, and network statistics associated with a security incident.

## Before you begin

Role required: sn\_si.basic

## Procedure

1.  If it is not already open, open the security incident for which you want to view enrichment data.

2.  Select the **Show Enrichment Data** related link.

3.  Select any of the related lists to view or add information for the security incident.

    **Note:** Raw data details are stored in an attachment to the enrichment data record. If they exceed the field limit, displayed details are truncated.

    |Tab|Description|
    |---|-----------|
    |Running Processes|Stores the records created by the Security Incident Response **Get Running Processes** workflow.|
    |Running Services|Stores the records created by the Security Incident Response **Get Running Services** workflow.|
    |Network Statistics|Stores the records created by the Security Incident Response **Get Network Statistics** workflow.|
    |Domain Lookups|If the WhoisXML API Integration plugin is activated, stores the records created by a Whois lookup.|
    |Firewall Logs|Stores enrichment data from firewall logs, such as the Palo Alto Networks firewall logs.|
    |Compromised User Info|Stores accounts identified as being compromised through a Have I Been Pwned? lookup.|

    Note: The **Security Enrichment Data** tab shows raw enrichment data from Security Incident Response workflows, such as retrieving network statistics or running processes. This tab can be viewed by clicking the **Show All Related Lists** related link.

4.  Select any of the following related links to further update the security incident:

    -   [Show Affected Items](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/show-affected-items-for-si.md)
    -   [Show Related Items](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/show-related-items-for-si.md)
    -   [Show IoC](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/show-ioc-info-for-si.md)
    -   [Show Response Tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/show-response-tasks-for-si.md)
5.  When you have completed your entries, select **Submit**.


