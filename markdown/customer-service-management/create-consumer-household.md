---
title: Create or update a household
description: Create or update a household.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/create-consumer-household.html
release: brazil
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 1
breadcrumb: [Configuring households, Customer data, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create or update a household

Create or update a household.

## Before you begin

Role required: One of the following roles:

-   sn\_crm\_consumer\_data\_manager
-   sn\_crm\_household\_data\_manager
-   sn\_crm\_household\_relationship\_data\_manager
-   sn\_crm\_consumer\_relationship\_data\_manager
-   sn\_crm\_foundation\_data\_manager
-   sn\_crm\_foundation\_admin
-   sn\_customerservice\_manager
-   admin

## About this task

A household is made up of a group of consumers who live at a common address and share products and services. A household can have a designated head of household and multiple current members. The head of household has access to all the cases and information for the other household members.

Users with the Household Data Manager \(sn\_crm\_household\_data\_manager\) or Household Writer \(sn\_csm\_household.writer\) role can create and update a household. Users with the admin, sn\_crm\_foundation\_admin, or sn\_customerservice\_manager role can delete a household. When a household is deleted, its household member records, household member relationships, and household team members are also deleted. The consumers, cases, sold products, install base items, contracts, and entitlements that referred to the household stay, and their Household field is cleared.

If you set the head of household when you create the household, a household member record is created automatically for that consumer.

## Procedure

1.  Navigate to **All** &gt; **Customer Service** &gt; **Customer** &gt; **Households**.

2.  Select **New** on the Households list.

3.  Fill in the fields on the [Household](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/data-model-household-form.md) form.

4.  Select **Submit**.

    The household is added to the Households list.


**Related topics**  


[Configuring households](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/configure-households.md)

[Service Model Foundation relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-data-model-relationships.md)

