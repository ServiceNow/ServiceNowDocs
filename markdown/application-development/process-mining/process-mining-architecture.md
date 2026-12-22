---
title: Process Mining architecture
description: Understand the basic attributes of the Process Mining architecture.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/process-mining/process-mining-architecture.html
release: brazil
product: Process Mining
classification: process-mining
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Explore, Process Mining, Discover, AI Workflow Factory Prime, Agentic app development, Building applications]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Process Mining architecture

Understand the basic attributes of the Process Mining architecture.

-   The mining engine of Process Mining extracts data from the audit history based on the project settings. The data file is then uploaded to a centralized training server \([ServiceNow® Predictive Intelligence](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/predictive-intelligence.md)\) within the same datacenter. The centralized training server enables advanced computing of new metrics. The centralized server supports more data for scalability without causing any performance load on your instance.
-   When the Process Mining project is ready, the training server sends the final project back to your instance and deletes all project data from the server. The data is transferred using secured and encrypted APIs.
-   The most recent version of the project is then visualized through the Analyst workbench UI on your instance.

For detailed information on data handling and security in Predictive Intelligence products, see [KB article KB1584480](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB1584480).

\[Omitted image "process-optimization-architecture.png"\] Alt text: Process Mining architecture

**Parent Topic:**[Exploring Process Mining](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/explore-process-mining.md)

**Related topics**  


[Key features of Process Mining]()

[Evaluation projects]()

[Process Mining workspace]()

[Predictive Intelligence](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/predictive-intelligence.md)

