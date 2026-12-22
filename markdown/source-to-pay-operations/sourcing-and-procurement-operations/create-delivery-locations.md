---
title: Add delivery locations
description: Add the address that can be selected by the user to have the product delivered. You can add multiple delivery locations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/sourcing-and-procurement-operations/create-delivery-locations.html
release: brazil
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-10-15"
reading_time_minutes: 1
breadcrumb: [Set up master data, Configure, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Add delivery locations

Add the address that can be selected by the user to have the product delivered. You can add multiple delivery locations.

## About this task

\[Omitted video\] Description: Shows how to add a delivery location.

## Before you begin

Role required: sn\_shop.shopping\_hub\_admin

## Procedure

1.  Navigate to **All** &gt; **Sourcing and Purchasing Automation** &gt; **Primary Data**.

2.  Select **Delivery Locations**.

3.  Select **New**.

4.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Address|Displays the value of the combination of recipients name and location details.|
    |Shopper|The logged-in user who saved this address.|
    |Recipient|The user who is the recipient of this address.|
    |User default location|Determines whether this is user's default location or not.|
    |User saved location|Indicates that the user saved the address to be used for future purchases.|
    |Address verification|Indicates that this delivery address is a valid shippable location.|
    |Address approval|Indicates that this delivery address can be used for user purchases.|
    |Location Details|
    |Location|The common location used for integration with third-party systems.|
    |Work address|The address of the office location.|
    |Street|The street address of the delivery location.|
    |City|The city of the delivery location.|
    |State / Province|The state of the delivery location.|
    |Zip / Postal code|The zip code of the delivery location.|
    |Country|The country of the delivery location.|

5.  Select **Submit**.

    \[Omitted image "add\_delivery\_location.png"\] Alt text: Delivery location.


## What to do next

**Note:** Duplicate delivery locations are not validated. When a shopper adds a new address in Shopping Hub, the system does not check whether the same address already exists, so the same address can be saved more than once. When a shopper selects an office location, the system reuses the existing delivery location for the same office, recipient, and shopper instead of creating another one.

**Parent Topic:**[Setting up primary data for ShoppingHub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/set-up-master-data-shopping-hub.md)

