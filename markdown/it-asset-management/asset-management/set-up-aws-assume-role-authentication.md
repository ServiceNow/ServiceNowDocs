---
title: Set up AWS Assume Role authentication
description: Configure AWS IAM roles and permissions so that AI Cost Management can authenticate to your AWS accounts with Assume Role.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/asset-management/set-up-aws-assume-role-authentication.html
release: brazil
product: Asset Management
classification: asset-management
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 2
breadcrumb: [Authenticate to AWS, Add an AWS integration, Integrating with AI providers, Configure, AI Cost Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Set up AWS Assume Role authentication

Configure AWS IAM roles and permissions so that AI Cost Management can authenticate to your AWS accounts with Assume Role.

## Before you begin

**On AWS**

-   You need admin access to the billing \(master\) account and to all member accounts.
-   If your accounts already use `OrganizationAccountAccessRole`, no extra role configuration is needed.
-   If that role does not exist, create the following policies and attach them to the appropriate IAM roles in the master or member accounts.

**On the ServiceNow instance**

-   Configure the billing \(master\) account without a Discovery credential. It must use an Accessor account instead \(see [KB0957891](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB0957891)\). If Discovery already uses the Assume Role configuration, skip the knowledge article steps.

Role required: AWS Management Console administrator, and admin on the ServiceNow instance.

## About this task

AWS Security Token Service \(STS\) issues temporary credentials. This enables cross-account access without long-lived credentials.

## Procedure

1.  Log in to the AWS Management Console for the master account.

2.  Navigate to **Identity and Access Management \(IAM\)** &gt; **Policies** &gt; **Create Policy**.

3.  Create a policy with a descriptive name.

    You can create several individual policies and attach them to the assume role, or create one inline policy that holds all statements and attach it to the role. Replace &lt;S3BucketName&gt;, &lt;AWS Master Account ID&gt; and &lt;BillingReportName&gt; with your values.

    **Billing \(master account only\)**

    Example policy name: AICM-BillingS3Access.

    ```
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "BillingS3Access",
          "Effect": "Allow",
          "Action": [
            "s3:GetObject",
            "s3:GetObjectVersion",
            "s3:GetObjectTorrent",
            "s3:GetObjectTagging",
            "s3:ListBucket",
            "s3:ListBucketMultipartUploads",
            "s3:ListMultipartUploadParts"
          ],
          "Resource": [
            "arn:aws:s3:::<S3BucketName>/*",
            "arn:aws:s3:::<S3BucketName>",
            "arn:aws:s3:*:<AWS Master Account ID>:job/*"
          ]
        },
        {
          "Sid": "BillingAccess",
          "Effect": "Allow",
          "Action": [
            "s3:GetAccountPublicAccessBlock",
            "s3:ListAllMyBuckets",
            "s3:ListJobs"
          ],
          "Resource": "*"
        }
      ]
    }
    
    ```

    **Describe Report Definitions \(master account only\)**

    Example policy name: AICM-CURDefinitions.

    ```
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "DescribeCURDefinitions",
          "Effect": "Allow",
          "Action": "cur:DescribeReportDefinitions",
          "Resource": "<BillingReportName>"
        }
      ]
    }
    
    ```

    **AWS Cost Explorer and Forecast \(master and member accounts\)**

    Example policy name: AICM-CostExplorerAccess.

    ```
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "CostExplorerAccess",
          "Effect": "Allow",
          "Action": [
            "ce:GetCostAndUsage"
          ],
          "Resource": "*"
        }
      ]
    }
    ```

4.  Attach the policies to the Assume Role IAM role.

    1.  Navigate to **IAM** &gt; **Roles** and find the role used for access, for example `OrganizationAccountAccessRole`.

    2.  Select **Permissions**, then **Attach policies**.

    3.  Search for and select the policy you created.

    4.  Select **Add permissions**.

5.  Grant permission to assume the role.

    1.  Navigate to **Roles** and open `OrganizationAccountAccessRole`.

    2.  Select the **Trust relationships** tab, then **Edit trust policy**.

    3.  Verify the principal.

        Examples:

        -   On a member account:
            -   Principal Service: `ec2.amazonaws.com`
            -   Action: `sts:AssumeRole`
        -   On the the master account:
            -   Principal AWS set to the role ARN in the member account: `(arn:aws:iam::<member-account-number>:role/<assume-role-created-in-member-account>)`
            -   Action: `sts:AssumeRole`
6.  Select **Update policy**.


## Result

After the policies are attached, AI Cost Management can authenticate the AWS accounts with Assume Role and access billing, cost and resource data.

**Note:** With Assume Role, part of billing processing runs on the MID Server. The MID Server downloads the billing files from AWS and sends them to the instance as temporary attachments, which are deleted when the job completes. If the maximum attachment size is lower than the billing file size, billing is affected. Download concurrency is set on the AWS Assume Role Billing Download record in the Flow Launcher Job Configuration table \(sn\_cld\_intg\_core\_flow\_launcher\_job\_config\). The default of 2 is optimal, and an admin can set it to 1 if downloads are slow. See [KB0718101](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB0718101) for more information.

## What to do next

[Add an AWS service account](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/asset-management/add-an-aws-service-account.md)

