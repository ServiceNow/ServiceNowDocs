---
title: AI Cost Management release notes
description: The ServiceNow AI Cost Management application gives you comprehensive visibility and control over your AI spend and usage. The application consolidates cost and usage data from your external AI accounts, helping you track and optimize the total AI spend across your organization. See the following sections for release notes by version.Version 2.0 of AI Cost Management brings OpenAI and Amazon Web Services \(AWS\) AI spend alongside your existing AI vendors. A new user role gives users outside the admin group a view of the AI spend for themselves and their team.Version 1.0 is the initial release of AI Cost Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/release-notes/ai-cost-management-rn-static.html
release: australia
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [OpenAI, AWS, Amazon Bedrock, Amazon SageMaker, spend limits, manager hierarchy]
breadcrumb: [Asset Management release notes, Product release notes]
---

# AI Cost Management release notes

The ServiceNow® AI Cost Management application gives you comprehensive visibility and control over your AI spend and usage. The application consolidates cost and usage data from your external AI accounts, helping you track and optimize the total AI spend across your organization. See the following sections for release notes by version.

## About AI Cost Management

-   Track, maintain, and optimize spend across your AI accounts.
-   Automatically retrieve and process usage and cost data for your AI accounts through supported provider integrations.
-   Stay ahead of potential AI budget overages through configurable spend limits and alerts.

See [AI Cost Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-asset-management/ai-cost-management.md) for more information.

## Activation and other requirements

**Note:** AI Cost Management is available in the ServiceNow Store. For details, see the following activation information.

-   **Activation information**

    Install AI Cost Management by requesting it from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).


**Parent Topic:**[Asset Management release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/it-asset-management-rn-landing.md)

## Version 2.0

Version 2.0 of AI Cost Management brings OpenAI and Amazon Web Services \(AWS\) AI spend alongside your existing AI vendors. A new user role gives users outside the admin group a view of the AI spend for themselves and their team.

### What's new

-   **[OpenAI ChatGPT Enterprise integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-asset-management/add-integration-openai.md)**

    Import cost and usage data from a ChatGPT Enterprise account and review it on the Home view and Spend page. Set OpenAI spend limits at the department, cost center, and user level, and see spend and tokens for each user based on the user attribution that OpenAI reports

-   **[AWS AI services integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-asset-management/add-integration-aws.md)**

    Bring spend for Amazon Bedrock, Amazon SageMaker, and other AWS AI services into AI Cost Management. Analyze AWS AI spend for each service account by product, model, model provider, service account, and region, and break down consumption spend over time by charge type or cost category. Drill into dedicated pages for Amazon Bedrock, Amazon SageMaker, and other AWS AI services.

-   **[Team spend for AI Cost Management users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-asset-management/view-team-ai-spend.md)**

    Give people outside your AI cost admin group a view of their own AI spend plus the spend of everyone who reports to them, based on the manager hierarchy in the user table. Users with the AI Cost Management user role see the Home view, Spend page, user alerts, and assigned subscription seats scoped to their team, while admin-only areas stay hidden.


## Version 1.0

Version 1.0 is the initial release of AI Cost Management.

### What's new

-   **[Integrating with AI providers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-asset-management/integrating-ai-saas-providers.md)**

    Import AI cost and usage data from Anthropic Claude Enterprise and Microsoft Copilot. Data is refreshed daily.

-   **[Home view in the AI Cost Management application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-asset-management/home-view.md)**

    Use the Home view to review active alerts, total AI spend across Claude and Copilot, and top spenders for a given time period.

-   **[View AI spend and usage](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-asset-management/view-ai-usage-spend.md)**

    Review month-over-month trends and see spend attributed to products, models, cost centers, departments, and users. Drill down to view spend broken down even further.

-   **[Set up an AI spend limit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-asset-management/set-up-spend-limits.md)**

    Set monthly spend limits at the account, cost center, and department level. View user spend limits imported from Anthropic. Configure percentage thresholds on spend limits that, when exceeded, trigger alerts.

-   **[Review AI spend alerts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-asset-management/review-resolve-alerts.md)**

    Review alerts generated when a spend limit threshold is exceeded and take action to avoid over-spend. Each alert is assigned a severity based on how quickly spend is burning against the limit.


