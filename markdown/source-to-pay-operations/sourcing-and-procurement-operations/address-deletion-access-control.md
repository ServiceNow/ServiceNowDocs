---
title: Address deletion permissions
description: Delivery addresses can be deleted only by the user who saved them or by a delegated shopper acting on behalf of that user.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/sourcing-and-procurement-operations/address-deletion-access-control.html
release: brazil
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: reference
last_updated: "2026-12-22"
reading_time_minutes: 2
keywords: [address deletion, permissions to delete address, delegated shopper, saved addresses]
breadcrumb: [Reference, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Address deletion permissions

Delivery addresses can be deleted only by the user who saved them or by a delegated shopper acting on behalf of that user.

## Who can delete a delivery address

|User|Can delete a saved address|Role required|
|----|--------------------------|-------------|
|The user who saved the address|Yes|**sn\_shop.shopper**|
|A user shopping on behalf of the address owner \(Shop As\)|Yes|**sn\_shop.shopper**|
|Any other user, including administrators|No|Not applicable|

**Warning:** Administrators who did not save an address cannot delete it from the saved addresses list.

**Parent Topic:**[Sourcing and Procurement Operations reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/spo-reference.md)

**Related topics**  


[Base system procurement case type reference]()

[Create New Pipeline Project form]()

[Pipeline project record tabs and UI actions]()

[Savings opportunity fields]()

[Purchase requisition, purchase order, and sourcing request states]()

[Purchase requisition state model]()

[Purchase order state model]()

[SPO and Asset Management data model mappings]()

[Primary data tables for Sourcing and Procurement Operations]()

[Domain separation and Sourcing and Procurement Operations]()

[Sourcing and Procurement Operations glossary]()

