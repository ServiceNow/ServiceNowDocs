---
title: Create approval chains
description: Optionally create approval chains that control the sequence in which two or more approval rules \(steps\) are run.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-approval-chain.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Create an approval configuration, Advanced Approval Management, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create approval chains

Optionally create approval chains that control the sequence in which two or more approval rules \(steps\) are run.

## Before you begin

Role required: sn\_adv\_appr\_mgmt.approval\_rule\_admin, sn\_adv\_appr\_mgmt.approval\_rule\_writer

## About this task

Use chains to control the execution of approval steps that are run based on the approval rule order:

-   Within a chain, steps run sequentially.
-   Across chains, chains can run sequentially or in parallel, based on the chain order value. Chains with the same order value run in parallel.
-   A chain starts only after every chain with a lower Order is approved.
-   Rules that aren't in a chain are in the General chain. They start when the request is submitted, run in parallel, and don't hold up other chains.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Advanced Approvals** &gt; **Approval Chain**.

4.  Select **New**.

5.  Enter the **Name** of the approval chain.

6.  Enter the **Order** in which the approval chain is to be run.

    Chains with a lower **Order** run before chains with a higher **Order** in the approval workflow sequence. For example, a chain with Order 2 starts after all chains with Order 1 are approved.

7.  Select the **Approval configuration** that identifies the Sales Customer Relationship Management entity for the approval workflows, such as Quote.


