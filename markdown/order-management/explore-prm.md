---
title: Partner Relationship Management
description: Learn how Partner Relationship Management gives enterprises and channel partners a shared platform to manage the partner sales lifecycle, from deal registration through order fulfillment.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/explore-prm.html
release: brazil
topic_type: concept
last_updated: "2026-07-07"
reading_time_minutes: 8
keywords: [explore]
breadcrumb: [Explore, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Partner Relationship Management

Learn how Partner Relationship Management gives enterprises and channel partners a shared platform to manage the partner sales lifecycle, from deal registration through order fulfillment.

## Partner Relationship Management overview

Use Partner Relationship Management to define and manage partner programs, onboard channel partners, and collaborate on deal registrations, quotes, and orders — all within a single platform. Channel partners access their work through the Partner portal, while enterprise teams use the CRM Workspace.

Partner Relationship Management is built on three core entities: partner, partner program, and partner segment. These entities define who channel partners are, what programs they participate in, and at what tier they operate. A partner can belong to multiple programs but holds exactly one segment within each program.

Two organizations work together in Partner Relationship Management, each with its own users and its own interface:

-   Enterprise organization: The company that owns the ServiceNow instance and sells through partners. Enterprise users configure the partner ecosystem and manage partner activity in the CRM Workspace.
-   Partner organization: A channel partner company, such as a reseller or implementation partner, that sells the enterprise's products and services. Partner users work in the Partner portal.

Partner Relationship Management includes the following components.

|Component|Description|
|---------|-----------|
|Partner programs and segments|Define the programs that channel partners join and the tiers, such as Silver, Gold, and Platinum, that determine each partner's pricing, discounts, and benefits.|
|Deal registration|Lets channel partners register deals for enterprise review. Approved deals are locked for the registering partner and create opportunities in the enterprise pipeline.|
|Opportunity management for channel partners|Gives enterprise teams and partners a shared view of the pipeline stages and qualification status of registered deals.|
|Quote management for channel partners|Lets channel partners create and submit quotes from the Partner portal with program-based pricing. Enterprise teams review and approve the quotes, and approved quotes convert to sales orders.|
|Case management for channel partners|Lets channel partners raise and track support cases. Enterprise partner agents fulfill the cases from the CRM Workspace.|
|Partner portal|The self-service interface where channel partners register deals, create quotes, track orders, raise cases, and manage their staff.|
|CRM Workspace|The enterprise interface where administrators, relationship managers, and partner agents configure programs, onboard partners, approve deals and quotes, and monitor partner activity.|

## Use case

ABC Systems, a global technology reseller and implementation channel partner for XYZ Solutions \(enterprise\), operates across North America with hundreds of active customer engagements. ABC's consulting and delivery teams frequently encounter challenges requiring direct support from XYZ, such as clarification on licensing models or product configurations. With Partner Relationship Management, ABC no longer needs to rely on ad hoc emails, informal escalation channels, or multiple sessions leading to delays.

With Partner Relationship Management, the channel partner ABC can do the following:

-   Submit and manage support cases through the Partner portal designed for easy access and case tracking.
-   Benefit from a role-based experience where channel partner managers and associates can independently raise cases and monitor status without dependency on enterprise contacts.

With Partner Relationship Management, the enterprise XYZ can do the following:

-   View and fulfill cases raised by the channel partner ABC in a centralized workspace.
-   Route assignments to the appropriate support agents.
-   Track channel partner engagement levels within ABC via real-time dashboards.

By streamlining support and collaboration through Partner Relationship Management, ABC reduces its resolution time, improves internal efficiency, and strengthens its partnership with XYZ.

## Partner Relationship Management users

Users belong to either the enterprise organization or the partner organization.

|User|Description|
|----|-----------|
|Enterprise admin|Installs and configures Partner Relationship Management. Creates and manages partner programs, segments, and criteria. Onboards channel partners, registers their staff, and sets access policies that keep each partner's data isolated.|
|Enterprise relationship manager|Acts as the main point of contact between the enterprise and one or more channel partners. Tracks all partner activity, including deals, quotes, orders, and cases. Reviews and approves deal registrations and quotes that channel partners submit.|
|Partner manager|Accesses the Partner portal to manage their team, onboard new staff, register and track deals, and monitor the partner pipeline including opportunities, quotes, and orders. They can create quotes with quote management.|
|Enterprise partner agent|Fulfills cases that channel partners raise. Assigns cases to the appropriate support team, updates case status, and posts resolution notes.|

|User|Description|
|----|-----------|
|Channel partner manager|Manages the partner team in the Partner portal. Onboards new staff, registers and tracks deals, and monitors the partner pipeline, including opportunities, quotes, and orders.|
|Partner associate|Registers deals, creates quotes on behalf of customers, tracks orders, and raises cases. Can work with multiple channel partners at the same time.|

## Partner Relationship Management workflow

The following illustration describes the tasks involved in configuring and using Partner Relationship Management, organized by platform and persona\[Omitted image "prm-workflow-lucid.png"\] Alt text: Diagram showing PRM workflow tasks organized by platform and persona.

CRM Workspace is the enterprise-facing platform in Partner Relationship Management.

The CRM Workspace is the enterprise-facing platform in Partner Relationship Management. Enterprise admins, enterprise relationship managers, and enterprise partner agents use it to configure, manage, and monitor the partner ecosystem.

Enterprise admin:

1.  Configure Partner Relationship Management — set up programs, segments, and roles:
    -   Create partner programs \(for example, referral, reseller, authorized trainer\).
    -   Define partner segments and tier criteria \(for example, Silver, Gold, Platinum\).
    -   Assign roles to enterprise and channel partner users.
2.  Onboard channel partner organizations, register partner members, and assign them to the relevant programs and tiers.

Enterprise relationship manager:

1.  View and track all partner activity — deal registration, quotes, orders, and cases, from the Partner overview page
2.  Approve a deal registration submitted by the channel partner:
    -   Confirm no duplicate deal exists for the same customer and product.
    -   Approve the deal, locking it exclusively for that partner.
3.  Review the quote submitted by the channel partner:

    Verify pricing reflects the rates defined for the partner's program and segment tier.


Enterprise partner agent:

Fulfill cases raised by channel partners from the CRM Workspace

-   Assign cases to the appropriate support team.
-   Update case status and post resolution notes.
-   Case resolution status is updated in the Partner portal for the channel partner to track.

## Partner portal in Partner Relationship Management

The Partner portal is the channel partner-facing platform in Partner Relationship Management. Channel partner managers and partner associates use it to manage deals, quotes, orders, cases, and team members.

Channel partner manager:

1.  Onboard team members and register new staff on the Partner portal
2.  Register a deal on the Partner portal:
    -   Capture the customer name, product offerings, and estimated deal value.
    -   Submit for enterprise review; deal is approved by enterprise users and locked for that partner.

Partner associate:

1.  Track the order after the approved quote converts to a service:
    -   View order details and fulfillment progress.
    -   Manage attachments and download completed order documentation.
    -   Communicate with the enterprise team through comments and notes.
2.  Raise a support case from the Partner portal:
    -   Submit the case for enterprise review.
    -   Track case status and receive resolution updates from the enterprise partner agent.

## Partner Relationship Management benefits

|Benefit|Feature|Users|
|-------|-------|-----|
|Lock approved deals exclusively for the registering partner, preventing channel conflict and protecting partner commissions.||Enterprise relationship manager, channel partner manager, partner associate|
|Convert approved deals into enterprise pipeline opportunities. Partners can view pipeline stages and qualification status directly from the Partner portal.|[Install Opportunity Management for Channel Partners](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-opportunity-management-for-channel-partners.md)|Enterprise relationship manager, channel partner manager, partner associate|
|Create and submit quotes from the Partner portal. Quotes go through enterprise review and approval before finalization.|[Install Quote Management for Channel Partners](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-quote-management-for-channel-partners.md)|Enterprise relationship manager, partner associate|
|Track order status, manage attachments, and communicate with enterprise teams directly from the Partner portal, without switching to internal systems or email.|None|Partner associate|
|Raise, submit, and track support cases through the Partner portal. Enterprise agents fulfill cases from a centralized workspace and route them to the appropriate teams.|[Create cases for channel partners](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-cases-for-channel-partners.md)|Enterprise partner agent, channel partner manager, partner associate|
|View all partner activity — deals, opportunities, quotes, orders, and cases — in one workspace. Monitor partner engagement and pipeline health via real-time dashboards.|[CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/partner-workspace.md)|Enterprise admin, enterprise relationship manager, enterprise partner agent|
|Assign partners to programs and tiers to automatically apply accurate pricing, discounts, and enablement resources. A partner can belong to multiple programs, each with a single segment.|[Create Partner Programs on CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-partner-programs-on-workspace.md), [Configuring Segment Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-segment-management.md)|Enterprise admin, channel partner manager|
|Restrict data access by role and enforce cross-partner isolation so partners can only view their own data. Admins set granular access policies per entity.|[Roles and components installed with Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/roles-and-components-of-partner-relationship-management.md)|Enterprise admin|
|Register and manage deals using natural language. The Deal Registration Agent creates, drafts, updates and submits deal registrations, and adds, removes or verifies products against the catalog. It validates the details and submits the deal through the approval process, from the Now Assist panel or the Partner portal.|[Register a deal using conversationally using AI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/register-deal-using-agentic-ai.md)|Enterprise relationship manager, channel partner manager, partner associate|

## What to explore next

To learn more about configuring and using Partner Relationship Management, see:

-   [Configuring Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-prm.md)
-   [Use Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-prm.md)

