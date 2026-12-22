---
title: Configure a process for a clustering solution
description: Configure a process to be able to generate a cluster analysis.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/process-mining/process-configuration-clustering.html
release: brazil
product: Process Mining
classification: process-mining
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Cluster analysis, Analyzing and getting process insights, Use, Process Mining, Discover, AI Workflow Factory Prime, Agentic app development, Building applications]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Configure a process for a clustering solution

Configure a process to be able to generate a cluster analysis.

## Before you begin

**Note:**

-   You can create one configuration per table for each project based on a process.
-   Role required:
    -   The sn\_process\_mining\_admin and sn\_process\_mining\_power\_user roles can associate a clustering solution definition with a project, but cannot create a definition.
    -   The sn\_process\_mining\_analyst role can view a clustering solution definition, but cannot create, edit, associate, or delete a definition.

## Procedure

1.  Navigate to **All** &gt; **Process Mining** &gt; **Process Configurations**.

2.  Open the process configuration for which you want to configure the cluster analysis.

    Alternately, you can also choose to create a new process configuration by selecting **New**. For more information, see [Create process configuration using Classic view](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/create-process-config.md).

    \[Omitted image "config-cluster-analysis.png"\] Alt text: Configuring cluster analysis

3.  In the **Cluster Analysis** tab, select the search icon from the **Clustering solution definition** field.

4.  From the Clustering Definitions list, select an existing definition from the list, or select **New** to create a new clustering solution definition form.

    -   The administrator and ml\_admin roles can create a new clustering solution definition.
    -   If creating a new definition, configure the fields per guidance in [creating and training a clustering solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-clustering-solution.md).
5.  Select **Submit**.

    A clustering solution definition is associated with the process for the selected table.


## What to do next

[Perform a cluster analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/request-cluster-analysis.md)

**Parent Topic:**[Cluster analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/cluster-analysis.md)

