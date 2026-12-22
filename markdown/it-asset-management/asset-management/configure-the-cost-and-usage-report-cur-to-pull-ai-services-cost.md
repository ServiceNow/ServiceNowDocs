---
title: Pull AI services cost using a Cost and Usage report
description: AWS delivers the billing data used for AI services cost through a Cost and Usage Report \(CUR\). You define the report in the AWS Management Console.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/asset-management/configure-the-cost-and-usage-report-cur-to-pull-ai-services-cost.html
release: australia
product: Asset Management
classification: asset-management
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 1
breadcrumb: [Add an AWS integration, Integrating with AI providers, Configure, AI Cost Management, IT Asset Management, Asset Management]
---

# Pull AI services cost using a Cost and Usage report

AWS delivers the billing data used for AI services cost through a Cost and Usage Report \(CUR\). You define the report in the AWS Management Console.

## Before you begin

[Create authentication to AWS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/asset-management/authenticate-to-aws.md) and add an [AWS service account](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/asset-management/add-an-aws-service-account.md).

Role required: admin

## Procedure

1.  Open the AWS Management Console.

2.  Define the CUR.

    You must use the **Legacy CUR**; only the legacy version is supported. Follow the AWS steps in [Creating Cost and Usage Reports](https://docs.aws.amazon.com/cur/latest/userguide/cur-create.html) with these settings.

    |Setting|Value|
    |-------|-----|
    |Include resource IDs|Select this option|
    |Automatically refresh your Cost and Usage Report|Select this option.|
    |Report path prefix|Optional|
    |Time granularity|Daily or Hourly. Hourly produces a larger data set.|
    |Report versioning|Create new report version.|
    |Compression|GZIP or ZIP. Parquet is not supported.|

3.  Record the report name, report prefix and S3 bucket name.

    You will enter them in the AWS integration form in the next step.


## What to do next

[Add an AWS integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/asset-management/add-integration-aws.md)

