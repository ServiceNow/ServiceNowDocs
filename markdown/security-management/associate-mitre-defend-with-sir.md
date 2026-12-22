---
title: Associate MITRE D3FEND techniques with security incidents
description: Associate MITRE D3FEND tactics and techniques with a security incident to record the defensive measures that apply to it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/associate-mitre-defend-with-sir.html
release: brazil
topic_type: task
last_updated: "2026-11-20"
reading_time_minutes: 1
keywords: [MITRE D3FEND, security incidents, defensive techniques]
breadcrumb: [MITRE D3FEND framework, Threat Intelligence, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Associate MITRE D3FEND techniques with security incidents

Associate MITRE D3FEND tactics and techniques with a security incident to record the defensive measures that apply to it.

## Before you begin

Role required: sn\_si.analyst

[Ingest MITRE D3FEND data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/ingest-mitre-defend-data.md) must be complete. The **Associate MITRE DEFEND Technique** related link appears only after the data is ingested.

## Procedure

1.  Navigate to **All** &gt; **Security Incidents** &gt; **Show All Incidents**.

2.  Select the security incident to enrich with MITRE D3FEND information.

3.  Select the **Associate MITRE DEFEND Technique** related link.

    The Associate MITRE DEFEND Technique pane appears.

4.  Select **Source**, and then select **MITRE DEFEND Ingestion**.

5.  Select the **Tactic** and **Techniques**.

    To find a technique, enter its name in the **Techniques** field.

6.  To associate techniques from another tactic, select **Add another tactic**, and then select the tactic and techniques.

7.  Review the information based on relevance and remove sources, tactics, or techniques as needed.

8.  Select **Save**.


## Result

The MITRE D3FEND techniques are associated with the security incident.

