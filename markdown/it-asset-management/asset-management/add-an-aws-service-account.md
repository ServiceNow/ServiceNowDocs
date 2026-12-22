---
title: Add an AWS service account
description: Add an AWS service account to store the credential and access information for the AWS account. When you enable the account to be a billing account, AI Cost Management can access AWS data.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/asset-management/add-an-aws-service-account.html
release: brazil
product: Asset Management
classification: asset-management
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 1
breadcrumb: [Add an AWS integration, Integrating with AI providers, Configure, AI Cost Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Add an AWS service account

Add an AWS service account to store the credential and access information for the AWS account. When you enable the account to be a billing account, AI Cost Management can access AWS data.

## Before you begin

[Authenticate to AWS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/asset-management/authenticate-to-aws.md)

Configure the MID Server for the IAM role.

Role required: discovery\_admin

## About this task

A service account is a secure record on the instance that stores credential and access information for the provider account. Discovery uses it to get data on each resource in each specified datacenter. A cloud account can include several service accounts, including accounts from different providers. For each service account, you choose which datacenters to include.

## Procedure

1.  Navigate to **Cloud Cost Management Workspace Operations** &gt; **Operations** &gt; **Administration** &gt; **Service accounts**.

2.  Select **New**.

3.  Fill in the Cloud Service Account form.

    |Field|Description|
    |-----|-----------|
    |Name|A unique, descriptive name.|
    |Account Id|The 12-digit account number. Expand the list under the AWS account name in the AWS Management Console to find it. Remove the hyphens.|
    |Discovery credentials|The credentials that the applications use to access the account. You can set this later when you configure access to AWS accounts. If you configured AWS credentials, select the credential name. To access the account through other AWS accounts \(accounts that assume IAM roles, or member accounts that use their management account\), leave this empty.|
    |Datacenter URL|Required only for AWS GovCloud \(US\) accounts. Example: `https://$service.us-gov-west-1.amazonaws.com/.`|
    |Datacenter Type|Select **AWS datacenter**.|
    |Datacenter discovery status|Read-only. Shows the status and timestamp of the latest Discover Datacenters job, which identifies the regions for the account.|
    |Is Billing Account|Check the box to enable the account to access billing data.|

4.  Select **Save**.


## Result

The new service account appears on the Service accounts page.

## What to do next

[Pull AI services cost using a Cost and Usage report](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/asset-management/configure-the-cost-and-usage-report-cur-to-pull-ai-services-cost.md)

