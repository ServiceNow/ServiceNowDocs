---
title: Create and publish price lists
description: Create a price list that defines the pricing for products and services in Sales Customer Relationship Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-create-price-list.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 4
breadcrumb: [Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create and publish price lists

Create a price list that defines the pricing for products and services in Sales Customer Relationship Management.

## Before you begin

Role required: sn\_csm\_pricing.pricelist\_administrator, sn\_csm\_pricing.pricelist\_manager

## About this task

You can create various types of price lists for your organization, such as price lists that are based on a standard currency or price lists that are based on a particular customer account. The first price list that you create for a specified currency is automatically set as the default price list. When you're creating a default price list, the start date must be either the current date or a date earlier than the current date. If you don’t want the price list as the default, deselect the **Default** option.

**Note:** When a product offering isn't in the price list on a quote, the offering is priced from the currency's default price list, and the line's **Price list** field still shows the quote's price list. This fallback doesn't apply to sales agreement price lists. An offering that's missing from a sales agreement price list isn't priced.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Pricing** &gt; **Price Lists.**

4.  Select **New**.

5.  In the Details tab, fill in the fields.

    Name, Code, Currency, and Start Date are required.

<table id="table_customer_order_form"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

Unique system-assigned number that identifies the price list.

</td></tr><tr><td>

Name

</td><td>

Name of the price list.

</td></tr><tr><td>

Code

</td><td>

System-generated alphanumeric number based on the price list name. Although the code is system-generated, you can edit it to represent any industry-specific product code.

</td></tr><tr><td>

Currency

</td><td>

Currency of the price list, for example USD for US dollars. Defaults to your session currency, or to the system reference currency if you don't have a session currency. Check the currency before you continue. After the price list has a price list line, you can't change the currency or the account.

</td></tr><tr><td>

Account

</td><td>

Optional. Account of the customer to which this price list applies.

</td></tr><tr><td>

Default

</td><td>

Option for setting this price list as the default price list with the specified Currency or for the specified Account.Only one default price list per account per currency is allowed. The first price list created for an account and currency is automatically set as the default.

The default price list for a currency is used when no account or sales agreement price list applies. The pricing engine also uses it to price any product offering that's missing from the selected price list, or when the selected price list is retired or archived.

</td></tr><tr><td>

Sales agreement

</td><td>

If you're using the Sales Agreement Management application and a sales agreement was created by an agent, the unique system-assigned number that identifies the sales agreement associated with this price list.

</td></tr><tr><td>

Description

</td><td>

Description of the price list.

</td></tr><tr><td>

State

</td><td>

Stage of the price list:-   **Draft**

New price list. You can change any field and add price list lines. After you add a line, you can't change the currency or account. You can delete a price list only in this state.

-   **Published**

Price list is available for pricing. You can't change the name, code, start date, currency, or account. You can still change the end date and description, and add price list lines. On an existing line, you can't change the product offering, unit of measure, base list price, code, or start date.

-   **Retired**

Price list is no longer active. You can't change the price list or its price list lines. Quotes that use a retired price list can't be repriced.

-   **Archived**

Price list is kept for history only. You can't change the price list or its price list lines. Quotes that use an archived price list can't be repriced.

-   **Copy In Progress**

Price list is a copy that's still being created. You can't change it until the copy finishes.

**Note:** A default price list cannot be deleted, retired, or archived.

</td></tr><tr><td>

Start Date

</td><td>

Starting date and time that the price list is effective. Select the Calendar icon \[Omitted image "field-calendar.png"\] Alt text: to choose the start date and time, then select **OK**. **Note:** If this is a default price list, the start date must be either the current date or a date that is earlier than the current date.

</td></tr><tr><td>

End Date

</td><td>

Ending date and time of the price list. Select the Calendar icon \[Omitted image "field-calendar.png"\] Alt text: to choose the end date and time, then select **OK**. After the ending time, the price list is no longer active. Leave this field empty for a price list with no end date.**Note:** If this is a default price list, the end date is ignored.

</td></tr></tbody>
</table>6.  Select **Save**.

    The price list is saved in the Draft state.

    If the price list isn't saved and the message `The Price List name, currency, and start date and end date combination should be unique.` is shown, another price list already uses the same name, currency, and effective dates. Change the name or the effective dates.

7.  Select **Publish**, and then select **Yes** to confirm.

    The price list state changes to Published. The Price List Lines tab opens for creating a price list line. After you publish, you can't change the name, code, start date, currency, or account. To stop using a price list, select **Retire**, and then select **Archive**.


## What to do next

[Create price list lines](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-price-list-line.md) for the price list.

**Note:** Before you retire or archive a price list, change open quotes to use another price list. If a quote uses a retired or archived price list, repricing the quote fails with the message `Reprice failed. Please try again.`

