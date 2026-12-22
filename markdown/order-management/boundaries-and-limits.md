---
title: Boundaries and limits
description: View a list of boundaries and limits in ServiceNow CPQ.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/boundaries-and-limits.html
release: brazil
topic_type: reference
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [ServiceNow CPQ, Configure, price, quote, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Boundaries and limits

View a list of boundaries and limits in ServiceNow CPQ.

## Blueprints

No documented limits apply to the number of fields, rules, or layouts associated with a blueprint.

## Product specifications

When a product offering is synced to create a blueprint, each product specification value, including the description, can be up to 2000 characters. If a value exceeds this limit, blueprint creation fails and the import shows errors such as `Error processing product picker file during blueprint import.` and `Could not deploy blueprint '<blueprint name>' due to import errors.`

**Note:** Until this behavior changes, keep product specification descriptions and other values at 2000 characters or fewer.

## Fields

Text fields: 2000 characters.

Picklist extensions: **ProductOrderNumber** accepts an integer up to 88 characters.

## Fields

Simple message actions: 256 characters.

Picklist fields display only 100 options in a drop-down list. Options not included in the list are still searchable by typing into the field.

Subfields that product picker can contain: 50.

## Sets

Each set can contain up to 2000 records. An error occurs if the **set.size** field exceeds 2000.

No hard limit exists on the number of fields that can be associated with a set. However, a practical threshold exists, beyond which runtime performance suffers. The threshold depends on several factors:

-   The number and complexity of rules running between fields on set index
-   The number of set records defined during configuration
-   The total number of fields shown in the UI

No simple guideline exists to determine this threshold for your implementation.

Set repeater indices that display on a layout: 50.

## Rules

Custom grouping: 2000 characters.

## Tables

Rows in a table: no practical limit.

Columns in a table: no practical limit.

Length of value stored in text-type column cell: 2000 characters.

Length of value stored in number-type column cell: For practical purposes, no limit.

## ProductList object

ProductList.orderNumber: 28 digits.

## Scripting and enrichments

Lookup: returns a maximum of 10,000 rows from a managed table.

Advanced rules and enrichments are limited to 50,000 characters.

## Matrix Loader

ZIP files over 75 MB cannot be imported.

## Layout Wizard

500 fields can be automatically loaded when the Layout Wizard is initialized. Additional fields must be added manually via the **Add Field** menu.

**Parent Topic:**[ServiceNow CPQ reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown)

