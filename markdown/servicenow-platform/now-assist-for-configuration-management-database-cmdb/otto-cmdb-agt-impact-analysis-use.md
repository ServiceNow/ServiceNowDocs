---
title: Assess the impact of a change or incident with ServiceNow Otto
description: Invoke the Impact Analysis AI Agent from the ServiceNow Otto panel to find the CIs that a change request or incident affects.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-impact-analysis-use.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: task
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [Impact Analysis AI Agent, impact analysis, change request, incident]
breadcrumb: [Assess CMDB Impact agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Assess the impact of a change or incident with ServiceNow Otto

Invoke the Impact Analysis AI Agent from the ServiceNow Otto panel to find the CIs that a change request or incident affects.

## Before you begin

-   The Assess CMDB Impact use case is active.
-   The change request or incident has a configuration item and isn't canceled.

Role required: itil

## About this task

The analysis runs in the background and can take several minutes. If an analysis already exists for the record, the agent reuses it unless you ask to run the analysis again.

## Procedure

1.  Select the ServiceNow Otto icon \[Omitted image "icon-otto-outline-24.svg"\] on the banner.

    The ServiceNow Otto panel opens.

2.  Enter a complete request that includes the number of a change request or an incident, for example `Help me do the impact analysis for CHG0000009`.

    If the request has no number, the agent asks for one.

    The agent confirms that the analysis started.

3.  Review the impact card.

    The card shows the number of CIs at each impact level. For each CI, the card shows the impact type, the confidence, and the reasoning.

    The impact level is high, medium, low, or none. The impact type is availability, performance, data integrity, functional, security, or operational. The confidence is high, medium, or low.

4.  Review the topology that appears after the impact card.

    \[Omitted image "na-cmdb-impact-visual.png"\] Alt text: Impact analysis topology visualization, showing the root CI highlighted in purple and upstream CIs colored by impact severity.

5.  Select the name of a CI.

    The record of the CI opens.


## Utterances

Utterances such as the following invoke the agent:

-   `Do the impact analysis for CHG0000009`
-   `What is the blast radius of INC0010001`
-   `Impact for INC0010001`

**Related topics**  


[Architecture of the Impact Analysis AI Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-impact-analysis-workflow.md)

