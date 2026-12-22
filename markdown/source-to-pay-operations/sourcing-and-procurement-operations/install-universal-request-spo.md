---
title: Install Universal Request for Sourcing and Procurement Operations
description: Install the Universal Request for Source-to-Pay Operations \[sn\_fsc\_ur\_common\] plugin to enable the Universal Request in Sourcing and Procurement Operations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/install-universal-request-spo.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Configure, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Install Universal Request for Sourcing and Procurement Operations

Install the Universal Request for Source-to-Pay Operations \[sn\_fsc\_ur\_common\] plugin to enable the Universal Request in Sourcing and Procurement Operations.

## Before you begin

Role required: admin

Plugin ID: com.snc.sn\_fsc\_ur\_common \(scope: sn\_fsc\_ur\_common\). This plugin requires the Universal Request plugin \(com.snc.universal\_request\).

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Search for the plugin by name or ID using the filter criteria and search bar.

    If the plugin doesn't appear in the results, contact ServiceNow support to request access.

3.  Select **Install**.

    **Note:** If domain separation and delegated admin are enabled, the admin user must be in the global domain before installing. If not, the following error appears: `Application installation is unavailable because another operation is running: Plugin Activation for Universal Request for Source-to-Pay Operations.`


## Result

A confirmation message appears when installation is complete. For information about the components installed with this plugin, see [Components installed with Universal Request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/employee-service-management/installed-with-ur.md).

**Parent Topic:**[Configuring Sourcing and Procurement Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/configuring-spo.md)

**Related topics**  


[Sourcing and Procurement Operations product tile]()

[Sourcing and Procurement Operations product hub]()

[Install Sourcing and Procurement Operations]()

[Sourcing and Procurement Operations Configuration Console]()

[Configure Sourcing and Procurement Operations]()

[Setting up primary data for ShoppingHub]()

[Configure punchout for third-party site purchases]()

[Configuring work prioritization]()

[ShoppingHub configurations]()

[Add a button in Shopping Hub]()

[Add a footer link in Shopping Hub]()

[Customize your top suppliers on Shopping Hub]()

[Service portal configuration for ShoppingHub]()

[Install ShoppingHub Mobile]()

[Advanced Work Assignment for Source-to-Pay Operations]()

