---
title: Add an AWS service account to the cloud account
description: During Cloud Provisioning and Governance Day 1 setup, you added one service account to the cloud account. To compartmentalize your infrastructure or to include different datacenters, you can add another service account. A particular datacenter, however, cannot be selected in more than one service account in a cloud account.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/cloud-configuration-governance/aws-add-service-account-cloud-mgt.html
release: brazil
product: Cloud Configuration Governance
classification: cloud-configuration-governance
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Day 1 setup guide for Amazon Web Services on Cloud Provisioning and Governance, Cloud Provisioning and Governance, ITOM Cloud Accelerate, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Add an AWS service account to the cloud account

During Cloud Provisioning and Governance Day 1 setup, you added one service account to the cloud account. To compartmentalize your infrastructure or to include different datacenters, you can add another service account. A particular datacenter, however, cannot be selected in more than one service account in a cloud account.

## Before you begin

Role required: sn\_cmp.cloud\_admin

## About this task

A service account is a secure record on your instance that stores the credential and access information for your provider account. Discovery uses the information to access your provider account to get data on each resource in each specified datacenter.

In this example, you added the service account named **ProviderB-ServiceAccount-1** and selected three datacenters to include in the cloud account:

\[Omitted image "cloud-acct-makeup.png"\] Alt text: A second service account with three selected datacenters

**Important:** In a cloud account, you cannot select a particular datacenter in two different service accounts.

## Procedure

1.  Navigate to **Cloud Admin Portal** &gt; **Service Accounts**.

2.  Click **New**, enter a unique and meaningful **Name**, and then fill in the form.

<table id="table_sf5_qkr_qgb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

The unique and meaningful name for this service account.

</td></tr><tr><td>

Account ID

</td><td>

12-digit user account number. Expand the list under the AWS account name on the AWS Management Console to view the number.**Note:** In the **Account ID** field, remove the hyphen characters \(-\) from the number.

 \[Omitted image "aws-account-id.png"\] Alt text: Determine the IAM user account number to fill in the Account ID field

</td></tr><tr><td>

Discovery credentials

</td><td>

The credentials needed for ServiceNow applications to access this account. You may configure this field at a later stage, while configuring access to AWS accounts.

 -   If you [configured AWS credentials at ServiceNow AI Platform](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/aws-create-creds-cloud-mgt.md) , select the magnifying glass icon, and then select the name of the relevant AWS credential.
-   To use other AWS accounts to access this account, leave the field blank. For example, you don't need to specify the AWS credentials for accounts assuming IAM roles or member accounts using their management account for access.


</td></tr><tr><td>

Datacenter URL

</td><td>

URL of the datacenter.

 This field is required for AWS China region and AWS GovCloud \(US\) accounts.

 For example:

-   AWS China region: `https://organizations.cn-northwest-1.amazonaws.com.cn`
-   AWS GovCloud \(US\): `https://ec2.us-gov-west-1.amazonaws.com`


</td></tr><tr><td>

Datacenter type

</td><td>

Type of the datacenter where the account is hosted.Select **AWS datacenter**.

</td></tr><tr><td>

Datacenter discovery status

</td><td>

Auto-generated value: Status and timestamp of the last execution of Discovery on the datacenter.

</td></tr><tr><td>

Parent account

</td><td>

Name of the management account \(also referred to as the master account in some ServiceNow UI screens\) that represents the organization in AWS that this member account belongs to.This field appears when you select **AWS datacenter**.

 Leave the field empty if this account is not part of an AWS organization.

</td></tr><tr><td>

Is master account

</td><td>

Management account flag. This field is also referred to as the master account flag in some ServiceNow UI screens.This field appears when you select **AWS datacenter** from the Datacenter Type list. Select the check box to associate the AWS service account with the management account. Select this check box only for accounts that you previously configured in the AWS Management Console as management accounts with some member accounts belonging to them. See the [AWS documentation](https://aws.amazon.com/documentation/) for information on AWS Organizations.

**Note:** You must set up the correct permission in AWS or the Organization role for a standard credential. For more information, see [Control AWS access and permissions using policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/aws-create-user-policy-cloud-mgt.md).

</td></tr><tr><td>

Accessor account

</td><td>

Name of the trusted account. Configure this field only for accounts that don't use permanent AWS credentials and rely on IAM roles for access.

</td></tr></tbody>
</table>3.  Click **Update** or **Submit**.

    The system creates the service account and displays the list of all discovered datacenters.

4.  Repeat the process to add as many service accounts as needed.


