---
title: Exploring Deal Registration
description: A deal registration moves through a defined life cycle, from submission to approval and conversion. Approvals and tasks help your teams track the work associated with each deal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/explore-deal-registration.html
release: brazil
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 3
breadcrumb: [Partner Relationship Management, Explore, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Exploring Deal Registration

A deal registration moves through a defined life cycle, from submission to approval and conversion. Approvals and tasks help your teams track the work associated with each deal.

Deal registration provides channel partners exclusive rights to work on a particular deal or customer for a period of time. Deal registrations and deal registration line items help to manage and track the products that are associated with submitted deal registrations. The Deal Registration application \(sn\_prm\_dr\) gives enterprises and channel partners a shared record of deal activity.

After a channel partner registers a deal, your teams review and approve the deal and complete the work that is associated with it.

## Key benefits of Deal Registration

The Deal Registration application \(sn\_prm\_dr\) offers the following benefits to channel partners:

-   Deal registration forms that support multiple models, products, or partner programs.
-   Reduced manual follow-up for tracking deal registrations and related information.
-   Flexibility for channel partners to create deal registrations.
-   Deal life cycle tracking through the enterprise CRM system to convert registrations to opportunities.

## Deal life cycle states

A deal registration moves through these states:

1.  **Draft**: Deal is created but not yet submitted.
2.  **Submitted**: Deal is submitted for initial review.
3.  **Under Review**: Deal is being evaluated by internal team.
4.  **Pending Approval**: Deal is routed through approval workflow.
5.  **Approved**: Deal receives all required approvals.
6.  **Closed**: Deal work is completed, or the deal is rejected, marked as a duplicate, or converted to an opportunity.
7.  **Cancelled**: Deal is cancelled and no longer active.

## User personas in Deal Registration

Deal registration involves several key personas:

-   Deal initiators \(partner B2B and B2C\): Create, edit, and submit deal registrations from the partner portal.
-   Deal agents \(Enterprise B2B and B2C\): Create deals, preview and submit for approval, and manage tasks.
-   Enterprise relationship managers: Oversee deals under their hierarchy.
-   Enterprise contributors: Manage deals for their channel partners.
-   Deal registration admin: Configure approval rules, and manage all deal records and tasks.
-   Deal approvers: Approve or reject deal registrations that are pending approval.
-   Internal team members: Work on deal-related tasks such as account creation and conformance review.

## Deal registration approvals

Deal registration approvals provide a configurable workflow to verify that deals are reviewed and approved by the appropriate team members. They use the [Advanced Approval Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/explore-advanced-approval-for-sales.md) framework to create multi-step, configurable approval chains.

The approval process has two layers: configuration and runtime. During configuration, an administrator sets up approval configurations, trigger conditions \(when approvals are needed\), approval rules \(who approves\), and approval chains \(the sequence of approvers\). At runtime, users submit deals for approval, and the system routes approval requests to the appropriate approvers based on the configuration.

When you submit a deal for approval, you see a preview showing which approvers receive the request and in what order. After approval by all required approvers, the deal moves to the approved state.

Key approval concepts:

-   Approvals are based on trigger conditions, for example, deal size is less than $1 million.
-   Approval rules determine who receives approval requests based on deal characteristics.
-   Deal agents can submit any deal for approval, not just deals they created.
-   Approvers must be explicitly assigned an approver role to access approval requests.
-   Approvals can have multiple steps with sequential or parallel review.

For more information, see [Deal Registration approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/deal-registration-approvals-overview.md).

## Deal registration tasks

Deal registration tasks provide a centralized way to organize and track all work items associated with a deal.

-   Tasks can be created when a deal is in the **Submitted**, **Under Review**, **Pending Approval**, or **Approved** state.
-   Tasks can be assigned to any internal ServiceNow® user, beyond deal agents.
-   Users who are assigned a task automatically receive the deal registration task fulfiller role \(sn\_prm\_dr.deal\_reg\_task\_fulfiller\) to work on it.
-   Each deal can have zero to many tasks based on work requirements.
-   Tasks are visible in the Partner CRM Workspace but not on the Partner portal.
-   When a deal is archived or deleted, all associated tasks are automatically archived or deleted.

For more information, see [Deal registration tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/deal-registration-tasks.md).

**Related topics**  


[Configure Deal Registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-deal-registration.md)

[Use Deal Registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-deal-registration.md)

