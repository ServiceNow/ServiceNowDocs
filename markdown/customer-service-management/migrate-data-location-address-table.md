---
title: Data migration from Location to Account Address table
description: Migrate your data from the Location table to the Account Address table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/migrate-data-location-address-table.html
release: brazil
topic_type: concept
last_updated: "2026-12-10"
reading_time_minutes: 1
breadcrumb: [Enhanced address data model for accounts, Configure accounts and contacts, Customer data, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Data migration from Location to Account Address table

Migrate your data from the Location table to the Account Address table.

In the earlier address model, a location record in the Location \[cmn\_location\] table can be linked to only one account. If another account needs the same address, a new location record must be created. This applies to child accounts in an account hierarchy that share an address for billing, shipping, quoting, or mailing.

The enhanced address data model adds the Account Address \[account\_address\_relationship\] table. Each record links an account to a location and stores the address type and whether it's the primary address, so several accounts can reuse the same location.

New instances use the enhanced address data model by default. On existing instances, adopting it is optional and can't be reversed. When you adopt it, the migration creates an Account Address record for each existing account location so that your current addresses continue to work. If you added custom columns for account-location attributes to the Location table, update them to use the Account Address table. Do the same for any customized scripts or views that use account locations.

Migrate data by following the steps provided in the Customer Service guided setup.

To access the guided setup, navigate to **Customer Service** &gt; **Administration** &gt; **Guided Setup** &gt; **Foundation Data** &gt; **Enable Enhanced Address Data Model for Accounts**.

**Note:** Review step 4 within the [Enable enhanced address model for accounts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/enable-enhanced-address-model.md) to get details on how to migrate data.

