---
title: ITSM Virtual Agent resources analytics
description: Track knowledge base articles and catalog items referenced in the ITSM Virtual Agent interactions to identify which resources support successful incident deflections instead of being transferred to a live agent for resolution.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/now-assist-for-it-service-management-itsm/now-assist-itsm-conversational-dashboard-resources.html
release: brazil
product: Now Assist for IT Service Management \(ITSM\)
classification: now-assist-for-it-service-management-itsm
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [Now Assist, Agentic AI, generative AI, Gen AI, virtual agent, analytics, resources, knowledge articles, catalog items, deflections, escalations, ITSM]
audience: administrator
breadcrumb: [Track metrics, Use ITSM Virtual Agent analytics dashboard, ServiceNow Otto for IT Service Management \(ITSM\), IT Service Management]
solution_area: IT
solution_area_id: SOLU055
category: analytics
---

# ITSM Virtual Agent resources analytics

Track knowledge base articles and catalog items referenced in the ITSM Virtual Agent interactions to identify which resources support successful incident deflections instead of being transferred to a live agent for resolution.

Using the **Resources** tab, you can monitor the knowledge base articles and catalog items that ITSM Virtual Agent interactions reference. It provides visibility into the resource usage by tracking which knowledge articles or catalog items support successful interactions and which ones are associated with transferring the incident resolution to a live agent. These insights help evaluate the effectiveness of the knowledge and catalog content for each interaction and identify opportunities to improve self-service capabilities.

With standardized deflection metrics, users can:

-   Understand adoption and usage trends.
-   Quantify deflection vs. live-agent transfer rates.
-   Identify which knowledge articles and catalog items enable successful self-service.
-   Pinpoint optimization opportunities.
-   Enable consistent ROI measurement and data-driven improvements across departments.

## Track metrics for the Resources tab

Review the resource usage when the ITSM Virtual Agent deflected interactions and resolved them without requiring a transfer to a live agent.

Track which knowledge base articles or catalog items the ITSM Virtual Agent referenced when resolving interactions without transferring to a live agent, and which ones were not successful in preventing that transfer.

## Resources tab—Resources for successful deflections

\[Omitted image "now-assist-itsm-va-dashboard-successful-knowledge-articles.png"\] Alt text: Bar chart showing top knowledge articles referenced in successful deflections with corresponding data table previous.

|Widget|Descriptions|
|------|------------|
|Top 10 knowledge articles referenced in successful deflections|A bar chart showing the knowledge base articles most frequently referenced in chats that the ITSM Virtual Agent resolved. Use this visualization to quickly identify the highest-impact articles supporting self-service resolution.|
|All knowledge articles referenced in successful deflections|A table listing all knowledge base articles referenced in chats that the ITSM Virtual Agent resolved, along with the number of times each article was referenced. Use this data to assess the breadth of knowledge coverage where self-service was effective.|

\[Omitted image "now-assist-itsm-va-dashboard-successful-catalog-items.png"\] Alt text: Bar chart showing top catalog items referenced in successful deflections with corresponding data table previous.

|Widget|Descriptions|
|------|------------|
|Top 10 catalog items referenced in successful deflections|A bar chart showing the catalog items most frequently referenced in each interaction that the ITSM Virtual Agent resolved. Use this visualization to identify the catalog items that most effectively support self-service completion.|
|All catalog items referenced in successful deflections|A table listing all catalog items referenced in interactions that the ITSM Virtual Agent resolved, along with the number of times each item was referenced. Use this data to understand which catalog items were referenced for successful incident deflection.|

## Resources tab—Resources referenced in transfers to live agent

\[Omitted image "now-assist-itsm-va-dashboard-unsuccessful-knowledge-articles.png"\] Alt text: Bar chart showing top knowledge articles referenced in unsuccessful deflections with corresponding data table previous.

|Widget|Descriptions|
|------|------------|
|Top 10 knowledge articles referenced in transfers to live agents|A bar chart showing the knowledge base articles most frequently referenced in each interaction that required transfer to a live agent. Use this visualization to identify articles associated with interactions not being resolved by the ITSM Virtual Agent.|
|All knowledge articles referenced in transfers to live agents|A table listing all knowledge base articles referenced in the interactions that required ITSM Virtual Agent to transfer to a live agent.|

\[Omitted image "now-assist-itsm-va-dashboard-unsuccessful-catalog-items.png"\] Alt text: Bar chart showing top catalog items referenced in unsuccessful deflections with corresponding data table previous.

|Widget|Descriptions|
|------|------------|
|Top 10 catalog items referenced in transfers to live agents|A bar chart showing the catalog items most frequently referenced in the interactions that required a transfer to a live agent. |
|All catalog items referenced in transfers to live agents|A table listing all catalog items referenced in chats that required live agent escalation, along with the number of times each item was referenced. |

