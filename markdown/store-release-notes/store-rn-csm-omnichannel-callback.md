---
title: Omnichannel Callback for Customer Service Management release notes
description: Version history for the Omnichannel Callback for Customer Service Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-csm-omnichannel-callback.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 3
breadcrumb: [ServiceNow Store - Customer Service Management version history release notes, ServiceNow Store version history release notes]
---

# Omnichannel Callback for Customer Service Management release notes

Version history for the Omnichannel Callback for Customer Service Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 1.8.5 - December 2026**
    -   Request an omnichannel native callback at the earliest available time or at a scheduled time from the Virtual Agent, Engagement Messenger, or Customer Service Portal.
    -   Reschedule or cancel a scheduled native callback.
    -   Agent-scheduled callback workflow:
    -   -   Callback creation: While working on a case or during an active interaction, the agent selects Schedule Callback. In the scheduling widget, the agent enters the customer's callback number, preferred date and time, reason for the call, and a short description. The widget displays the customer's time zone. The agent selects Schedule.
-   Callback task created: The system creates a callback task. The callback task state is set to Open.
-   Callback confirmation: A confirmation message is displayed indicating that the callback has been scheduled for the customer at the specified time. The message includes a link to the callback record.
-   Viewing and managing: Agents can view active callbacks from the Scheduled Callbacks list view and as tiles in the contextual side panel. From either view, agents can reschedule or cancel callbacks for the contact or consumer.
-   Reschedule: The agent can change the date and time of a scheduled callback at the customer's request. A confirmation message is displayed indicating that the callback has been rescheduled for the customer at the specified time.
-   Cancel: The agent can cancel callbacks that are no longer needed at the customer's request. A confirmation message is displayed indicating that the callback has been canceled for the customer.
-   **Version 1.8.3 - September 2026**

    New: Admins can now migrate the omnichannel callback plugin from legacy XML to Fluent SDK TypeScript format. The migration replaces legacy XML records with equivalent Fluent files, enabling streamlined development and deployment. All specified record types, including Script Includes, Business Rules, Client Scripts, Scheduled Script Execution, ACLs with role bindings, and UX Form Actions, are now available in the new format.

-   **Version 1.7.0 - July 2026**

    Minor defect fixes

-   **Version 1.6.0 - March 2026**
    -   Agent-scheduled callbacks
        -   In addition to customer-scheduled callbacks, agents can now create callbacks on behalf of customers from CSM Configurable Workspace. Agent-scheduled callbacks can be created from any omnichannel interaction \(chat, voice, email, messaging\) or case records. Agents can schedule, reschedule, and cancel callbacks.
            -   Agents can schedule callbacks on behalf of customers directly from an open Case page or a work-in-progress \(WIP\) Interaction page.
            -   Agents can reschedule or cancel callbacks from the callback task record page.
            -   Agents can view all scheduled callbacks in list view and open individual callback records for action.
            -   Agents can see related callbacks as a related list on both Case and Interaction pages for better context.
            -   Agents can easily identify agent-created callbacks through a new indicator displayed on the callback record page and in the callback context card within Workspace.
-   **Version 1.5.1 - December 2025**
    -   Equip agents to transfer the callback requests before dialing the call, enhancing flexibility in managing customer interactions.
    -   Enable scheduled callbacks, allowing customers to choose a preferred callback time in addition to the existing ASAP option.
    -   Facilitate agents toview the list ofqueues and other agents for easier callback transfers and efficient customer management.
    -   Capture callback reasons more effectively with the expanded Reason for Call field, which includes additional choice values.
-   **Version 1.4.0 - August 2025**
    -   Changes to support handling CCaaS asap callback on configurable workspace:
        -   Datamodel changes to support external callbacks and to show callback context to the agents
        -   APIs to enable CCaaS to create/update/route/close callback tasks in ServiceNow
        -   Show CCaaS related callback parameters in the AWA Inbox
-   **Version 1.3.2 - February 2025**

    Minor bug fixes.

-   **Version 1.3.0 - November 2024**

    Minor bug fixes.

-   **Version 1.2.1 - August 2024**

    Fixed minor issues.

-   **Version 1.2.0 - May 2024**

    Minor fixes.

-   **Version 1.0.7 - February 2024**

    Problem fixes and other issues.

-   **Version 1.0.6 - November 2023**

    Minor fixes.

-   **Version 1.0.5 - August 2023**

    Minor fixes.

-   **Version 1.0.4 - June 2023**

    Fixes.

-   **Version 1.0.3 - March 2023**

    Fixes.

-   **Version 1.0.0 - February 2023**

    Omnichannel Callback for Customer Service Management extends Omnichannel Callback capabilities to support CSM specific use cases. This includes customer experience, agent experience and CSM data model support.


**Parent Topic:**[ServiceNow Store - Customer Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-csm.md)

