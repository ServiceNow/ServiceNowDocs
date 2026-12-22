---
title: Protecting sensitive data in datasets
description: Recast personally identifiable information \(PII\) and other sensitive data in a dataset so that you can evaluate skills without exposing the original values.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/now-assist-data-kit/protecting-sensitive-data.html
release: australia
product: Now Assist Data Kit
classification: now-assist-data-kit
topic_type: concept
last_updated: "2026-12-11"
reading_time_minutes: 7
keywords: [recast, AI recast, Vault service, sensitive data, PII, Now Assist Data Kit]
breadcrumb: [Using AI Data Kit, AI Data Kit, Enable AI experiences]
---

# Protecting sensitive data in datasets

Recast personally identifiable information \(PII\) and other sensitive data in a dataset so that you can evaluate skills without exposing the original values.

Datasets can contain details about real people, such as names, email addresses, and phone numbers. Recasting can replace those details with substitute values before you use a dataset to evaluate a skill.

AI Data Kit offers two recast options: AI recast and the Vault service. You choose an option in the Data governance section when you create a dataset. For the steps, see [Add a dataset from an instance table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-data-kit/add-dataset-instance-table.md) or [Add a dataset from a file](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-data-kit/add-dataset-file.md).

**Warning:** Recasting changes only the records in the dataset. The records in the source table don't change.

## Recast options

|Consideration|AI recast|Vault service|
|-------------|---------|-------------|
|How it works|A large language model \(LLM\) finds sensitive data, including details inside free-text fields. It replaces the data with realistic substitutes. A separate LLM scores each recast record.|The scan and anonymization in [Data Privacy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/privacy-landing-page.md) find sensitive data and replace it. You choose what gets anonymized in your Data Privacy settings.|
|What it finds|Names, email addresses, phone numbers, and other types of personal data. For the list, see [Sensitive data that AI recast finds](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-data-kit/protecting-sensitive-data.md).|Patterns such as email addresses, phone numbers, ID numbers, and credit card numbers. Finding names, locations, and organizations requires Named Entity Recognition \(NER\).|
|Data sources|Instance tables|Instance tables, and files that you import from your computer|
|When you can use it|Only when you create the dataset|When you create the dataset, or afterward by scanning and cleansing the dataset|
|Requirements|The AI Data Recast application installs with AI Data Kit and provides AI recast. You don't install it separately. Three AI Data Kit skills must be active. For details, see [Activate AI Data Kit skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-data-kit/activate-data-kit-skills.md).|The Data Privacy plugins. If they aren't installed, the Vault service option doesn't appear. For the list, see [Find and cleanse sensitive data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-data-kit/sensitive-data.md). Finding names also requires an NER entitlement and setup in Data Privacy.|

AI recast uses three assists per record, which covers recasting and scoring. You can recast up to 10,000 records.

AI recast doesn't use the Data Privacy classifications or policies on your instance. You can't choose which types of data it recasts.

## Sensitive data that AI recast finds

AI recast finds and replaces the following types of data:

-   People's names
-   Email addresses and email usernames
-   User IDs
-   Addresses, such as places and locations
-   Phone numbers
-   IP addresses
-   URLs and image links

AI recast also finds some of the identifiers in the default data patterns for Data Discovery. It doesn't find every type of sensitive data, so review the dataset for any other sensitive data before you use it.

## How AI recast replaces values

Within a record, AI recast replaces each sensitive value with the same substitute every time that the value appears. Across records, the substitutes aren't consistent, so the same person in two records gets a different substitute in each record.

AI recast doesn't recast reference fields. In a recast dataset, a reference field shows the sys\_id of the referenced record instead of its display value. Data collections that you export from recast datasets also contain the sys\_ids. Datasets that you don't create with AI recast show display values.

**Warning:** Reference fields keep the original sys\_ids. Anyone who can read the referenced table can look up the original record, such as the user that a record refers to. This applies on the source instance and on any other instance that contains the same records.

## What happens while a dataset is recast

While the dataset is created and recast:

-   The dataset page shows that creation is in progress.
-   The **Activity** panel on the dataset shows a note for each stage of recasting, including any errors.

When the dataset is Active, AI recast scores each record that it recast. A banner on the dataset shows the progress. Until scoring finishes, the actions on the dataset aren't available, and you can't archive or delete the dataset. To stop scoring, select **Cancel scoring** in the banner.

The **Recast accuracy** column on the dataset shows the status of each record.

|Status|Description|
|------|-----------|
|**Recast failed**|AI recast couldn't recast the record. The record keeps its original values.|
|**Not yet scored**|The record was recast and is waiting to be scored.|
|A percentage|The record was recast and scored. The percentage shows how much of the sensitive data that the scoring found in the record was replaced. A higher percentage is better.|
|**Couldn't score**|The record was recast, but scoring failed.|
|**Score not available**|The record was recast, but scoring was canceled before the record was scored, or someone edited the record. Editing a record clears its score.|

After scoring, banners on the dataset show how many records failed recasting, and how many need review because their recast accuracy is below the threshold. The **Activity** panel also shows how many records weren't recast, and the average score.

**Warning:** Records with the **Recast failed** status contain the original values, including any sensitive data. Records with a recast accuracy below the threshold might still contain sensitive values. A score of 100% doesn't guarantee that a record has no sensitive data, because scoring can also miss it. Review these records before you use the dataset in an evaluation, add it to a data collection, or push it to another instance.

If recasting fails for the whole dataset, the dataset state changes to Error, and the **Activity** panel shows the reason.

For the Vault service, the scan and the cleanse run as a single step. You can't review what the scan finds before the data is cleansed.

## After the dataset is created

-   If you created the dataset with AI recast or the Vault service, **Scan data** and **Cleanse data** aren't available for the dataset.
-   If you didn't recast the dataset when you created it, you can still scan and cleanse it. For details, see [Find and cleanse sensitive data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-data-kit/sensitive-data.md).
-   You can't use AI recast on a dataset that already exists.
-   Data insights aren't available for datasets that you create with AI recast.
-   You can push a dataset that you create with AI recast to another instance. Push to instance isn't available for other datasets. For details, see [Push a dataset to another instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-data-kit/push-dataset-instance.md).

## Using recast production data on another instance

You can recast production data and use it on a non-production instance:

1.  On the production instance, create a dataset from an instance table with AI recast. For details, see [Add a dataset from an instance table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-data-kit/add-dataset-instance-table.md).
2.  Review the records that failed recasting or that need review.
3.  Push the dataset to the non-production instance. For details, see [Push a dataset to another instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-data-kit/push-dataset-instance.md).
4.  On the non-production instance, add the records to instance tables. For details, see [Add dataset records to an instance table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-data-kit/add-records-to-table.md).

The push keeps the original sys\_ids. To keep the references between records, add the referenced records first, with their original sys\_ids. For example, add the user records before you add the incidents that are assigned to those users.

