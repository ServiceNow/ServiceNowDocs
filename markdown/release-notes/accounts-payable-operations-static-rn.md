---
title: Accounts Payable Operations release notes
description: The ServiceNow Accounts Payable Operations application helps Accounts Payable specialists to manage invoices, exceptions, inquiries, and track payments.APO explains ERP posting errors in plain language, posts invoices to the ERP without waiting for a response, and reopens closed invoice inquiry cases when suppliers reply. New determination rules and exception rules cover more invoice checks out of the box.The Brazil Early Availability release introduces case exclusion rules for AP administrators to create condition-based rules that stop unnecessary emails from opening cases. AP agents reopen closed or cancelled invoice inquiry cases with their full history intact.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/accounts-payable-operations-static-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 7
keywords: [ERP Error Interpreter, ERP posting, determination rules, exception rules, reopen case]
breadcrumb: [Source-to-Pay Operations release notes, Product release notes]
---

# Accounts Payable Operations release notes

The ServiceNow® Accounts Payable Operations application helps Accounts Payable specialists to manage invoices, exceptions, inquiries, and track payments.

## About Accounts Payable Operations

-   Automate invoice processing with purchase order matching to reduce manual effort.
-   Prevent duplicate payments by detecting invoices that have already been processed.
-   Expedite supplier payments by verifying, processing, and reconciling invoices efficiently.
-   Protect against fraud by identifying invoice exceptions before processing.
-   Synchronize invoice data with ERP systems through bidirectional integration for ingestion and posting.

For an overview of Accounts Payable Operations capabilities, see [Accounts Payable Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/acc-pay-mgmt-landing-page.md).

**Important:** For Now LLM Service model updates for each release, see [Model provider updates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-llm-model-updates.md).

## Activation and other requirements

**Note:** Accounts Payable Operations is available in the ServiceNow Store.

-   **Activation information**

    Install Accounts Payable Operations by requesting it from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

-   **Upgrade information**

    If you're an APO user upgrading from a previous release and want to configure the case exclusion rules, copy the out-of-box flow **Create Inquiry Case on Invoice email**, customize it as needed, and activate it.


## Accessibility and localization

-   **Localization information**

    Accounts Payable Operations supports multiple languages. However, the current DocIntel model is trained to extract invoices in the English language only. To process an invoice in the multiple languages supported by DocIntel, you must train the DocIntel model.


**Parent Topic:**[Source-to-Pay Operations release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/source-to-pay-operations-rn-landing.md)

## Brazil Patch 4

APO explains ERP posting errors in plain language, posts invoices to the ERP without waiting for a response, and reopens closed invoice inquiry cases when suppliers reply. New determination rules and exception rules cover more invoice checks out of the box.

### What's new

-   **[ERP Error Interpreter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/c-erp-error-interpreter.md)**

    When the ERP rejects an invoice, the ERP Error Interpreter skill explains what failed and why in plain language, without ERP error codes. The skill classifies the error and gives numbered resolution steps. When the error comes from invoice data, the skill names the fields to correct. The application retries temporary errors automatically and sends other errors to the person who can fix them. The raw ERP error text stays available on the outbound invoice record. The skill treats failures from a posting simulation the same way as failures from a real posting.

-   **[Asynchronous ERP posting](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/c-ai-specialist-erp-posting.md)**

    The AI Invoice worker now sends an approved invoice to the ERP and returns control immediately instead of waiting for the ERP to respond. When the ERP responds, which can take seconds or hours, the worker processes the response and records the result. Each posting carries a unique idempotency key. After a timeout, the application checks whether the ERP created the document before it retries, so it doesn't create duplicate postings.

-   **[Determination rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/determination-rules.md)**

    Determination rules derive key invoice attributes, such as the legal entity or the remit-to party, before validation and posting. Each rule is a record in the Determination rule table with a condition, a script, and an order. Active rules run in order, and each run is recorded in the history. A user with the admin role can add rules and extend existing ones, without deactivating an out-of-the-box rule.

    New out-of-the-box rules include copying the cost center, general ledger account, and unit of measure from purchase order lines to invoice lines. Related improvements include purchase order line determination for invoice lines, configurable decimal precision for amount fields, and extended range support for price, amount, and rate fields.

-   **[New exception rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/work-with-invoice-exceptions.md)**

    The exception engine now covers more common invoice failures out of the box:

    -   Legal entity mismatch between the invoice and the purchase order
    -   Missing or invalid invoice currency
    -   Missing purchase order
    -   Missing or invalid remit-to party
    -   Purchase order line mapping review
    -   Confirmed or suspected duplicate invoice
    -   Invalid bill-to details
-   **[AI currency and amount determination](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/c-ai-currency-and-amount-determination.md)**

    Invoices from different countries show currencies and amounts differently. For example, a dollar sign can mean USD, CAD, or AUD, and 1.234,56 and 1,234.56 are different formats. The AI skill determines the currency code and the amount together, using the formatting on the invoice and the supplier and buyer jurisdiction. The skill standardizes the currency to an ISO 4217 code.

-   **AI duplicate invoice detection**

    The AI skill finds duplicate invoices and credit memos that rule-based checks miss. Examples include an invoice number with an added suffix. Another example is an amount that changed by a few cents. The skill shows a confidence percentage to help the AP specialist decide whether the invoice is a duplicate.

-   **[Automatic case reopening](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/reopen-inquiry-cases-from-email.md)**

    Before this release, a reply to a closed invoice inquiry case created a duplicate case, and agents lost the earlier conversation. Now, APO matches the reply to the original case by the watermark in the email. This works whichever email in the thread the supplier replies to. The application then handles the reply as follows:

    -   If the reply arrives within the reopen window, the application reopens the closed case. The case keeps its assigned agent, history, and attachments. The agent receives a notification, and the case records the reopen count.
    -   If the reply arrives after the reopen window, or after the case reaches the maximum number of reopenings, the application creates a new linked case. The original case appears in the **Parent** field of the new case, and the original case stays closed.
    -   The rule doesn't reopen canceled cases.
    The rule is off by default. A user with the admin role must turn it on.

-   **[Reopen rule settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/configure-inquiry-case-reopen-rule.md)**

    A user with the admin role can control how the rule works by using the following settings:

    -   **Reopen closed cases from email replies**: Turns the rule on or off. The default is off.
    -   **Reopen window \(hours\)**: Sets how long after a case closes that a reply reopens the case. The default is 72 hours.
    -   **Maximum re-openings**: Sets how many times a case can reopen before replies create a linked case. The default is 5.

### What's changed

-   **SLAs for reopened cases**

    Reopened cases use the same service level agreement \(SLA\) policies as other invoice cases, whether an agent or the rule reopens them.

    Starting with the December 2026 release, many AI assets \(generative AI skills, AI agents, agentic workflows, and AI specialists\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents, agentic workflows, or AI specialists, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md).


### What's deprecated or removed

-   **Duplicate and PO matching invoice states**

    The Duplicate and PO matching invoice states are removed. Customers who want the new invoice flow can run a migration script.


## Brazil Early Availability

The Brazil Early Availability release introduces case exclusion rules for AP administrators to create condition-based rules that stop unnecessary emails from opening cases. AP agents reopen closed or cancelled invoice inquiry cases with their full history intact.

### What's new

-   **[Case exclusion rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/case-exclusion-rules.md)**

    Defines condition-based rules that reduce unnecessary emails from creating cases. Case exclusion rules keep the case queue focused on genuine invoice inquiries, reducing redundant work and unnecessary notifications so AP agents can spend more time on real supplier and invoice issues. Manually reopen an inquiry case that is in the closed state and reuse the existing case history than starting over.


-   **[Generate a knowledge article from a case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/create-knowledge-article-single-case.md)**

    Invoice case resolutions can be shared in the form of searchable knowledge articles — reducing repeated effort on recurring supplier issues, driving more consistent outcomes across the AP team, and preserving a clear case-to-article link for compliance.


### What's changed

-   **[Email parser agent for APO](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/email-parser-agent-for-apo.md)**

    The Email parser agent in Accounts Payable Operations has been updated to remove the Universal Request \(UR\) path. When an incoming email contains multiple intents, the agent now processes it through the standard AP intent-handling flow instead of routing the email into a Universal Request.


### What's deprecated or removed

-   **Now LLM Service**

    Starting with the September 2026 release, Gemma 4 joins our growing portfolio of open-weight models available through Now LLM Service. The latest industry advancements are available alongside sovereignty-focused options. All models are hosted and governed by ServiceNow with the same infrastructure and data protections. Older models will remain available for existing published AI skills, agents, and agentic workflows, but will no longer be available for new development or configuration. For details, see the [KB3066214: ServiceNow Otto Model Upgrades](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3066214) article in the Now Support Knowledge Base.


