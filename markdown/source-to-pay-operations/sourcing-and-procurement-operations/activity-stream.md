---
title: Activity stream
description: Track the updates on a selected purchase by navigating to the Activity tab. The activity stream shows the progress that your order has made since the time you placed it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/sourcing-and-procurement-operations/activity-stream.html
release: brazil
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Shopping Hub, Explore, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Activity stream

Track the updates on a selected purchase by navigating to the **Activity** tab. The activity stream shows the progress that your order has made since the time you placed it.

The activity stream on the purchase line or purchase order line displays updates for the parent sourcing request, negotiation, purchase requisition, and purchase order. It also displays updates for purchasing tasks associated with the parent or with the purchase line.

For each activity stream update, the following text is displayed before showing the update from the old value to the new value: “`<Object name> <Number>` has been updated with the following changes". For example, if the purchase line is within the context of a sourcing request, it displays: “Sourcing Request SRC0001001 has been updated with the following changes”.

You can also perform the following actions in the **Activity** tab.

-   **Compose**:

    You can compose a message and post it as a comment in the activity stream. You can also tag a person you want to address, with "`@<primary contact name>`", in the **Comments** field. An instructional message is displayed above the Compose section which dynamically shows who the primary contact is for the associated purchasing task. An email notification is sent to the user who is tagged such that they know when they have been mentioned in an activity stream post.

-   **Watchlist**:

    Business owners can view and edit the watchlist users from the purchase requisition in **My purchases**. You can do this only while the purchase requisition is still in open state \(not in complete, cancelled or rejected state\). Alternatively, you can view and edit the **Watchlist** from the **Reason for purchase** page. For more information, see [Add users to the watchlist of the purchase](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/add-users-watchlist-purchase.md). By default, you can add up to 20 users in the watchlist. You can modify this value by configuring the `sn_shop.watchlist.user.limit` system property.


Updates to the following fields on the respective parent objects are displayed in the activity stream of the purchase line or purchase order line:

-   Sourcing request
    -   **Status**
    -   **Assigned to**
    -   **Product name**
    -   **Employee requirements**
    -   **Sourcing request details**
-   Negotiation
    -   **State**
    -   **Assigned to**
    -   **Negotiation type**
    -   **Negotiation outcome**
    -   **Negotiation objectives**
    -   **Close notes**
-   Purchase requisition
    -   **State**
    -   **Assigned to**
    -   **Cost center**
    -   **Total amount**
-   Purchase order
    -   **Status**
    -   **Cost center**
    -   **Total amount**
-   Purchasing tasks
    -   **Assigned to**
    -   **Assignment group**
    -   **State**

**Parent Topic:**[Shopping Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/shopping-hub-overview.md)

