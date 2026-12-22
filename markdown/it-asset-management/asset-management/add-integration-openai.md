---
title: Add an OpenAI ChatGPT integration
description: Add an integration to track and monitor spend and usage for ChatGPT Enterprise.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/asset-management/add-integration-openai.html
release: brazil
product: Asset Management
classification: asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [OpenAI, ChatGPT, Integration]
breadcrumb: [Integrating with AI providers, Configure, AI Cost Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Add an OpenAI ChatGPT integration

Add an integration to track and monitor spend and usage for ChatGPT Enterprise.

## Before you begin

You must have a ChatGPT Enterprise API key, scoped to the following roles:

-   read:chatgpt.enterprise.usage\_limit
-   read:enterprise.analytics.usage

Role required: ai\_cost\_admin

## About this task

Create an integration for each ChatGPT enterprise account that you want to monitor.

## Procedure

1.  Navigate to **All** &gt; **AI Cost Management** &gt; **Home**.

2.  From the navigation panel of the AI Cost Management application, navigate to **Settings** &gt; **Integrations**.

3.  Select **Add integration** and then select **ChatGPT Enterprise**.

4.  In the Add ChatGPT Enterprise account window, fill in the fields.

<table id="table_ft1_43d_jkc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the Azure OpenAI account to use for the integration. You can use any name, but using the same account name as your Anthropic account makes reconciling records between Anthropic and AI Cost Management easier.

</td></tr><tr><td>

API key

</td><td>

API key with the following roles:-   read:chatgpt.enterprise.usage\_limit
-   read:enterprise.analytics.usage


</td></tr><tr><td>

Workspace ID

</td><td>

The ID of the workspace for this ChatGPT Enterprise account.

</td></tr><tr><td>

Import usage from

</td><td>

Select the time period to import. Data is imported from the chosen start date to yesterday.This time period only affects the initial import. Future daily imports retrieve the last 31 days of data.

</td></tr></tbody>
</table>5.  Select **Add**.


## Result

The integration is added to the list of available integrations. After the integration successfully connects, the AI Cost Management application begins retrieving the relevant cost and usage data from Chat GPT Enterprise.

This retrieval happens daily at 02:00 UTC by default and updates the prior 31 days of data.

The Integrations page updates to show the status of importing usage data and user spend limits.

## What to do next

-   Set spend limits and thresholds. See [Set up an AI spend limit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/asset-management/set-up-spend-limits.md) for more information.
-   Track and monitor your spend and usage based on the data that you retrieve through the integration. For more details, see [View AI spend and usage](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/asset-management/view-ai-usage-spend.md).

**Note:** If you later want to modify any details of the existing integration, select the Edit icon \(\[Omitted image "edit-icon-task-settings-page.png"\]\) next to the account name in the list of available integrations. In the Edit ChatGPT Enterprise window, modify the integration details as needed and then select **Update**.

