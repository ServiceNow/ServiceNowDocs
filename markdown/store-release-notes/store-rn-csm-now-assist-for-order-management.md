---
title: ServiceNow Otto for Order Management release notes
description: Version history for the ServiceNow ServiceNow Otto for Order Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-csm-now-assist-for-order-management.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 3
breadcrumb: [ServiceNow Store - Customer Service Management version history release notes, ServiceNow Store version history release notes]
---

# ServiceNow Otto for Order Management release notes

Version history for the ServiceNow® ServiceNow Otto for Order Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 2.4.3 - December 2026**

    Changed: The RMA AI agent is now accessible to customers with Professional Plus entitlements when ServiceNow Otto for platform plugins are installed.

-   **Version 2.4.1 - October 2026 \(Australia\)**
    -   Changed:
        -   Order Management AI agents and skills are now accessible to customers with Professional Plus entitlements when ServiceNow Otto for platform plugins are installed. The following agents and skills are supported:
            -   Order Exception Voice AI Agent
            -   Invoice Dispute Support Assistant
            -   Invoice Dispute Voice Agent
            -   RMA AI Agentic workflow
            -   Invoice Dispute Assist
-   **Version 2.3.3 - September 2026**

    Maintenance release. Contains internal code updates with no impact to existing functionality or user-facing behavior.

-   **Version 2.3.2 - August 2026 \(Zurich\)**

    Changed: ServiceNow Otto is the new AI experience brand. This change is reflected in the name of ServiceNow products, including Now Assist for Order Management. Your product entitlements remain unchanged. There is no change to functionality or existing customer configurations.

-   **Version 2.2.2 - July 2026**
    -   Changed:
        -   The Manage Invoice Operations subflow now runs as the user who initiates the session.
        -   The subflow has been assigned the interaction\_Agent and sn\_csm\_invoice.writer roles to maintain its ability to update work notes and create interaction-related records.
-   **Version 2.2.1 - June 2026 \(Zurich\)**
    -   Automate the end-to-end creation, validation, and resolution of order exception cases on the Business Portal for Expedite, Additional Quantity, and Ship to Different Location requests.
    -   Capture customer inputs in the Virtual Agent, extract intent and values inline, validate them against inventory, availability, location, and unit-of-measure rules, and confirm with the customer before acting.
    -   Run a pricing threshold check and, when required, generate a quote for customer approval before resolving the case and updating case lines to Resolved.
    -   Hand off seamlessly to a live agent at any failure or rejection point, with full conversation context, case number, and a clickable case link in NAVA preserved.
-   **Version 2.1.0 - May 2026**

    Enhanced the prompts for Order Capture and Order Approval Flow for Order Summarization.

-   **Version 2.0.7 - April 2026**

    Maintenance release. Contains internal code updates with no impact to existing functionality or user-facing behavior.

-   **Version 2.0.3 - March 2026 \(Zurich\)**
    -   New:
        -   An AI-powered assistant that handles invoice dispute intake directly from the portal, resolves eligible cases autonomously, and seamlessly escalates to a human agent when needed. In the workspace, it continues to assist human agents by providing relevant insights and actions to accelerate resolution.
        -   RMA AI Agent can automate case intake, guide customers through diagnostics, validate entitlements and service contract to pre authorize RMA Cases to provide appropriate resolution and provide real time tracking of the updates to customer personas
        -   Assist Order Management AI Agent for order management is a conversational assistant embedded in the order workspace that can help answer context-specific questions, take actions, all within a single interface. It can help agents perform bulk updates, manage line items, and create order cases directly from an order. It helps order agents reduce processing time and minimize the risk of errors when performing repetitive tasks.
        -   Manage invoice operations
            -   Enable business-to-business \(B2B\) customers to create invoice dispute cases through AI-powered chat and voice assistants that guide them through conversational dispute intake on the Business Portal.
            -   Provide uninterrupted handoff to human agents to support complex use cases, with full conversation context transferred to the CSM/FSM Configurable Workspace.
            -   Help accelerate invoice dispute resolution by surfacing similar cases and common resolution patterns in the Now Assist panel. Agents can request help with an invoice case to view how similar disputes were resolved, reducing research time and improving consistency.
-   **Version 1.0.2 - January 2026 \(Zurich\)**

    Now Assist for Order Management leverages generative AI and ServiceNow's intelligent workflows to streamline complex order management processes. Designed for enterprises managing high-volume orders, this solution reduces manual intervention, accelerates resolution times, and improves customer satisfaction.

-   **Version 1.0.1 - January 2026 \(Yokohama\)**
    -   Now Assist for Order Management leverages generative AI and ServiceNow’s intelligent workflows to streamline complex order management processes.
    -   Designed for enterprises managing high-volume orders, this solution reduces manual intervention, accelerates resolution times, and improves customer satisfaction.

**Parent Topic:**[ServiceNow Store - Customer Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-csm.md)

