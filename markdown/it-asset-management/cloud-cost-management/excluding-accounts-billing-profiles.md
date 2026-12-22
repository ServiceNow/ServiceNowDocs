---
title: Excluding accounts and billing profiles from billing
description: You can exclude specific cloud accounts from billing data by adding their IDs to system properties. Excluded accounts don't appear in cost reports.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/cloud-cost-management/excluding-accounts-billing-profiles.html
release: australia
product: Cloud Cost Management
classification: cloud-cost-management
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 1
breadcrumb: [Use, Cloud Cost Management, IT Asset Management, Asset Management]
---

# Excluding accounts and billing profiles from billing

You can exclude specific cloud accounts from billing data by adding their IDs to system properties. Excluded accounts don't appear in cost reports.

When Cloud Cost Management processes your monthly bill, it can ignore the accounts and billing profiles that you list. Excluded data is removed while the bill is read, so it isn't stored. Spend reports built from these tables don't include this excluded data. For this reason, totals in Cloud Cost Management differ from your provider invoice by the amount for the excluded accounts.

Excluded data is left out of:

-   Provider cost and usage tables for AWS, Azure, and Google Cloud
-   Daily and Monthly Aggregated Cost tables
-   Tags, resource-level data, and Azure billing profiles built from the bill

**Note:** Excluding an account doesn't delete its service account record.

## Exclusion properties

|Property|What you list|Applies to|
|--------|-------------|----------|
|sn\_clin\_core.service\_account\_id\_exclusion\_list|AWS account IDs, Azure subscription IDs and Google project IDs|AWS, Azure, Google|
|sn\_clin\_core.billing\_profileId\_exclusion\_list|Azure billing profile IDs|Azure MCA|

Format and matching rules:

-   Enter a comma-separated list. Spaces and surrounding quotes are ignored.
-   Matching isn't case sensitive.
-   Each entry must match the whole ID. Partial IDs and wildcards aren't supported.
-   One list covers all three providers. An ID is matched only against the provider it belongs to. For example, 123456789012, 11111111-2222-3333-4444-555555555555, my-gcp-project-id

|Cloud provider|Value|Location|
|--------------|-----|--------|
|AWS|The 12-digit member \(usage\) account ID|AWS Organizations &gt;&gt; Accounts|
|Azure|The Subscription ID \(a GUID\)|Azure portal &gt;&gt; Subscriptions|
|Google Cloud|The Project ID \(text\) and not the project number|Google Cloud console &gt;&gt; Project selector|
|Azure MCA|The Billing profile ID|Azure portal &gt;&gt; Cost Management + Billing &gt;&gt; Billing profiles|

-   **[Set up billing exclusion properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/cloud-cost-management/setup-billing-exclusion-properties.md)**  
Add the accounts and billing profiles to exclude from billing by creating or editing system properties.

**Parent Topic:**[Using Cloud Cost Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/cloud-cost-management/using-cloud-insights.md)

**Related topics**  


[Set up billing exclusion properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/cloud-cost-management/setup-billing-exclusion-properties.md)

