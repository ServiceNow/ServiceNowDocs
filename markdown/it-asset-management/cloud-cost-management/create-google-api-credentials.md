---
title: Create Google API credentials
description: To access data securely on your provider account, the Discovery process must be present with appropriate credentials.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/cloud-cost-management/create-google-api-credentials.html
release: brazil
product: Cloud Cost Management
classification: cloud-cost-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Set up access to Google Cloud billing and usage data, Configure Cloud Cost Management for Google Cloud, Configure, Cloud Cost Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create Google API credentials

To access data securely on your provider account, the Discovery process must be present with appropriate credentials.

## Before you begin

Role required: discovery\_admin

## Procedure

1.  In Cloud Cost Management, navigate to **Cloud Cost Management Workspace** &gt; **Operations** &gt; **Administration** &gt; **Credentials**.

2.  Select **Google API credentials**.

3.  Select **New**.

4.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Unique and descriptive name for the Google Cloud credentials.|
    |Active|Option to enable the credentials for use.|
    |Type|Provider name, GCP.|
    |Applies to|Indicates the MID Servers. If all, type All MID Servers.|
    |EMail|Billing service account email.|
    |Secret Key|Secret key that you generated on the Google Cloud Console. For more information, see [Set up and configure billing data export in Google Cloud](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/cloud-cost-management/create-gcp-service-account.md).|

5.  Select **Save**.


**Related topics**  


[Cloud credentials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/r_CloudManagementCredentialsForm.md)

