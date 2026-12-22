---
title: Configuring Advanced Approval Management
description: Install the Advanced Approval Management application to build workflows that automate the approval process for Sales Customer Relationship Management entities such as customer quotes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/order-management/configuring-advanced-approval-management.html
release: australia
topic_type: concept
last_updated: "2026-03-23"
reading_time_minutes: 4
keywords: [configure]
breadcrumb: [Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configuring Advanced Approval Management

Install the Advanced Approval Management application to build workflows that automate the approval process for Sales Customer Relationship Management entities such as customer quotes.

## Configuration overview

## Advanced Approval Management configuration overview

Configuring the Advanced Approval Management involves the following sections:

-   Environment Setup: Establish the system foundation by installing required plugins, enabling approval functionality, and configuring the user interface.
-   Approval Configuration: Create business-specific approval rules, conditions, and workflows for your entities \(for example, quotes, orders\) that requires approval management.

**Prerequisite**: Ensure the necessary roles are added and configured, if not already, to configure Advanced Approval Management and manage approvals. For more information, see [Advanced Approval Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/advanced-approval-management-reference.md) and [Components installed with Sales Common](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/components-installed-sales-common.md).

1.  [Install Advanced Approval Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/install-advanced-approval-management.md).

    You can install the Advanced Approval Management application \(sn\_adv\_appr\_mgmt\) if you have the admin role.

    **Note:** The plugin for the Sales Customer Relationship Management application for which you are creating workflows, such as Quote Management, must also be installed.

2.  [Create an approval configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/create-approval-configuration.md).

    Create an approval configuration for a Sales Customer Relationship Management entity, such as quotes. An approval configuration contains the approval elements that you define to automate approval workflows: conditions that trigger approval workflows, approval rules, approval chains, and approval users and groups. Starting with the 1.0.1 release, you can enable certain features for the configuration, namely approval request consolidation, escalations, and email reminder features.

3.  [Create conditions that trigger approval workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/set-approval-trigger-conditions.md).

    Define one or more conditions that apply company policies, such as legal or pricing guidelines, to trigger an approval workflow. Also enable the smart reapprovals feature, which allows previous approvals to be used for a resubmitted approval.

4.  [Create approval rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/create-approval-rules.md).

    Create approval rules that define the approval criteria and approvers for an approval step.

5.  [Create approval chains](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/create-approval-chain.md).

    Optionally create approval chains that control the sequence in which two or more approvals are run.

6.  [Define an approval user](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/create-approval-users.md).

    Define the approver and the associated approval rule that they review during the approval process.

7.  [Define an approval group](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/create-approval-groups.md).

    Define the group that can approve requests for a specified approval rule.

8.  [Set up approval notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/setting-up-approval-notifications.md) to deliver approval status to requesters and inform approvers of approval rejections.

    You can customize these system notifications if needed.

9.  [Configure granular delegation rules for an approver](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/configure-approval-delegation.md) if your organization uses Employee Service Management and your approvers want to delegate approval tasks when they're not available or away from work.

## Configuration workflow

The following workflow illustrates the end-to-end process for configuring the Advanced Approval Management:

1.  Complete all [environment setup tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/setup-approvals-prerequisites.md) to establish the system foundation.
2.  Create an approval configuration for your entity \(quote, order, or other Sales Customer Relationship Management entity\).
3.  Define trigger conditions that specify when approval workflows should be initiated.
4.  Create approval rules that define approval criteria and assign approvers.
5.  Optionally create approval chains to orchestrate complex multi-step approval sequences.
6.  Assign individual approvers and approver groups to approval rules.
7.  Configure system notifications to inform requesters and approvers of approval status.
8.  Configure granulation delegation if your organization is using Employee Service Management and your approvers want to delegate their approval tasks to another employee.

**Related topics**  


[Advanced Approval Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/explore-advanced-approval-for-sales.md)

[Using Advanced Approval Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/using-advanced-approval-management.md)

[Notifications in Advanced Approval Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/setting-up-approval-notifications.md)

[Advanced Approval Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/advanced-approval-management-reference.md)

