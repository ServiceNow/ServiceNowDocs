---
title: About cloud spend views
description: The data presented for cloud accounts varies from views for SaaS accounts, to reflect the data retrieved from the cloud provider. Read this topic to understand cloud spend views.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/asset-management/about-cloud-spend-views.html
release: brazil
product: Asset Management
classification: asset-management
topic_type: concept
last_updated: "2026-12-04"
reading_time_minutes: 2
breadcrumb: [View AI spend and usage, Monitoring your AI spend and usage, AI Cost Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# About cloud spend views

The data presented for cloud accounts varies from views for SaaS accounts, to reflect the data retrieved from the cloud provider. Read this topic to understand cloud spend views.

**Note:** AI cost management users can't view AWS data.

## Spend &gt; Account view

You can drill down to view spend by service account or region.

\[Omitted image "aicm\_awsAccount.png"\] Alt text: AWS account spend page with the Service account and Region tabs highlighted.

## Spend &gt; Account &gt; Overview tab

\[Omitted image "aicm\_awsOverview.png"\] Alt text: Screenshot of the AWS cloud spend overview dashboard showing consumption spend, spend by product, spend by model, spend by region, and token usage. For details, refer to the numbered list that follows.

1.  **Consumption spend** chart shows types of spend.
2.  **Consumption spend** chart has the following group-by options:
    -   Total spend
    -   Charge type: View data by the type of spend, such as on-demand, or discount \(negative spend\).
    -   Cost category: View data by different types of spend, such as Bedrock, Compute, and LLM.
3.  Additional pie charts and functionality:
    -   Spend by model: You can toggle between model name or provider.
    -   Spend by region: Breaks down spend by region, as set in the cloud provider.
    -   Token usage: Token usage broken down by how the tokens were used.

## Spend &gt; Account &gt; Model tab

\[Omitted image "aicm\_awsModel.png"\] Alt text: Model tab selected, showing a list of AI models with consumption spend, percentage change vs prior period, and total tokens columns.

You can toggle the view between:

-   Model: View spend by specific model name, as set in the cloud provider.
-   Provider: View spend by provider.

You can't view provider details.

## Spend &gt; Model

The Spend by Model view shows cloud cost not attributed to a model in the **Uncategorized** bucket.

## Spend &gt; Cost center, Department, or User

Cloud spend for Cost center, Department, and User drill-downs is shown in the **Uncategorized** bucket.

## Spend &gt; Product &gt; Bedrock

\[Omitted image "aicm\_awsBedrock.png"\] Alt text: Screenshot of the AWS Bedrock dashboard showing consumption spend, spend by account, spend by model, spend by region, and token usage charts. For details, refer to the numbered list that follows.

1.  **Consumption spend** chart has the following group-by options:
    -   Total spend
    -   By charge type
    -   By cost category
    -   By model provider
2.  Additional pie charts and functionality:
    -   Spend by model: You can toggle between model name or provider.
    -   Spend by region: Breaks down spend by region, as set in the cloud provider.
    -   Token usage: Token usage broken down by how the tokens were used.

## Spend &gt; Product &gt; SageMaker

\[Omitted image "aicm\_awsSageMaker.png"\] Alt text: Screenshot of the SageMaker product dashboard with annotated callouts. For details, refer to the numbered list that follows

1.  **Consumption spend** chart has the following group-by options:
    -   Total spend
    -   Charge type
    -   Cost category
    -   Cost by component
2.  Pie charts: There are no pie charts for Spend by model and Token usage.

Additionally, there is no model drill-down.

## Spend &gt; Product &gt; Other AWS products

Views are the same as SageMaker except there are no group by options on the **Consumption spend** chart.

