---
title: Group Action Framework
description: Group Action Framework \(GAF\) is an intelligence feature on the ServiceNow AI Platform that groups related records and applies actions to them using large language models \(LLMs\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/group-action-framework.html
release: australia
topic_type: concept
last_updated: "2026-12-11"
reading_time_minutes: 5
keywords: [gaf, group action framework]
breadcrumb: [Explore, AI Agent Studio, Enable AI experiences]
---

# Group Action Framework

Group Action Framework \(GAF\) is an intelligence feature on the ServiceNow AI Platform that groups related records and applies actions to them using large language models \(LLMs\).

## GAF processes

GAF groups records, labels each group, picks a representative set of records from each group, and uses an LLM to turn those records into resolution steps for new records. GAF is the foundation for Suggested Steps in Service Operations Workspace, Get Similar Records, Classify Tasks, Generate Resolution Plans, Knowledge Base \(KB\) Content Consolidation, Knowledge Gap analysis, and several AI agent tools for specific products.

GAF is composed of three processes. The grouping process identifies clusters of similar records \(incidents, cases, and KB articles\). The actioning process maps new records to clusters and selects the representative record. Topic-labeling occurs during the setup process and labels the different clusters, which form the **Description** field of records on the GAF record groups \[sn\_gaf\_record\_group\] table. GAF processes together benefit your AI agents and generative AI features in multiple ways.

-   Improves consistency and quality of agentic and generative AI features by using representative examples from groups of records.
-   Reduces the cost of LLM calls by only executing on the representative records.
-   Scales to accommodate large amounts of data because selected records can represent any size cluster.

|Flow|What it is|When it runs|Typical duration|
|----|----------|------------|----------------|
|Offline flow|Grouping, topic generation, and action strategy|As a scheduled job, ahead of use|About 15 minutes. An hour or more for large datasets.|
|Online prediction|Mapper and reducer, which match a new record to an existing cluster|For each user request|Seconds, with a hard internal limit of 120 seconds|

The offline flow must complete before any online prediction or AI agent tool can work. If a GAF-based feature returns no results, first confirm that the offline flow has run.

## Skills used in GAF

Multiple skills are involved in GAF setup and execution. They are modular, so not all executions use all skills, but they can be used in tandem. These skills are used exclusively for GAF and currently can't be included on their own in custom agentic workflows.

-   **Grouping skill**

    Clusters related records using machine learning techniques. It groups similar resolved records based on a chosen field on a chosen table. This skill runs offline.

-   **Topic-labeling skill**

    Adds human-readable names to the clusters using an LLM to make the clusters easier to identify. Most implementations use the default skill.

-   **Action strategy skill**

    Selects representative records from each cluster for the mapper and reducer skills to use.

-   **Action mapper skill**

    Matches a new record to the representative records. This skill is the online part of GAF. It caches results, so the first call against a cluster is slower.

-   **Action reducer skill**

    Sends the representative records to the LLM to produce resolution steps.


## GAF and ServiceNow® Otto for AI Search

GAF uses AI Search to improve its effectiveness and can use it as a fallback if GAF does not return results. GAF can work without ServiceNow Otto for AI Search, but if it is enabled, then GAF has optimized prediction. The optimized prediction feature increases clustering capacity up to 500,000 records and improves recall speed.

See [Install ServiceNow Otto for AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/install-now-assist-ais.md) and [Set up AI Search for Group Action Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/setup-ai-search-gaf.md) for more information on configuring AI Search for GAF.

## Grouping inputs

When you configure GAF, the Grouping inputs record in the Now Assist Skill Config Var Set defines what records are clustered and how clustering behaves. The default values work for most configurations, but you can adjust the following parameters.

-   **Table**

    The source table whose records are clustered. For example, the Incident \[incident\] table for ServiceNow Otto for ITSM.

-   **Fields**

    The field or fields used as the basis for clustering. GAF compares the content of these fields across records to identify similar ones.

-   **Filter**

    Conditions that determine which records from the source table are included in the grouping. You should have at least 2,000 records after filters are applied for clustering to complete successfully.

-   **Use taxonomy**

    When enabled, applies a taxonomy to improve the categorization of clusters.

-   **HTML Preprocessing**

    When enabled, strips HTML markup from field content before clustering. Enable this if your source records contain HTML-formatted text.

-   **Dimensionality reduction parameters \(Uniform Manifold Approximation and Projection, or UMAP\)**

    Controls how GAF compares records to each other before clustering. The **n\_neighbors** parameter \[2–100\] sets how many similar records GAF considers when deciding which cluster a record belongs to. The **n\_components** parameter \[5–100\] sets how many characteristics of each record GAF tracks during that comparison.

-   **Clustering parameters \(Hierarchical Density-Based Spatial Clustering of Applications with Noise, or HDBScan\)**

    Controls how clusters are formed from the compared records. The **min\_samples** parameter \[2–10\] sets how many similar records must exist before GAF treats a pattern as a real cluster rather than noise. The **min\_cluster\_size** parameter \[2–100\] sets the minimum number of records required to form a cluster. The **cluster\_selection\_epsilon** parameter \[0.01–0.99\] controls how similar two clusters must be before GAF merges them into one.


**Note:** The default values for UMAP and HDBScan parameters work for most configurations. Larger, denser clusters represent more common issue patterns and are surfaced more frequently. GAF's retrieval logic also handles smaller clusters, so less common patterns are still accessible.

## Volume requirements

The number of records that GAF can group is limited.

|Requirement|Value|
|-----------|-----|
|Absolute minimum number of records|150|
|Practical minimum for useful groups|2,000 \(after the grouping filter is applied\)|
|Standard ceiling|100,000|
|Ceiling with optimized prediction|500,000|

With fewer than about 2,000 records, grouping frequently fails because there is not enough similar work to group. The record count for grouping should reflect the total records after the filter is applied, not before. A large table with a narrow filter is a common cause of too few records.

## Diagnosing and troubleshooting GAF

To find logs where GAF is used on your instance, go to the Generative AI Log \[sys\_generative\_ai\_log\] table and filter based on the skill that used GAF. You can also filter the Log \[syslog\] table for the scope containing `sn-gaf`. Actions performed by skills, AI agents, and agentic workflows that use GAF all generate logs.

For more information about common errors and possible resolution steps, see [Troubleshooting GAF](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/troubleshooting-gaf.md).

## Additional information

GAF does not currently support domain separation.

