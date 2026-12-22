---
title: Linking, delinking, and link conversion conditions
description: Several conditions can enable or disable you from linking, delinking, and hard or soft-linking records in Lead-to-Cash Process Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/order-management/conditions-link-delink-toggle-records.html
release: australia
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Lead-to-Cash Process Management, Order operations apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Linking, delinking, and link conversion conditions

Several conditions can enable or disable you from linking, delinking, and hard or soft-linking records in Lead-to-Cash Process Management.

## Difference between hard and soft-linked nodes

Links can be toggled between hard and soft types based on whether they need to be actively monitored.

-   **Hard-linked nodes**

    A hard link is an active monitoring connection established by the sales process manager. When a record is hard linked, it’s actively tracked, and its emails and tasks are consolidated and visible in the sales process record. Hard links are represented by solid lines in the node map.

-   **Soft-linked nodes**

    A soft link is a passive connection based on database relationships. Records that are soft linked aren’t actively monitored by the sales process manager, and their emails and tasks aren’t consolidated in the sales process record. Soft links are represented by dotted lines in the node map.


## Conditions for linking and delinking records

Linking records: You can link records to all hard-linked nodes, including those records that are converted from soft links to hard links.

Delinking records: You can delink only hard-linked records and they must meet either of the following conditions:

-   The target node was added using the Link Records flow
-   The target node is a top-level entity

## Conditions for converting link types

Hard links cannot be converted to soft links if they meet the following conditions:

-   The target node was added using the Link Record flow.
-   The target node has immediate hard-linked child nodes but only one hard-linked source node.

Soft links can be converted to hard links only if the source node has at least one hard-linked record.

**Parent Topic:**[Using Lead-to-Cash Process Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/using-lead-cash-process-management.md)

**Related topics**  


[Configuring Lead-to-Cash Process Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/configuring-lead-cash-process-management.md)

[Lead-to-Cash Process Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/explore-lead-cash-process-management.md)

