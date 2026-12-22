---
title: Add an AWS integration
description: To integrate AI Cost Management with AWS, you must first configure access to your AWS billing data.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/asset-management/add-an-aws-integration.html
release: australia
product: Asset Management
classification: asset-management
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 1
breadcrumb: [Integrating with AI providers, Configure, AI Cost Management, IT Asset Management, Asset Management]
---

# Add an AWS integration

To integrate AI Cost Management with AWS, you must first configure access to your AWS billing data.

Integrating AI Cost Management with AWS requires you to configure AWS authentication, add the AWS service account to your instance, and then configure an AWS cost and usage report. When those are complete, you can create the integration with AI Cost Management.

Complete the following steps in this order:

1.  [Authenticate to AWS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/asset-management/authenticate-to-aws.md): You can use either [an IAM user with credentials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/asset-management/create-aws-credentials-aicm.md) or use [Assume Role authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/asset-management/set-up-aws-assume-role-authentication.md).
2.  [Add an AWS service account](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/asset-management/add-an-aws-service-account.md).
3.  [Configure the Cost and Usage report to pull AI service cost.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/asset-management/configure-the-cost-and-usage-report-cur-to-pull-ai-services-cost.md)
4.  [Create the integration with AI Cost Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/asset-management/add-integration-aws.md).

