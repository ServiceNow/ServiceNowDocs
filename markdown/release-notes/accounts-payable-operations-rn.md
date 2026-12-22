---
title: Accounts Payable Operations release notes
description: The ServiceNow Accounts Payable Operations application adds capabilities for supplier case resolution and confirmation workflows. The large language model \(LLM\)-aided email parser agent automatically classifies incoming supplier inquiries, eliminating manual intervention and routes invoice inquiry cases to the appropriate teams. Invoice exceptions in Accounts Payable Operations are enhanced and updated in the Australia release.APO can now reopen a closed invoice inquiry case when a supplier replies by email within a set time. Replies that arrive later create a linked case instead.The ServiceNow Accounts Payable Operations application adds capabilities for supplier case resolution and confirmation workflows. The large language model \(LLM\)-aided email parser agent automatically classifies incoming supplier inquiries, eliminating manual intervention and routes invoice inquiry cases to the appropriate teams. Invoice exceptions in Accounts Payable Operations are enhanced and updated in the Australia release.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/release-notes/accounts-payable-operations-rn.html
release: australia
topic_type: topic
last_updated: "2026-03-12"
reading_time_minutes: 5
keywords: [reopen case, reply window, linked case, invoice inquiry case]
breadcrumb: [Source-to-Pay Operations release notes, Product release notes]
---

# Accounts Payable Operations release notes

The ServiceNow® Accounts Payable Operations application adds capabilities for supplier case resolution and confirmation workflows. The large language model \(LLM\)-aided email parser agent automatically classifies incoming supplier inquiries, eliminating manual intervention and routes invoice inquiry cases to the appropriate teams. Invoice exceptions in Accounts Payable Operations are enhanced and updated in the Australia release.

## About Accounts Payable Operations

Now Assist introduced AI on the platform. As that experience has evolved, there's a new name for the experience. ServiceNow Otto® is the conversational AI platform integrated into ServiceNow workflows. It provides agentic capabilities, supports multimodal interactions across web, mobile, and messaging channels, and enables autonomous orchestration for cross-system workflows.

-   **[ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/ai-native-sku-overview.md)**

    The ServiceNow AI Platform now brings you an AI native experience with three licensing tiers available:

    -   Foundation: AI basics to deliver insights
    -   Advanced: AI to boost productivity across relevant use cases
    -   Prime: Act autonomously with all AI assets, and create your own
    Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents.


-   Invoice tax lines now capture the jurisdiction, jurisdiction type, and tax authority applied during tax calculation.
-   Suppliers can submit, track, and confirm resolutions without portal navigation.
-   Configure rejection modes to customize workflows so that AI workers focus on resolution quality rather than administrative tasks.
-   Use automated email parsing and LLM-assisted responses to handle cases with less manual effort.

See [Accounts Payable Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/source-to-pay-operations/acc-pay-mgmt-landing-page.md) for more information.

**Important:** For Now LLM Service model updates for each release, see [Model provider updates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/now-llm-model-updates.md).

## Activation and other requirements

**Important:** Accounts Payable Operations is available in the ServiceNow Store. For details, see the "Activation information" section of these release notes.

-   **Activation information**

    Install Accounts Payable Operations by requesting it from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).


## Accessibility and localization

-   **Localization information**

    Accounts Payable Operations supports multiple languages. However, the current DocIntel model is trained to extract invoices in the English language only. To process an invoice in the multiple languages supported by DocIntel, you must train the DocIntel model.


**Parent Topic:**[Source-to-Pay Operations release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/source-to-pay-operations-rn-landing.md)

## December 2026

APO can now reopen a closed invoice inquiry case when a supplier replies by email within a set time. Replies that arrive later create a linked case instead.

### What's new

-   **[Automatic case reopening](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/source-to-pay-operations/reopen-inquiry-cases-from-email.md)**

    Before this release, a reply to a closed invoice inquiry case created a duplicate case, and agents lost the earlier conversation. Now, APO matches the reply to the original case by the watermark in the email. This works whichever email in the thread the supplier replies to. The application then handles the reply as follows:

    -   If the reply arrives within the reopen window, the application reopens the closed case. The case keeps its assigned agent, history, and attachments. The agent receives a notification, and the case records the reopen count.
    -   If the reply arrives after the reopen window, or after the case reaches the maximum number of reopenings, the application creates a new linked case. The original case appears in the **Parent** field of the new case, and the original case stays closed.
    -   The rule doesn't reopen canceled cases.
    The rule is off by default. A user with the admin role must turn it on.

-   **[Reopen rule settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/source-to-pay-operations/configure-inquiry-case-reopen-rule.md)**

    A user with the admin role can control how the rule works by using the following settings:

    -   **Reopen closed cases from email replies**: Turns the rule on or off. The default is off.
    -   **Reopen window \(hours\)**: Sets how long after a case closes that a reply reopens the case. The default is 72 hours.
    -   **Maximum re-openings**: Sets how many times a case can reopen before replies create a linked case. The default is 5.

### What's changed

Starting with the December 2026 release, many AI assets \(generative AI skills, AI agents, agentic workflows, and AI specialists\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents, agentic workflows, or AI specialists, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/aias-landing.md).

-   **SLAs for reopened cases**

    Reopened cases use the same service level agreement \(SLA\) policies as other invoice cases, whether an agent or the rule reopens them.


## Australia

The ServiceNow® Accounts Payable Operations application adds capabilities for supplier case resolution and confirmation workflows. The large language model \(LLM\)-aided email parser agent automatically classifies incoming supplier inquiries, eliminating manual intervention and routes invoice inquiry cases to the appropriate teams. Invoice exceptions in Accounts Payable Operations are enhanced and updated in the Australia release.

### What's new

-   **[Tax engine integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/source-to-pay-operations/tax-engine-integration.md)**

    The tax engine integration framework validates supplier-provided tax against system tax at invoice line level, and supports regional and global tax requirements. This integration triggers automatic tax validation, handles exceptions for tax variance and missing data, enables manual re validation and rolling up of system tax.

-   **[Email parser agent for APO](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/source-to-pay-operations/email-parser-agent-for-apo.md)**

    The email parser agent is an AI agent that automatically processes incoming emails \(Level 1 support cases and tasks\) from suppliers and invoice owners. The email parser agent identifies actionable requests, classifies them, and creates invoice cases.


-   **[Invoice rejection modes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/source-to-pay-operations/invoice-rejection-modes.md)**

    APO supports configurable rejection modes for invoice exception handling. Administrators can configure rejection mode behavior per exception type to align with organizational policies and audit requirements.


### What's deprecated or removed

-   Roll up logic applies only to system tax, not to supplier-declared tax. Supplier tax roll up is removed. This replaces the previous approach, which lacked independent validation of supplier-provided tax amounts.

### Plugin information

-   **New plugins**

    The following plugins are new in Australia:

    Tax Engine Integration with Vertex \(sn\_fsc\_vertex\): This plugin enables the integration of APO with Vertex \(vendor\) to perform tax validation on invoices resulting in tax accuracy and compliance.


