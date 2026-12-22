---
title: Automated purchase order confirmation creation from emails
description: Emails sent by a registered supplier contact are automatically converted to purchase order confirmations by using the Email Intent to Action Agentic workflow.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/automated-po-confirmation-creation-emails.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Use agentic workflows in ServiceNow Otto for POM, ServiceNow Otto for POM, Purchase Order Management, Source-to-Pay Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Automated purchase order confirmation creation from emails

Emails sent by a registered supplier contact are automatically converted to purchase order confirmations by using the Email Intent to Action Agentic workflow.

The Email Intent to Action Agentic workflow analyzes incoming supplier emails, identifies the email intent, and executes associated actions using the Intent Identification and Intent Executor agents. For more information on the Email Intent to Action Agentic workflow, see [Email Intent to Action Agentic Workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/email-agentic-workflow.md).

This purchase order confirmation is in draft status and remains in this status for the confirmation draft review period. Suppliers can review the content of the confirmation and can either decide to submit it or retract it.

## Prerequisites for automated creation of purchase order confirmations

To use this functionality, verify that the following steps are completed:

-   Configure the email inbox. You can use a general email instance or configure your SLO inbox. Make sure that a supplier contact is associated with the supplier and the email that will be used to send the purchase order confirmation.
-   If you're using the SLO inbox, configure the \[sn\_supplier.slm\_email\] system property and edit the **Value** field to contain supplier email address. For more information, see [Properties for Supplier Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/config-prop-supp-mgmt.md).
-   Purchase orders are associated with a specific supplier.
-   \(Optional\) Modify the **sn\_poem\_core.draft\_po\_confirmation.auto\_submit\_hours** setting. This setting defines how much time the supplier has to review the purchase order confirmation while it is in draft status.

When a supplier sends an email to the configured email address, the agentic workflow implements the following actions:

1.  The workflow starts processing the email content and transforms it into a purchase order confirmation draft record.
2.  The draft confirmation is sent to the supplier for review.

    The supplier receives an email notification when a draft purchase order confirmation is created. A banner appears on purchase order confirmations created by the agentic workflow, indicating that an agent created them.

3.  The supplier can take one of the following steps:
    -   Reply to the draft confirmation email with Submit or Retract in the email body.
    -   Review the draft confirmation in Supplier Collaboration Portal and submit it. The confirmation is then available to the buyer.
    -   Review the draft confirmation in Supplier Collaboration Portal and retract it.

If the supplier does not take any action, the draft confirmation is auto submitted and is then available to the buyer. The default period for auto submission of a purchase order confirmation is 24 hours. However, the admin can change the default auto submission period by modifying the **sn\_poem\_core.draft\_po\_confirmation.auto\_submit\_hours** setting.

A banner appears on purchase order confirmations created by the agentic workflow, indicating that an agent created them. The originating email content is also added as an entry in the Activity stream.

Starting from December 2026 release, attachments in the supplier email are copied to the draft purchase order confirmation. The attachments appear in the attachments panel of the record and in the Activity stream along with the email. If an attachment can't be copied, the confirmation is still created.

\[Omitted image "pom-poc-email-attachments.png"\] Alt text: Purchase order confirmation record showing three attachments from the supplier email in the Attachments panel and in the Activity stream.

**Note:**

-   For automatic confirmation to be generated, the supplier email must contain ERP purchase order \(PO\) and optionally ERP purchase order line \(POL\) ID. However, if you want to submit different responses for different PO lines, line IDs must be mentioned in the email.
-   This workflow supports only as is confirmations, where the supplier accepts a PO line with full quantity and no further changes.
-   When a supplier rejects a purchase order line or modifies the quantities or delivery date, a purchase order exception is generated.
-   The workflow can generate automatic confirmation and exception for lines within a single purchase order. The PO line numbers to which each confirmation or exception response applies must be clearly specified in the email.
-   If the purchase orders and purchase order lines mentioned by the supplier can't be found in the system, a universal request is created. A universal request is also created if the email text is not clear or relevant for purchase order confirmations or exceptions.

**Parent Topic:**[Using agentic workflows in ServiceNow Otto for Purchase Order Management \(POM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/using-agentic-wf-na-for-pom.md)

**Related topics**  


[Automated purchase order exception creation from emails]()

[Identify and execute mitigation strategies for PO exceptions]()

