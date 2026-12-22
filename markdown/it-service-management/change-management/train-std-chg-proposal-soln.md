---
title: Configure standard change clustering
description: Configure the standard change clustering solution so that Predictive Intelligence groups similar normal change requests. Each group becomes a standard change proposal that you can review and approve.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/change-management/train-std-chg-proposal-soln.html
release: brazil
product: Change Management
classification: change-management
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 3
breadcrumb: [Predictive Intelligence for Change Management, Configure, Change Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure standard change clustering

Configure the standard change clustering solution so that Predictive Intelligence groups similar normal change requests. Each group becomes a standard change proposal that you can review and approve.

## Before you begin

-   Activate the Change Management - Standard Change Template Intelligence plugin \(com.snc.change\_management.ml.sctp\). For more information, see [Request Change Management - Standard Change Template Intelligence](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/request-cm-std-chg-template-intelligence.md).
-   Make sure that your instance has enough historical normal change requests to form clusters. The default solution definition requires at least two records.

Role required: admin or sn\_change\_admin to configure the properties, and change\_manager to review template candidates

## About this task

The plugin provides a default clustering solution definition, **Std Change Template Candidates**, with the following settings:

-   Table: Change Request \[change\_request\]
-   Filter: change requests where **Type** is **Normal**
-   Fields used for clustering: **Short description**, **Description**, **Change plan**, **Implementation plan**, and **Backout plan**
-   Training frequency: every 30 days

After you train the solution, a scheduled job reads the clusters. It creates a standard change template candidate for each cluster whose quality exceeds the minimum quality level you set.

## Procedure

1.  Set the minimum cluster quality.

    1.  Navigate to **All** &gt; **Change** &gt; **Intelligent Solution Configuration** &gt; **Standard Change Proposal**.

    2.  In the **Minimum quality level** field, enter the minimum cluster quality that a cluster must exceed to become a template candidate.

        The default value is 75. A higher value produces fewer candidates whose changes are more alike.

    3.  Select **Update**.

2.  Review and train the **Std Change Template Candidates** solution definition.

    You can change the filter or the clustering fields to match the changes that your organization repeats. Train the solution and make sure the trained solution is active. The scheduled job uses only the active solution for this definition. For more information, see [Create and train a clustering solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-clustering-solution.md).

3.  Run the **Update Standard Change Cluster Candidates** scheduled job.

    By default, the job runs on demand only. To generate candidates, open the job and select **Execute Now**. To generate candidates regularly, set the **Run** field to a schedule, for example, to match the training frequency of the solution.

    For each qualifying cluster, the job creates one candidate. The candidate takes its short description and template values from the highest-ranked change request in the cluster. It also lists up to 10 more change requests from the cluster as samples. The job doesn't create a second candidate for a cluster that already has one.

4.  Navigate to **All** &gt; **Change** &gt; **PI Template Candidates** and open a candidate.

5.  Review the template values and sample change requests, and then select **Create Standard Change Proposal**.

    A standard change proposal is created with the template values, short description, and sample change requests from the candidate, and the proposal opens. The candidate becomes inactive and is linked to the proposal.

6.  Submit the proposal for approval.

    For more information, see [Propose a standard change template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/propose-standard-chg-template.md).


## Result

Predictive Intelligence groups similar normal change requests into clusters, and each qualifying cluster becomes a standard change proposal. After the proposal is approved, the template is published to the Standard Change Catalog. Users can then raise repeatable, low-risk changes from the template instead of creating normal change requests that need full approval each time.

**Parent Topic:**[Predictive Intelligence for Change Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/change-mgmt-intelligent-solutions.md)

