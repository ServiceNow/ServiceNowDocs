---
title: Automatic reopening of invoice inquiry cases
description: When a supplier replies by email to a closed invoice inquiry case, the application either reopens the case or creates a linked case, depending on how much time has passed since the case was closed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/accounts-payable-operations/reopen-inquiry-cases-from-email.html
release: australia
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: concept
last_updated: "2026-12-10"
reading_time_minutes: 3
keywords: [reopen case, reply window, linked case, invoice inquiry case]
breadcrumb: [Invoice inquiry cases, Using Invoice Case Management, Use, Accounts Payable Operations, Finance and Supply Chain]
---

# Automatic reopening of invoice inquiry cases

When a supplier replies by email to a closed invoice inquiry case, the application either reopens the case or creates a linked case, depending on how much time has passed since the case was closed.

Without this rule, a reply to a closed invoice inquiry case creates a duplicate case, and the agent loses the earlier conversation. With the rule turned on, APO matches the reply to the original case and keeps the conversation in one place.

**Important:** The rule is turned off by default. An admin must turn it on before inbound replies reopen cases. For more information, see [Configure the invoice inquiry case reopen rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/accounts-payable-operations/configure-inquiry-case-reopen-rule.md).

## When the rule applies

The rule runs when all of the following conditions are true:

-   The rule is turned on.
-   An inbound email is a reply that the application matches to an existing case by using the watermark in the email.
-   The matched case is an invoice inquiry case that is closed or canceled.

The rule applies to replies on either email thread, such as the original inquiry email or an acknowledgement email sent while the case was open. The rule ignores replies to cases that are still open and to cases that aren't invoice inquiry cases.

## What happens to a reply

The application evaluates the reply in the following order and applies the first outcome that matches:

|Situation|Outcome|
|---------|-------|
|A linked case created after the original case closed is still open.|The reply is added to the open linked case. No new case is created.|
|The latest linked case is also closed or canceled.|The application creates a new linked case from the original case.|
|The original case is canceled.|The application creates a linked case. The canceled case isn't reopened.|
|The reply arrives after the reopen window ends.|The application creates a linked case.|
|The case reached the maximum number of reopenings.|The application creates a linked case.|
|The reply arrives within the reopen window, and the case is closed and under the maximum.|The application reopens the original case.|

The reopen window is 72 hours by default, measured from the time the case was closed. An admin can change the window and the maximum number of reopenings. For more information, see [Invoice inquiry case reopen properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/accounts-payable-operations/inquiry-case-reopen-properties.md).

## When the application reopens a case

The application does the following:

-   Sets the case state to Work in progress.
-   Clears the closure information, such as the closed by, closed at, duration, closure code, closure details, and close notes fields.
-   Adds a work note that records the sender of the email and the reopen count.
-   Increases the reopen count on the case by one, and records when the case was reopened and by whom.
-   Sends an Inquiry case reopened notification to the agent assigned to the case.

The case keeps its assigned agent, work notes, comments, and attachments.

## When the application creates a linked case

The application creates a new invoice inquiry case in the New state and sets the **Parent** field to the original case. The new case:

-   Uses the subject of the email as the short description and the body of the email as the description.
-   Copies the subcategory, requester, caller email, supplier, and invoice from the original case.
-   Receives the attachments from the email.
-   Shows the reply in its activity.

The original case stays closed. The application adds a work note to the original case with the number of the linked case.

**Parent Topic:**[Invoice inquiry cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/accounts-payable-operations/work-with-inquiry-cases.md)

**Related topics**  


[Invoice inquiry cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/accounts-payable-operations/work-with-inquiry-cases.md)

[Configure the invoice inquiry case reopen rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/accounts-payable-operations/configure-inquiry-case-reopen-rule.md)

[Invoice inquiry case reopen properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/accounts-payable-operations/inquiry-case-reopen-properties.md)

