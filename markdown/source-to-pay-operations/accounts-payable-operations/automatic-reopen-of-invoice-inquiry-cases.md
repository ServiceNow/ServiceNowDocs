---
title: Automatic reopening of invoice inquiry cases
description: When a supplier or employee replies to an email about a closed invoice inquiry case, Invoice Case Management can reopen that case or create a linked case so that follow-up replies aren't missed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/accounts-payable-operations/automatic-reopen-of-invoice-inquiry-cases.html
release: australia
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: concept
last_updated: "2026-11-24"
reading_time_minutes: 4
breadcrumb: [Invoice inquiry cases, Using Invoice Case Management, Use, Accounts Payable Operations, Finance and Supply Chain]
---

# Automatic reopening of invoice inquiry cases

When a supplier or employee replies to an email about a closed invoice inquiry case, Invoice Case Management can reopen that case or create a linked case so that follow-up replies aren't missed.

By default, a reply to a closed case does not change the case. After an administrator turns on the feature, the application checks each email reply that it matches to an invoice inquiry case by the watermark in the email. If the case is closed, the application either reopens the case or creates a new case that is linked to the closed case.

**Note:** Automatic reopening applies only to invoice inquiry cases, which are invoice cases with a category of **Inquiry**. For more information, see [Invoice inquiry cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/accounts-payable-operations/work-with-inquiry-cases.md).

## How the application handles a reply

The application evaluates a reply in the following order:

1.  If the **Reopen closed cases from email replies** property is turned off, the application takes no action.
2.  If the case that the reply matches is not closed, the application takes no action.
3.  If an earlier reply already created a linked case after this case closed, and that linked case is still open, the reply is routed to the open linked case. No new case is created.
4.  If the latest linked case is also closed or cancelled, the application creates a new linked case from the original case.
5.  If the case was cancelled, the application creates a new linked case.
6.  If the reply arrives after the reopen window ends, the application creates a new linked case.
7.  If the case has already been reopened the maximum number of times, the application creates a new linked case.
8.  Otherwise, the application reopens the case.

## When the application reopens a case

When a reply reopens a case, the application does the following:

-   Sets the case state to **Work in Progress**.
-   Clears the closure information, including the closed by, closed at, duration, closure code, closure details, and close notes values.
-   Keeps the case history, so the earlier activity, field changes, and emails remain visible.
-   Adds a work note that records the sender of the reply and the reopen count.
-   Increases the **Reopen count** by one and records the time in **Last reopened at** and the sender in **Last reopened by**.
-   Sends an email notification with the subject "Case *number* was reopened by email reply" to the user that the case is assigned to.

The maximum number of reopenings is checked against this count, so manual reopens also count toward the limit.

## When the application creates a linked case

When a reply creates a linked case, the application does the following:

-   Creates a case with a category of **Inquiry** and a state of **New**, and sets the channel to email.
-   Sets the **Parent** field to the original case.
-   Copies the sub-category, requester, caller email, supplier, and invoice from the original case.
-   Uses the email subject as the short description and the email body as the description.
-   Copies the attachments from the email to the new case.
-   Moves the email to the new case so that the email appears in the activity of the case that it belongs to.
-   Adds a work note to the original case that names the new case.

The original case stays closed.

## Manual reopening

An agent can still reopen a closed case manually. The case returns to **Work in Progress**, the closure information is cleared, and a work note records who reopened the case. For instructions, see [Reopen a closed invoice case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/accounts-payable-operations/reopen-a-closed-invoice-case.md).

## Configuration

An administrator controls whether the feature is on, how long the reopen window lasts, and how many times a case can reopen. For instructions, see [Configure automatic reopening of invoice inquiry cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/accounts-payable-operations/configure-automatic-case-reopening.md). For the property and field details, see [Automatic case reopening properties and fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/accounts-payable-operations/automatic-case-reopen-properties-and-fields.md).

-   **[Configure automatic reopening of invoice inquiry cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/accounts-payable-operations/configure-automatic-case-reopening.md)**  
Turn on automatic reopening, set the reopen window, and set the maximum number of reopenings so that email replies to closed invoice inquiry cases reopen the case or create a linked case.
-   **[Automatic case reopening properties and fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/accounts-payable-operations/automatic-case-reopen-properties-and-fields.md)**  
The system properties that control automatic reopening of invoice inquiry cases, and the read-only fields that record each reopening on the case.

**Parent Topic:**[Invoice inquiry cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/accounts-payable-operations/work-with-inquiry-cases.md)

