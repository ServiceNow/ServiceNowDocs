---
title: ServiceNow Quote Experience use case: Apply parent line discounts to child lines
description: ServiceNow Quote Experience can help manage transactions whose configurable products have many child and grandchild transaction line items.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/order-management/transaction-manager-use-case-apply-parent-line-discounts-to-child-lines.html
release: australia
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [ServiceNow Quote Experience: Use cases, ServiceNow CPQ, Configure, price, quote, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# ServiceNow Quote Experience use case: Apply parent line discounts to child lines

ServiceNow Quote Experience can help manage transactions whose configurable products have many child and grandchild transaction line items.

A single transaction may include multiple configurable products, and each configurable product may have more than 100 child, grandchild, or other descendant transaction line items.

Discounting at the transaction header level could apply a uniform discount across all products and transaction line items. Conversely, applying discounts at the transaction line-level lets you discount individual products and lines at different rates. However, for a product with many descendant line items, this may become burdensome.

Using the `.parent` system field enables the look up of a parent line-item field, which can then be applied to only the child lines of that product. For example, a picklist can be used at the header level to designate the discounting method to apply.

\[Omitted image "cpq-txn-mgr-use-case-apply-line-discounts-1.png"\] Alt text: Discounting at the transaction header

When **Parent Line Discounting** is selected, a rule sets the descendant line’s discount field equal to that of its parent line.

\[Omitted image "cpq-txn-mgr-use-case-apply-line-discounts-2.png"\] Alt text: Discounting at the transaction header

**Parent Topic:**[ServiceNow Quote Experience: Use cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/transaction-manager-use-cases.md)

