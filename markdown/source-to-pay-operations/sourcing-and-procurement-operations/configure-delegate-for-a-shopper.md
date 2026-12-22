---
title: Configure delegate for a shopper
description: Configure your employees as delegates to shop on behalf of someone else. For these employees, the Shopping as option is available on the Shopping Hub homepage to shop as a delegate.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/configure-delegate-for-a-shopper.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-11-20"
reading_time_minutes: 3
breadcrumb: [Set up master data, Configure, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Configure delegate for a shopper

Configure your employees as delegates to shop on behalf of someone else. For these employees, the **Shopping as** option is available on the Shopping Hub homepage to shop as a delegate.

## Before you begin

Role required: admin

## About this task

When shopping as a delegate, the user can see the previous purchases and top supplier preferences of the delegate. The user can place orders and request pricing for the catalog and non-catalog items on Shopping Hub on the behalf of the delegate.

For example, if Jo Sparks is shopping on behalf of a business owner Alan Edwards, Jo selects Alan Edwards from the **Shopping as** option. The scope of products available for purchase on Shopping Hub is then based on Alan Edwards' permissions and not Jo's. For all purchases that Jo submits on behalf of Alan, Alan Edwards is listed in the **Business Owner** field and Jo is listed in the **Submitted by** field.

When you shop as a user, Shopping Hub applies that user's shopping controls, available categories and suppliers, punchout suppliers, default delivery location, and currency.

With appropriate delegate properties, Jo can also view and act on the to-dos and approvals on behalf of Alan.

**Note:** You can configure delegates to shop on your behalf only from Shopping Hub, and not from Employee Center.

## Procedure

1.  Navigate to **All** &gt; **User Administration** &gt; **Delegates**.

2.  Select **New**.

3.  On the form, fill in the fields.

<table id="table_jzh_251_hlb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

User

</td><td>

The employee who the shopper can delegate as. For example, Alan Edwards.

</td></tr><tr><td>

Delegate

</td><td>

The employee who can shop on behalf of the user. For example, Jo Sparks.

</td></tr><tr><td>

Starts

</td><td>

The date from which the shopper can delegate. The user appears in the **Shopping as** list from the start of this date.

</td></tr><tr><td>

Ends

</td><td>

The date at which the shopper stops being the delegate. The user stays in the **Shopping as** list until the end of this date.

</td></tr><tr><td>

Shopping as

</td><td>

Indicates if the user can shop as the selected delegate on Shopping Hub. Ensure to select this check box.This field is visible only in the purchasing view.

The user appears in the **Shopping as** list when this check box is selected, the current date is between **Starts** and **Ends**, and the user is active.

</td></tr><tr><td>

Approvals

</td><td>

Indicates if the user can have the delegate authority for approvals.Configure an approval rule for a delegate to ensure that the business owner has better visibility into the request before approval. For more information, see [Configure approval rule for a delegate](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/config-approval-delegate.md).

</td></tr><tr><td>

Assignments

</td><td>

Indicates if the user can delegate task assignments.

</td></tr><tr><td>

CC notifications

</td><td>

Indicates if the user can receive notifications.

</td></tr><tr><td>

Meeting invitations

</td><td>

Indicates if the user can receive meeting invitations.

</td></tr></tbody>
</table>
-   **[Configure approval rule for a delegate](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/config-approval-delegate.md)**  
Configure an approval rule for a delegate to ensure that the business owner has better visibility into the request before approval.

**Parent Topic:**[Setting up primary data for ShoppingHub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/set-up-master-data-shopping-hub.md)

