---
title: Analyze a cluster with Cluster Insight
description: Analyze a cluster by a field available on the source table. With the Cluster Insight check box, you can add a filter condition on your input field when you review the list of results.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/predictive-intelligence/analyze-cluster-data-source.html
release: brazil
product: Predictive Intelligence
classification: predictive-intelligence
topic_type: task
last_updated: "2026-11-20"
reading_time_minutes: 1
breadcrumb: [Create and train a clustering solution, Creating and training solutions, Predictive Intelligence, Machine learning and natural language capabilities, Enable AI Experiences]
---

# Analyze a cluster with Cluster Insight

Analyze a cluster by a field available on the source table. With the Cluster Insight check box, you can add a filter condition on your input field when you review the list of results.

## Before you begin

-   Create a clustering solution definition or use an existing one.
-   Role required: admin or ml\_admin

## About this task

Drill down into a cluster and filter its records with Cluster Insight. You can add cluster insight analysis when creating a solution or editing an existing solution.

For further details with an example scenario, see [https://www.servicenow.com/community/intelligence-ml-articles/predictive-intelligence-using-the-cluster-insight-table-to/ta-p/2301006](https://www.servicenow.com/community/intelligence-ml-articles/predictive-intelligence-using-the-cluster-insight-table-to/ta-p/2301006).

## Procedure

1.  Navigate to **All** &gt; **Predictive Intelligence** &gt; **Clustering** &gt; **Solution Definitions**.

2.  Select a solution definition or select **New** to create one.

3.  On the definition form, select the **Create ClusterInsight table** check box, then update and retrain the model.

    \[Omitted image "clusterinsight\_table\_check.png"\] Alt text: Create Cluster Insight table check box in the Clustering Definition page.


## Result

In the **Solutions** \[ml\_solution\] table, open the trained solution, then open the **Cluster Visualization** tab. When you select a cluster, all records included in the cluster are displayed as a list. Using the filter icon \(\[Omitted image "List\_FilterIcon.png"\]\), open the list's filter conditions. Search for the input field from your source table. For example, if your source table is Incident and the input field is Short Description, you could filter for records containing the word "help" in the Short Description.

To make other dimensions from your source table available for filtering, add them as input fields on the solution definition form.

Selecting a cluster in the **Cluster Visualization** tab opens the following table in list view, filtered by the specific cluster number.

-   Label: "Cluster Insight for" + the solution name. For example, with a solution named my\_solution, this table's label is "Cluster Insight for my\_solution".
-   Name: ml\_ci\_ + the solution name. For example, \[ml\_ci\_my\_solution\].

