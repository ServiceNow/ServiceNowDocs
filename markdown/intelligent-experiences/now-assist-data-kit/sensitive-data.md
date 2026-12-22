---
title: Find and cleanse sensitive data
description: Scan a dataset for personally identifiable information \(PII\) and other sensitive data, and cleanse the records that the scan finds.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/now-assist-data-kit/sensitive-data.html
release: australia
product: Now Assist Data Kit
classification: now-assist-data-kit
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 2
keywords: [sensitive data, PII, scan and cleanse, Vault service, Now Assist Data Kit]
breadcrumb: [Using AI Data Kit, AI Data Kit, Enable AI experiences]
---

# Find and cleanse sensitive data

Scan a dataset for personally identifiable information \(PII\) and other sensitive data, and cleanse the records that the scan finds.

## Before you begin

The following plugins must be active: Data Discovery \(sn\_data\_discovery\), Data Privacy \(sn\_dp\_store\_app\), and com.glide.data\_privacy. Activating them requires the admin role.

Role required: sn\_data\_kit.admin

## About this task

A dataset is scanned when it's created only if the **Scan for sensitive data and replace it before creating the dataset** check box in the Data governance section is selected. The check box is selected by default.

If you cleared the check box when you created the dataset, you can scan and cleanse it from the dataset page. You can scan a dataset more than once. Scan and cleanse are available only for Active datasets.

If you created the dataset with AI recast or the Vault service, **Scan data** and **Cleanse data** aren't available for the dataset. For a comparison of the recast options, see [Protecting sensitive data in datasets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-data-kit/protecting-sensitive-data.md).

By default, the scan finds sensitive data by matching patterns, such as email addresses, phone numbers, ID numbers, and credit card numbers. To find names, locations, and organizations, Named Entity Recognition \(NER\) must be entitled and set up in Data Privacy. .

Scanning and cleansing change only the records in the dataset. The source table doesn't change.

The scan results appear on the dataset's Data insights tab. For details, see [View data insights](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-data-kit/view-data-insights.md).

## Procedure

1.  Navigate to **All** &gt; **AI Data Kit** &gt; **Home**.

2.  In the An overview of your data assets section, on the **Datasets** tab, select the dataset.

3.  On the right side of the dataset page, select the **Scan and cleanse** icon.

    The icon is in the narrow bar along the right edge of the page. Point to it to see its name.

4.  On the **Scan data** tab, select **Scan data**.

    If the dataset has been scanned before, the **Scan status** shows the last scan. You can scan again, or go to the next step to review the results.

    If you edit a record after a scan, the scan is marked as out of date. Scan the dataset again. A new scan clears the record of any earlier cleanse.

5.  Select the **Data insights** tab, and review the number of records that contain sensitive data.

6.  In the scan and cleanse panel, on the **Cleanse data** tab, select **Cleanse data**.

    **Cleanse data** is available only after a scan finds sensitive data. You can't undo a cleanse.


## Result

The Data cleansing count on the Data insights tab shows the number of records that were cleansed.

