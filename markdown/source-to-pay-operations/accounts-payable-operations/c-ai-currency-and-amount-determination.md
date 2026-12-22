---
title: AI-based currency and amount determination
description: AI-based currency and amount determination identifies the correct currency code and numeric value on an invoice. It handles missing or ambiguous currency symbols and amount formats that vary by locale.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/c-ai-currency-and-amount-determination.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: concept
last_updated: "2026-12-02"
reading_time_minutes: 3
keywords: [currency extraction, amount format, locale, currency validation]
breadcrumb: [Accounts Payable Invoicing AI Specialist, Explore, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# AI-based currency and amount determination

AI-based currency and amount determination identifies the correct currency code and numeric value on an invoice. It handles missing or ambiguous currency symbols and amount formats that vary by locale.

Invoices from different countries show currencies and numbers in different ways. A dollar sign can mean USD, CAD, or AUD. The same amount can appear as 1.234,56 or 1,234.56. When extraction misreads the currency or amount, purchase order and invoice lines don't match, and your AP team corrects the invoice by hand.

The AI skill determines the currency code and the numeric value together, so that the amount field holds one correct value.

## How the AI skill identifies the locale

The AI skill derives one locale profile for the invoice and applies it to every currency, date, and amount. For each setting, it uses the first of the following sources that identifies the setting:

1.  Formatting on the invoice itself. Examples include:
    -   A day value above 12
    -   A date that starts with a four-digit year
    -   An amount that uses both a decimal and a grouping separator
    -   A currency code or symbol
2.  Supplier jurisdiction, such as the format of the supplier tax ID, the country prefix of the SWIFT code, the remit-to country, or the supplier bank.
3.  Buyer jurisdiction, from the bill-to country and then the ship-to country.
4.  Document conventions, such as the language of the labels and the order of the address lines.

A currency that is printed on the invoice takes precedence over a currency inferred from the supplier or buyer jurisdiction. The AI skill doesn't infer a currency from the supplier name, the invoice language, or the product descriptions. It standardizes the currency to an ISO 4217 code.

If none of these sources identifies a setting, the AI skill treats an ambiguous date as day-month-year. It resolves an ambiguous amount from the arithmetic of the invoice, and leaves the amount empty if the arithmetic doesn't resolve it.

## Amount formats the AI skill resolves

|Format on the invoice|How the AI skill resolves it|
|---------------------|----------------------------|
|`1.234,56` or `1,234.56`|Because the amount uses both separators, the format itself shows which separator is the decimal separator. The locale isn't needed.|
|`1,300`|Uses the locale profile to decide whether the value is 1.30 or 1300. If no source identifies the locale, the AI skill resolves the value from the arithmetic of the invoice, or leaves it empty.|
|`1 200`|Treats the space as a thousands separator.|

## Currency validation exception

The Invoice currency and amounts validation exception checks the currency of PO invoices, non-PO invoices, and credit memos. The exception is raised when any of the following is true:

-   The invoice currency doesn't match the currency of the purchase order.
-   For a credit memo without a purchase order, the currency is missing or doesn't match the currency of the original invoice.
-   The currency on the invoice header doesn't match the currency of one or more invoice lines.

The exception records the reason, for example `Invoice currency doesn't match the PO currency.` An AP specialist reviews the exception. The exception can't be bypassed.

## Header and line amounts

The AI skill applies the same locale profile to header-level and line-level amounts. When the AI skill can't resolve a value to a single, unambiguous value, it leaves the field empty instead of guessing.

For the AI agent that normalizes extracted currency, date, and amount values, see [AI agents for invoice processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/c-ai-agentic-invoice-processing.md).

