---
title: Grant access to an IAM \(Identity and Access Management\) role
description: Grant a ServiceNow user the required permissions to complete the Conversational Integration with Amazon Connect on the AWS Console.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/yokohama/conversational-interfaces/virtual-agent/create-user-assign-roles.html
release: yokohama
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2025-01-30"
reading_time_minutes: 1
breadcrumb: [Configuring your AWS account for use with Conversational IVR, Integrating Virtual Agent with Conversational IVR, Integrating Virtual Agent with Voice channels, Integrating Virtual Agent with other channels, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Grant access to an IAM \(Identity and Access Management\) role

Grant a ServiceNow user the required permissions to complete the Conversational Integration with Amazon Connect on the AWS Console.

## Before you begin

Role required: admin

## Procedure

1.  Log in to your AWS \(Amazon Web Services\) account and search for **IAM**.

2.  Navigate to **Users**.

3.  Click **Add users**, provide the **User name**, and click **Next**.

4.  On the Set permissions page, under Permissions options, select **Attach policies directly** and select the following permissions:

    -   AWSLambdaExecute
    -   AmazonConnect\_FullAccess
    -   AmazonS3FullAccess
    **Note:** You can search and select the attachments at the **Permissions policies** search bar.\[Omitted image "ivr-attach-policies-iam-user.png"\] Alt text: Attach policies to the IAM user for configuring IVR.

5.  After selecting the required roles, click **Next**.

6.  Click **Create user**.


