---
title: Set up approvals prerequisites
description: Install the plugins, import the approval blueprint, and create the approval interface before you configure approvals for a ServiceNow CPQ implementation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/setup-approvals-prerequisites.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 2
keywords: [approvals, approval setup, approval plugins, approval blueprint, web embeddable]
breadcrumb: [Advanced Approval Management, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up approvals prerequisites

Install the plugins, import the approval blueprint, and create the approval interface before you configure approvals for a ServiceNow CPQ implementation.

## Before you begin

Role required: admin or sn\_adv\_appr\_mgmt.approval\_rule\_admin

## About this task

The setup tasks prepare the instance for approval rules, workflows, events, and stages.

## Procedure

1.  Install the required plugins.

    1.  Navigate to **All** &gt; **System Definition** &gt; **Plugins**.

    2.  Search for and install the following plugins if they aren't already installed.

        -   Advanced Approvals Plugin: provides the core approval management framework.
        -   Quote Management - Advanced \(sn\_quote\_mgmt\_adv\): required for approving transactions.
    3.  Confirm that all plugins show as active in the Plugins list.

2.  Request the approval tenant setting from ServiceNow Customer Support.

    1.  Contact ServiceNow Customer Support.

    2.  Provide the following information in your request:

        -   Your ServiceNow instance name.
        -   The request to enable the Microservices Approval Tenant Setting.
        -   Confirmation that the Advanced Approvals and Advanced Code plugins are installed.
    3.  Wait for Customer Support to confirm that the setting is active.

3.  Import the approval blueprint to seed the approval components.

    1.  Navigate to **All** &gt; **CPQ Administration** &gt; **Transaction** &gt; **Blueprint**.

    2.  Select **Export** to back up the current blueprint.

    3.  Navigate to **All** &gt; **CPQ Administration** &gt; **Utilities** &gt; **Matrix Loader**.

    4.  Import the blueprint.

    5.  Navigate to **All** &gt; **CPQ Administration** &gt; **Transaction** &gt; **Events**.

        Confirm that these six approval events are listed: Preview Approval, View Approval, Recall Approval Request, Request Approval, Approve Approval, and Cancel Approval.

    The import seeds the approval system events and integrations, including Get Approval State \(**txn.approval.getState**\) and Recall Approval \(**txn.approval.recall**\). It also seeds the rules Validate Approval Submission, Validate Approval Completion, and Validate Approval Revision, the rule groupings **txn.approval.submission**, **txn.approval.completion**, and **txn.approval.revision**, and the approval state field, *txn.approvalState*.

4.  [Create a web embeddable module for approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-web-embeddable-module-for-approvals.md).

    This step requires the sn\_embeddable\_core.emb\_admin role.

5.  [Configure approval events](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-approval-events.md).

6.  [Configure stages and entry criteria](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-stages-entry-criteria.md).


## What to do next

After approvals are configured, end users can submit approval requests from the approval interface. For more information, see Submit a quote for approval and Review and approve a submitted quote.

