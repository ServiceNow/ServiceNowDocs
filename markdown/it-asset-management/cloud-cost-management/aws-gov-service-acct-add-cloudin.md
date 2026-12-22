---
title: Add an AWS GovCloud service account
description: If your organization uses AWS GovCloud \(US\) regions, you create a service account for each region. The credentials that you create during the service account creation, are used for Cloud Discovery and Cloud Cost Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/cloud-cost-management/aws-gov-service-acct-add-cloudin.html
release: australia
product: Cloud Cost Management
classification: cloud-cost-management
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Configure Cloud Cost Management for AWS, Configure, Cloud Cost Management, IT Asset Management, Asset Management]
---

# Add an AWS GovCloud service account

If your organization uses AWS GovCloud \(US\) regions, you create a service account for each region. The credentials that you create during the service account creation, are used for Cloud Discovery and Cloud Cost Management.

## Before you begin

-   AWS GovCloud \(US\) credentials for each GovCloud region.
-   AWS GovCloud \(US\) account ID \(from the AWS Management Console\).

Role required: discovery\_admin

## About this task

AWS GovCloud accounts are separate from standard AWS accounts, and you can't use them directly for billing or support. You must create a mapping to link a GovCloud account to its associated standard AWS account. The mapping enables Cloud Cost Management to consolidate usage data and provide accurate cost recommendations for your government cloud environment. For further details on the AWS GovCloud \(US\) accounts, see [AWS GovCloud \(US\) Billing and Payment](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/usage-and-payment.html).

## Procedure

1.  Navigate to **Cloud Cost Management Workspace** &gt; **Operations** &gt; **Administration** &gt; **Service accounts**.

2.  Select **New**.

3.  On the Cloud Service Account form, fill in the fields.

<table id="table_dcn_smd_dhc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

A unique and descriptive name for the service account. For example, `AWS GovCloud SA 01`.

</td></tr><tr><td>

Account Id

</td><td>

Account ID to which this credential belongs.

</td></tr><tr><td>

Discovery credentials

</td><td>

Name of the credentials that you created in the [Create an AWS IAM user policy for Cloud Cost Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/cloud-cost-management/aws-user-policy-create-cloudin.md) procedure.

</td></tr><tr><td>

Datacenter URL

</td><td>

URL of the datacenter. For example, [https://ec2.us-gov-west-1.amazonaws.com](https://ec2.us-gov-west-1.amazonaws.com/)

</td></tr><tr><td>

Datacenter Type

</td><td>

Type of the datacenter where the account is hosted.Select **AWS datacenter**.

</td></tr><tr><td>

Datacenter discovery status

</td><td>

Status and timestamp of the last execution of the Discovery application on the datacenter.

</td></tr><tr><td>

Is Billing Account

</td><td>

The option for enabling the account to access billing data.

</td></tr></tbody>
</table>4.  Select **Save**.


## Result

The service account gets created and displays the list of all discovered datacenters.

**Related topics**  


[Schedule and manage the jobs that download AWS billing data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/cloud-cost-management/aws-bill-dwnld-job-cloudin.md)

[Schedule and manage the Cloud Cost Management jobs that download AWS price sheets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/cloud-cost-management/aws-pricesht-sched-dwnld-cloudin.md)

