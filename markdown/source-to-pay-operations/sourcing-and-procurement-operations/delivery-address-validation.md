---
title: Delivery address suggestions
description: Improve your shopper experience with filling in a new address location through type-ahead and auto-fill, in the Deliver to somewhere else form​. You can further use the StreetService script to integrate with an Address Verification Service \(AVS\) of your choice to get enhanced address suggestions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/delivery-address-validation.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Select a delivery location, Complete your checkout, Using Shopping Hub, Use, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Delivery address suggestions

Improve your shopper experience with filling in a new address location through type-ahead and auto-fill, in the Deliver to somewhere else form​. You can further use the StreetService script to integrate with an Address Verification Service \(AVS\) of your choice to get enhanced address suggestions.

This reduces the manual effort in entering each data point in an address, prevents user entered data errors, and allows you to store cleaner delivery address location records. It also helps your Procurement Specialists to easily view and complete delivery address validation-related tasks​.

You can also enable your admins to easily implement their own address validation services to render address suggestions when shoppers are filling out a new address location. You can either import an XML file or select **Insert and stay** on the StreetService script to integrate with a third-party AVS in your instance. Ensure that you are in the Source-to-Pay Common Architecture scope when importing the XML file or making changes to the StreetService script. You can also import the XML file by selecting any table, selecting and holding \(or right-clicking\) the table header, and selecting **Import XML**. Provide your own API keys and endpoints for the AVS of your choice within the StreetService script.

**Note:** If you do not have an AVS set up at your end, this feature prompts you with address suggestions from your saved and office locations.

**Parent Topic:**[Select a delivery location](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/select-delivery-location.md)

