---
title: Context rules and pricing matrices
description: Set up product eligibility, price adjustments, and transaction defaults without writing code by defining rules in matrices that read and set transaction data.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/context-rules-matrix-framework.html
release: brazil
topic_type: concept
last_updated: "2026-11-24"
reading_time_minutes: 2
keywords: [context variable, context type, matrix type, rule matrix]
breadcrumb: [Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Context rules and pricing matrices

Set up product eligibility, price adjustments, and transaction defaults without writing code by defining rules in matrices that read and set transaction data.

## Context types and context variables

A context variable holds a piece of transaction data that rules can evaluate or set, such as the account, the product offering, or the unit margin amount. Each context variable belongs to a context type, which identifies the part of the transaction it comes from:

-   Transaction Header and Transaction Line, for header and line data.
-   Across Lines, for data evaluated across all lines in the transaction.
-   Line Pricing Adjustments, Attribute Adjustment, Characteristic, and Covered Products, for data nested under a line.
-   Related Party and LineItems Related Party, for parties related to the header or a line.
-   Transaction line ramp, for ramp data.

A context variable is either an input, which a rule evaluates, or an output, which a rule sets. Its value comes from a field mapping or a script. To add your own, see [Create a custom context variable](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-context-variable.md).

## Matrix types, inputs, and outputs

A matrix type defines one kind of rule. Its matrix inputs are the context variables the rule evaluates, each with a default operator such as equals, contains, or between. Its matrix outputs are the context variables the rule sets. Each matrix type also limits which context types its variables can come from. All the matrix types are system defined.

|Matrix type|Use|Multiple published matrices allowed|
|-----------|---|-----------------------------------|
|Standard Price Adjustment|Price adjustments on transaction lines, based on any context variable.|Yes|
|Configuration Component Price Adjustment|Price adjustments on component product offerings, based on the parent configuration product offering.|Yes|
|Derived Pricing Matrix|Rules that derive the price of a dependent product from a source product.|Yes|
|Delta Price Treatment matrix|How transaction lines are priced during an amendment.|Yes|
|Product Offering Eligibility|Eligibility for product offerings.|No|
|Product Offering Catalog Eligibility|Eligibility for product offering catalogs.|No|
|Product Offering Category Eligibility|Eligibility for product offering categories.|No|
|Price List Defaulting|Default price list on transaction headers.|No|
|Cost Book Defaulting|Default cost book on transaction headers.|No|
|Price Increase Defaulting|Default annual percentage increase or renewal percentage on transaction headers.|No|

## Rule matrices and versions

A rule matrix is a set of rules of one matrix type, stored as rows in a decision table. Its Rule selection criteria decide whether only one matching row applies \(Single\) or every matching row applies \(All applicable\).

Each rule matrix has versions. A version starts as a draft, becomes active when published, and is retired when a newer version replaces it. To change a published matrix, create a new version. See [Create a matrix version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-matrix-versions.md).

