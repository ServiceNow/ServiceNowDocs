---
title: Installing Sales CRM applications
description: Install the Sales CRM applications to enable sales and order management capabilities in your instance. Each application is installed separately from the ServiceNow Store and may require additional configuration after installation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/installing-sales-crm-applications.html
release: brazil
topic_type: concept
last_updated: "2026-12-13"
reading_time_minutes: 7
breadcrumb: [Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Installing Sales CRM applications

Install the Sales CRM applications to enable sales and order management capabilities in your instance. Each application is installed separately from the ServiceNow Store and may require additional configuration after installation.

Download the following applications from ServiceNow Store and install them using Application Manager. Installing these apps automatically install the dependencies.

## Lead-to-cash foundation

The lead-to-cash foundation applications provide the product catalog and core transaction capabilities that other Sales CRM applications use.

|Application|Description|
|-----------|-----------|
|Product Catalog Management Core \(com.sn\_prd\_pm\)|Organize and maintain a unified catalog of the products and services that you sell.|
|CRM Core \(com.sn\_l2c\_core\)|Connect lead generation, quoting, order management, and fulfillment in one commercial life cycle.|
|CRM API Core \(com.sn\_tmt\_core\)|Stage, track, and process inbound and outbound requests so that users can keep working while long-running actions finish in the background.|

For more information, see [Configuring the lead-to-cash foundation applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-lead-to-cash-foundation.md).

|Application|Description|
|-----------|-----------|
|Lead Management \(com.sn\_lead\_mgmt\)|Capture, qualify, and route leads so that your sales development team converts more of them into opportunities.|
|Opportunity Management \(com.sn\_opty\_mgmt\)|Track opportunity details, add product offerings, and generate quotes from one opportunity workspace.|
|Sales Territory Management​ \(com.sn\_sales\_territory\)|Divide accounts, leads, opportunities, and consumers into territories and distribute records to the right sales teams automatically.|
|Sales Quota Application \(com.sn\_quota\_app\)|Define sales quotas so that you can track attainment against your sales targets.|
|Sales Forecasting \(com.sn\_sales\_forecast\)|Project sales volumes and revenue from live opportunity data and roll up forecasts by team and period.|
|Buying Group \(com.sn\_buying\_groups\)|Identify the customer stakeholders in an account who take part in a purchase decision, and track their roles across opportunities.|
|Customer Engagement Sequences \(com.sn\_crm\_sequence\)|Engage leads and customers consistently with playbooks of automated and manual activities across channels.|
|CRM Touchpoints \(com.sn\_crm\_touchpoint\)|Capture, track, and act on customer engagements throughout the customer's association with your organization.|
|CRM Outlook Add-in \(com.sn\_crm\_outlook\)|Capture email interactions from Microsoft Outlook into ServiceNow CRM.|

For more information, see [Configuring the sales automation applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-lead-opportunity-mgt.md).

## CPQ

|Application|Description|
|-----------|-----------|
|Product Configurator \(com.sn\_prd\_config\_ui\)|Configure complex products or services dynamically based on customer requirements.|
|ServiceNow® CPQ Integration \(com.sn\_cpq\_intg\)|Connect your instance to CPQ Configurator so that your agents can configure products in Sales CRM transactions.|
|Quote Management \(com.sn\_quote\_mgmt\)|Create and revise quotes, route them for approval, and deliver them to customers.|
|Product Offering Recommendations \(com.sn\_prd\_pm\_ra\)|Create product offering recommendations that your agents can use to upsell or cross-sell in quotes.|
|Sales Agreement Management \(com.sn\_sales\_agmt\_wf\)|Capture scope and pricing terms from a completed quote and reuse them for future transactions over a defined validity period.|
|Contracts and Entitlements Workflows \(com.sn\_contract\_ent\_wf\)|Standardize and manage contracts and entitlements after the deal closes, including renewals, modifications, suspensions, and cancellations.|
|Pricing Management \(com.sn\_csm\_pricing\)|Manage price lists, cost books, discounts, and pricing rules to support account-specific and region-specific pricing.|
|Product and Pricing Rules \(com.sn\_csm\_price\_mtrx\)|Drive pricing and product offering decisions through rules that you define in decision matrices.|
|Advanced Approval Management \(com.sn\_adv\_appr\_mgmt\)|Define workflows for approving sales entities, such as customer quotes, in your sales organization.|

For more information, see [Configuring the configure, price, quote applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-cpq.md).

**Note:** Implementing ServiceNow CPQ requires additional steps, including tenant procurement. For more information, see [Setting up ServiceNow CPQ](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/setup-cpq-integrator.md).

## Order Management

|Application|Description|
|-----------|-----------|
|Order Management \(com.sn\_ind\_tmt\_orm\)|Streamline the order life cycle from capture to fulfillment with automated decomposition, enrichment, and orchestration.|

For more information, see [Configuring Order Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-configuring.md).

**Note:** Install the Order Management for Telecommunications, Media, and Technology application \(sn\_om\_tmt\) which is more suitable for telecommunications and technology service providers. It contains reusable demo data related to telecom-specific offerings, specifications, decision tables, flows, ordering, and inventory. It provides TM Forum-compliant APIs for order capture and fulfillment.

## Order operations

|Application|Description|
|-----------|-----------|
|Return Merchandise Authorization \(com.sn\_csm\_rma\_case\)|Manage return, replacement, or refund cases for installed products.|
|Lead-to-Cash Process Management \(com.sn\_l2c\_cockpit\)|Create dashboards from consolidated sales data across ERP and ServiceNow systems to gain visibility into the full sales process.|

For more information, see [Configuring Order Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-configuring.md).

## Post-sales engagement

|Application|Description|
|-----------|-----------|
|Customer Life Cycle Management Workflows \(com.sn\_l2c\_cust\_flows\)|Manage post-sale changes to sold products through configurable workflows.|

For more information, see [Configure Customer Contracts and Entitlements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-post-sales-support.md).

## AI plugins

|Application|Description|
|-----------|-----------|
|ServiceNow Otto for Sales Automation \(com.sn\_som\_gen\_ai\)|Automate lead outreach, follow-up communications, and demo bookings with generative and agentic AI.|
|ServiceNow Otto for CPQ \(com.sn\_som\_gen\_ai\_cpq\)|Summarize quotes with generative AI so that your teams create accurate quotes faster.|
|ServiceNow Otto for Opportunity Management \(com.sn\_opty\_mgmt\_ai\)|Summarize opportunities, update them after meetings, and prepare for customer meetings with generative AI.|
|ServiceNow Otto for Order Management \(com.sn\_som\_gen\_ai\_om\)|Summarize complex orders with generative AI for faster, more accurate decisions.|
|ServiceNow Otto for Advanced Approval Management \(`com.sn_adv_apr_mgt_ai`\)|Manage quote approvals with natural language requests in an MCP-compatible client, without opening your instance.|
|ServiceNow Otto for Product Catalog Management \(com.sn\_prd\_pm\_ai\)|Create and manage product offerings conversationally with the product offering AI agent.|
|AI features for Deal Registration \(com.sn\_prm\_dr\_ai\)|Capture deal details, validate information, and create deal registration records with a natural language AI agent.|
|Opportunity Management ML \(com.sn\_opty\_mgmt\_ml\)|Score opportunities and surface risk signals with machine learning so that sellers and leaders can make faster decisions.|

For moreinformation, see [Configuring AI capabilities in Sales CRM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-ai-capabilities-sales-crm.md).

## Partner Relationship Management

Install Partner Relationship Management first. The sales applications for channel partners are optional, so install them only if you need sales functionality.

|Application|Description|
|-----------|-----------|
|Partner Relationship Management \(com.sn\_prm\)|Manage partner programs, onboard channel partners, and collaborate on deal registrations, quotes, and orders on one platform.|
|Sales Common for Channel Partners \(com.sn\_prm\_sales\)|Provide the shared sales capabilities that the channel partner opportunity, quote, and order applications use.|
|Quote Management for Channel Partners \(com.sn\_prm\_qm\)|Let channel partners create and submit quotes from the Partner portal with program-based pricing.|
|Deal Registration for Channel Partners \(com.sn\_prm\_dr\)|Let channel partners register deals for your review and approval.|
|Opportunity Management for Channel Partners \(com.sn\_prm\_opptym\)|Give your teams and channel partners a shared view of the pipeline stages and qualification status of registered deals.|
|Order Management for Channel Partners \(com.sn\_prm\_orm\)|Manage the order life cycle for indirect sales.|
|Self Service for Quote Management \(com.sn\_quote\_ss\)|Let channel partners create and manage quotes directly in the Partner portal.|

For more information, see [Configuring Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-prm.md).

## Customer self-service

|Application|Description|
|-----------|-----------|
|Order Management Portal \(com.sn\_ord\_mgmt\_portal\)|Let customers browse the product catalog, build orders, and view order history on the Business Portal.|
|Order Case Self Service \(com.sn\_ord\_case\_ss\)|Let customers view and track their order cases on the Business Portal.|
|Order Case Playbook \(com.sn\_ord\_case\_pb\)|Let customers create order cases from the Business Portal through a guided playbook.|
|Invoice Case Self Service \(com.sn\_invoice\_case\_ss\)|Let customers view invoices, dispute discrepancies, and track resolution on the Business Portal.|
|Invoice Case Playbook \(com.sn\_inv\_case\_pb\)|Let customers create invoice cases from the Business Portal through a guided playbook.|
|Customer Request for Quote \(com.sn\_cust\_rfq\)|Let your business customers submit requests for quote so that your agents can respond with quotes.|
|Sales Cart \(com.sn\_sales\_cart\)|Provide easy order creation and checkout to your customers, with REST APIs for integrating with external order management systems.|

For more information, see [Configuring the Business Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-management-configure-business-portal.md).

## Mobile experience for Sales CRM

|Application|Description|
|-----------|-----------|
|Sales CRM Mobile \(com.sn\_sales\_crm\_mob\)|Manage accounts, consumers, opportunities, and other Sales CRM records from your mobile device.|

For more information, see [Configure Sales CRM Mobile Application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-sales-crm-mobile.md).

**Parent Topic:**[Configuring Sales Customer Relationship Management applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-configuring.md)

