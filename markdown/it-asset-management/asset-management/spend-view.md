---
title: Spend view in the AI Cost Management application
description: The Spend view provides detailed insights into your AI spend and usage. You can view this information by account, product, model, cost center, department, or user.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/asset-management/spend-view.html
release: brazil
product: Asset Management
classification: asset-management
topic_type: concept
last_updated: "2026-09-24"
reading_time_minutes: 2
breadcrumb: [Views in AI Cost Management, Explore, AI Cost Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Spend view in the AI Cost Management application

The Spend view provides detailed insights into your AI spend and usage. You can view this information by account, product, model, cost center, department, or user.

You can access the Spend view by selecting **Spend** in the navigation panel of the AI Cost Management application.

\[Omitted image "aicm\_spend.png"\] Alt text: Spend page showing account data table with consumption spend, subscription spend, total seats, spend limit, and total tokens columns.

Use the following tabs to view the corresponding AI spend and usage:

**Note:** You can filter your results by time period using the time period drop-down list. The default time period is **This month**.

-   **Account**: View your AI spend and usage by AI account. Select an account to view additional details.
-   **Product**: View your AI spend and usage by AI product, for example, Claude Code or Claude Chat. Select a product to view additional details.
-   **Model**: For consumption accounts, view your spend and usage by AI model, for example Sonnet or Haiku. Select a model to view additional details.
-   **Cost center**: View your AI spend and usage by cost center. Select a cost center to view additional details. Cost centers are the cost centers configured for the ServiceNow AI Platform.
-   **Department**: View your AI spend and usage by business department. Select a department to view additional details. Departments are the departments configured for the ServiceNow AI Platform
-   **User**: View your AI spend and usage by user. Select a user to view additional details.

When you view the details for one of the entities \(like Product or Model\), the **Overview tab** shows the aggregated spend across all accounts for the entity. To view the entity's breakdown across accounts, products, or model, select the appropriate tab at the top.

If you have the AICM user role, the Spend view shows the **Product**, **Model**, and **User** tabs, each limited to spend for you and everyone who reports to you. The **User** tab lists you and each direct and indirect report who has spend. When you view the details for a product, model, or user, the details stay limited to your team. For example, a product's model breakdown includes only your team's spend. Subscription information shows only the seats assigned to you and your reports. The **Cost center** and **Department** tabs aren't available to you.

\[Omitted image "aicm\_spend\_detail.png"\] Alt text: Dashboard showing consumption spend of $108,127.26 with daily bar chart, three pie charts for spend by product, model, and token usage, and a table of top 5 consumption spenders.

**Related topics**  


[View AI spend and usage](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/asset-management/view-ai-usage-spend.md)

