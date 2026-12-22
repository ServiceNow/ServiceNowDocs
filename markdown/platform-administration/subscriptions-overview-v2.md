---
title: Managing your subscriptions in Subscription Management
description: View a summary of product subscriptions for your instance and account in Subscription Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/subscriptions-overview-v2.html
release: brazil
topic_type: concept
last_updated: "2026-11-13"
reading_time_minutes: 4
breadcrumb: [Explore, Subscription Management, Get started, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Managing your subscriptions in Subscription Management

View a summary of product subscriptions for your instance and account in Subscription Management.

## Key benefits

-   Determine whether you have any over-allocated subscriptions.
-   Check for unallocated subscriptions that you can allocate to maximize usage and give users entitlement to ServiceNow products.
-   Determine whether any custom tables in the global scope or any custom applications aren't mapped to subscriptions.
-   Stay in compliance by monitoring the **Status** column in the list of product subscriptions.

\[Omitted image "subscription-management-overview.png"\] Alt text: Overview of product subscriptions.

## Accessing product subscription overview information

View subscription overview information on the **Overview** tab in Subscription Management by navigating to **Admin** &gt; **Subscription Management** or **All** &gt; **Subscription Management** &gt; **Subscription Management**.

The usage\_admin, sn\_sub\_man.admin, or admin roles are required to view and edit Subscription Management.

## Accessing user-based subscription information

Allocation details and status for user-based subscriptions are hidden from the Subscription Management overview to help prevent inaccuracy when allocations are incomplete. Contact your account executive for complete user-based subscription allocation details.

## Use cases

View insights and unmapped global custom tables and custom applications.

-   Review over-allocated subscriptions and available subscriptions.
-   Determine whether any custom tables and custom applications on your instance aren't mapped to a valid product subscription. You must map custom tables and custom applications that you create to a product subscription.

View a summary of your instance-level entitlements in the **Instance entitlements** tab.

-   Identify when subscriptions are over-consumed and view insights into actions you can take to maximize subscription usage.
-   View product subscription details by selecting the product name.
-   Identify which type of subscriptions you have by viewing the values in the **Type** column. The subscription type determines the properties and attributes of the product subscriptions that your company receivesand whether to allocate subscriptions manually.

    -   Per-user subscriptions are automatically allocated by role for administrators that haven't manually allocated per-user subscriptions before. If an administrator has manually allocated per-user subscriptions in the past, they can continue to make manual allocations. Capacity, unrestricted user, and unlimited subscriptions are allocated on your instance automatically. Display-only subscriptions aren't measured on your instance.
    -   Product subscriptions provide entitlements for different applications and can include different add-ons.
    For more information, see [Types of subscriptions in Subscription Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/types-subscription-v2.md).

-   Determine whether your subscription allocations are in compliance by viewing the values in the **Status** column. Adjust allocations if subscriptions are over-allocated.

    -   **Compliant**

        The number of allocated subscription entitlements is lower than the number of purchased subscriptions.

    -   **Near capacity**

        The number of allocated subscription entitlements exceeds the threshold for your instance. You define the threshold on the **Settings** tab.

    -   **Even**

        The number of allocated subscription entitlements equals the number of purchased subscription entitlements.

    -   **Over-allocated**

        The number of allocated subscription entitlements exceeds the number of purchased subscription entitlements.

    -   **Account-level only**

        The subscription allocation status isn't calculated. Only applies to Creator Plus products.

    You can customize the near capacity threshold for your instance by navigating to the **Settings** tab and selecting the **Consumption status** tab. For more information, see [Configure subscription allocation status in Subscription Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/configure-subscription-allocation-status-v2.md).

-   View a summary of the Creator Plus subscriptions on the instance that you're currently accessing.
    -   View the total number of Creator Plus subscriptions that your company has purchased in the **Purchased** column.
    -   Monitor the total number of Creator Plus allocations on your current instance in the **Allocated** column. Contact your account executive for up-to-date information about per-user subscription allocations.

View a summary of your account-level entitlements in the **Account entitlements** tab.

-   View an account-level summary of Now Assist usage.
    -   View the aggregated total of Now Assist usage entitlements from all the subscriptions that your account has purchased in the **Purchased** column.
    -   View the total number of Now Assist usage entitlements consumed across all your instances in the **Allocated** column.
    -   View additional details about Now Assist usage by selecting the product name.
-   View an account-level summary of Now Assist creators.
    -   View the total number of Creator Plus subscriptions that your account has purchased in the **Purchased** column.
    -   Monitor unique Creator Plus allocations across all your instances by checking the **Allocated** column.

        **Note:** Users allocated to a Creator Plus subscription on multiple instances are automatically de-duplicated in the count on the **Account entitlements** tab. When a user is allocated to a Creator Plus subscription on more than one instance, that user counts toward the allocation total only once.

    -   View additional details about Now Assist creators by selecting the product name.
-   View an account-level summary of your cloud capacity.
    -   View the total amount of cloud capacity that your account has purchased in the **Purchased** column.
    -   View the total amount of cloud capacity consumed across all your instances in the **Allocated** column.
    -   View additional details about cloud capacity by selecting the product name.

## Reports

|Title|Type|Source Table|Description|
|-----|----|------------|-----------|
|Insights|List|Subscription Insights definition \[sn\_sub\_man\_st\_subscription\_insights\]|List of over-allocated subscriptions and available subscriptions.|
|Unmapped global custom tables|Single Score|Custom Table Inventory \[ua\_custom\_table\_inventory\]|Count of custom tables that aren't mapped to a subscription.|
|Unmapped custom applications|Single Score|Custom Table Inventory \[ua\_custom\_table\_inventory\]|Count of custom applications that aren't mapped to a subscription.|

