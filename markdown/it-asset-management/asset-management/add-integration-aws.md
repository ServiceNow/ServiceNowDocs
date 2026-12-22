---
title: Add an AWS integration
description: Add an integration to track and monitor AI spend and usage for AWS.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/asset-management/add-integration-aws.html
release: australia
product: Asset Management
classification: asset-management
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 2
keywords: [AWS, AI, Integration]
breadcrumb: [Add an AWS integration, Integrating with AI providers, Configure, AI Cost Management, IT Asset Management, Asset Management]
---

# Add an AWS integration

Add an integration to track and monitor AI spend and usage for AWS.

## Before you begin

-   An existing AWS service account created in the previous steps.
    -   [Authenticate to AWS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/asset-management/authenticate-to-aws.md)
    -   [Add an AWS service account](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/asset-management/add-an-aws-service-account.md)
    -   [Pull AI services cost using a Cost and Usage report](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/asset-management/configure-the-cost-and-usage-report-cur-to-pull-ai-services-cost.md)
-   The following information from the Cost and Usage report:
    -   Bucket name
    -   Report name
    -   Report prefix

Role required: ai\_cost\_admin

## About this task

Create an integration for each AWS service account that you want to monitor.

## Procedure

1.  Navigate to **All** &gt; **AI Cost Management** &gt; **Home**.

2.  From the navigation panel of the AI Cost Management application, navigate to **Settings** &gt; **Integrations**.

3.  Select **Add integration** and then select **AWS**.

4.  In the Add AWS integration window, select the AWS service account you want to report on.

5.  In **AWS settings**, enter the following:

    |Field|Description|
    |-----|-----------|
    |Bucket|Amazon S3 bucket that is the data storage area for the detailed hourly billing records on the AWS account.|
    |Report name|The report-name value that appears in your AWS Cost and Usage Report.|
    |Report prefix|The `report-prefix` value that appears in your AWS Cost and Usage Report.|
    |Integration name|A descriptive name for this account integration.|

6.  Select **Add**.


## Result

The integration is added to the list of available integrations.

The next time the Billing Download job executes, AI Cost Management tables are populated with cost data from the job, and cost and usage display in the UI.

The Integrations page updates to show the status of importing usage data and user spend limits.

## What to do next

-   Set spend limits and thresholds for the cloud service account. See [Configure cloud service account spend limit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/asset-management/configure-cloud-service-spend-limit-thresholds.md) for more information.
-   Track and monitor your spend and usage based on the data that you retrieve through the integration. For more details, see [View AI spend and usage](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/asset-management/view-ai-usage-spend.md).

**Note:** If you later want to modify any details of the existing integration, select the Edit icon \(\[Omitted image "image.edit-icon-task-settings-page"\]\) next to the account name in the list of available integrations. In the Edit AWS integration window, modify the integration details as needed and then select **Update**.

