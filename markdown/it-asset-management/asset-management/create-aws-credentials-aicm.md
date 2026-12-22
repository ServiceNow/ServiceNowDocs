---
title: Create AWS credentials
description: Create credentials in the AWS Management Console to specify the credentials of the user that AI Cost Management uses to access the AWS account.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/asset-management/create-aws-credentials-aicm.html
release: brazil
product: Asset Management
classification: asset-management
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 3
breadcrumb: [Authenticate to AWS, Add an AWS integration, Integrating with AI providers, Configure, AI Cost Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create AWS credentials

Create credentials in the AWS Management Console to specify the credentials of the user that AI Cost Management uses to access the AWS account.

## Before you begin

Know how AWS policies work. If you use IAM, know how to create an IAM user and set up a user policy.

Role required: AWS Management Console administrator in AWS and admin in the ServiceNow instance.

## Procedure

1.  Create AWS credentials in the AWS Management Console to specify the credentials of the user that AI Cost Management uses to access the AWS account.

    1.  In the AWS Management Console, enter `IAM` in the AWS services search box to open Identity and Access Management \(IAM\).

    2.  On the IAM Resources portal, select **Users**.

    3.  Select **Add user**.

    4.  On the **Details** page, configure the user settings and select **Next**:

        -   **User name**: a name for the programmatic user, for example `servicenowcloud`.
        -   **Access type**: Programmatic access.
    5.  On the **Permissions** page, configure the following and select **Next**:

        -   **Set permissions**: Attach existing policies directly.
        -   **Attach one or more policies**: select the appropriate policy. The AdministratorAccess policy has the most powerful permission level, including permission to provision cloud resources. You may prefer to create a policy, or combine several, to grant only the level of access you need. See Step 2 for more information.
    6.  On the **Review** page, verify your selections and select **Create user**.

    7.  On the **Complete** page, select **Download .csv**.

        The file contains the user name, Access key ID and Secret access key. Verify the file was created and store it securely. These values can't be recovered, and you will need them in Step 3.

2.  Create an AWS IAM user policy profile that enables access to AWS data.

    This task creates an AWS IAM user policy and configures credentials-based authentication. To use Assume Role authentication instead, follow Option B.

    Use an auto-generated access key. You need the key details when you configure AWS credentials in the instance in Step 3.

    1.  Log in to the AWS Management Console and create a user in IAM.

    2.  Save the **Access Key ID** and **Secret Access Key**.

    3.  Grant permissions in one of two ways:

        -   Grant administrator access by attaching the **AdministratorAccess** policy to the user
        -   Create an IAM policy with a descriptive name, using the JSON for each operation as shown in the following example. Replace the placeholders `<S3BucketName>`, `<AWS Master Account ID>`, and `<BillingReportName>` with your values.
        **Billing**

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

        **Describe Report Definitions**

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

        **AWS Cost Explorer**

        Attach this policy to the IAM user that accesses billing data on the service account.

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

3.  Create a record of AWS credentials in ServiceNow.

    1.  Navigate to **Connections &amp; Credentials** &gt; **Credentials**.

    2.  Select **New**.

    3.  Select **AWS Credentials**.

    4.  Fill in the form.

        |Field|Description|
        |-----|-----------|
        |**Name**|A unique, descriptive name for the AWS credentials.|
        |**Active**|Option to use the credential.|
        |**Access Key ID**|The Access key ID generated in the AWS Management Console.|
        |**Secret Access Key**|The Secret access key generated in the AWS Management Console.|

    5.  Select **Save**.


## What to do next

[Add an AWS service account](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/asset-management/add-an-aws-service-account.md)

