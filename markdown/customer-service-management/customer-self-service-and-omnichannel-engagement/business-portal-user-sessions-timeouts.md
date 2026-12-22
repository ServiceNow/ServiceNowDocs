---
title: Business and Consumer portal usage calculation
description: Track how your customers and employees are using the portal. The Customer Portal Usage dashboard provides information about portal visits resulting in session counts.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/customer-self-service-and-omnichannel-engagement/business-portal-user-sessions-timeouts.html
release: brazil
product: Customer Self-service and Omnichannel Engagement
classification: customer-self-service-and-omnichannel-engagement
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Configure Business and Consumer Portal, Configure portals, Set up self-service, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Business and Consumer portal usage calculation

Track how your customers and employees are using the portal. The Customer Portal Usage dashboard provides information about portal visits resulting in session counts.

To view the Customer Portal Usage dashboard, navigate to **Customer Service** &gt; **Administration** &gt; **Portal Usage**.

**Note:** You can ignore the bot session usage that is captured as part of this dashboard.

A user session is a period of activity on the Customer service portal, Consumer Service Portal, or Business and Consumer portal by any of the following session types:

-   Guest session: Session where the user isn't logged in
-   Bot session: Separate count of sessions generated due to bots and crawlers
-   External session: Session where the user is an external user, typically a customer, or consumer who is logged in

The aggregate session count is based on the following calculations:\[Omitted image "aggregate-session-count-csp.png"\] Alt text: The infographic displays the calculation for aggregate session count by subtracting guest sessions and bot sessions, and then adding external sessions..

A user session times out after a specific period of inactivity.

User access to the self-service portals is tracked as follows: per session, per day, and per portal. If the same user logs in from multiple browsers or devices, each login is counted as a separate visit. Each first call of a portal page starts a session and, the usage metrics are calculated for the 24 hours window.

The default session timeout is 30 minutes. This setting can be adjusted using a system property. For more information about modifying the session timeout setting, see [Manage user sessions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/c_ManageUserSessions.md).

## Site visit calculation examples

A user logs in, logs out, and then logs in again.

|Step|User activity|Billable count incremented|
|:---|:------------|:-------------------------|
|1|User visits the portal as an anonymous or guest user|Yes|
|2|User logs in|No|
|3|User logs out|No|
|4|User logs in immediately after logging out|Yes|

A user logs in and continues the session past midnight:

|Step|User activity|Billable count incremented|
|:---|:------------|:-------------------------|
|1|User visits the portal as an anonymous or guest user|Yes|
|2|User logs in|No|
|3|User session continues past midnight|**Yes**|
|4|User logs out|No|

**Related topics**  


[Usage calculation of self-service experiences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown)

