---
title: Primary and secondary instances in Arc
description: Connect ServiceNow Arc to more than one ServiceNow instance. Your primary instance governs how Arc runs, and you can work on it or on any secondary instance you add.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/multiple-servicenow-instances-arc.html
release: australia
topic_type: concept
last_updated: "2026-12-07"
reading_time_minutes: 2
keywords: [multiple instances, primary instance, secondary instance, multi instance]
breadcrumb: [Use, ServiceNow Arc, Enable AI experiences]
---

# Primary and secondary instances in Arc

Connect ServiceNow Arc to more than one ServiceNow instance. Your primary instance governs how Arc runs, and you can work on it or on any secondary instance you add.

Arc can connect to all your ServiceNow instances and keep the work for each one separate.

## Instance roles

-   **Primary instance**

    The instance you log in with when you set up Arc. There's only one. The primary instance governs how Arc runs: its policy determines which actions require approval on every instance, and it provides AI access, authenticator setup, and app updates.

-   **Secondary instance**

    Any instance you add after setup. Arc uses a secondary instance only for the work you do on it. Each secondary instance has its own login.


Your administrator decides whether you can add secondary instances.

## Chats and schedules

Each chat runs on one instance. You select the instance before you send the first message, and every ServiceNow action in that chat goes to that instance only. The instance label at the top of the chat shows which instance the chat uses. To work on another instance, start a new chat.

Each schedule also runs on one instance. Schedules don't move to a different instance automatically, even when the instance isn't connected.

## Disconnecting and logging out

Disconnecting a secondary instance makes its chats read only until you reconnect it, and disconnecting your primary instance logs you out of Arc. For more information, see [Manage your ServiceNow instances in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/manage-servicenow-instances-arc.md).

## Work with instances

-   [Add a secondary ServiceNow instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/add-secondary-instance-arc.md)
-   [Select the ServiceNow instance for a chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/choose-instance-chat-arc.md)
-   [Manage your ServiceNow instances in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/manage-servicenow-instances-arc.md)

-   **[Add a secondary ServiceNow instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/add-secondary-instance-arc.md)**  
Connect ServiceNow Arc to another ServiceNow instance, alongside your primary instance, so that you can work on both from Arc.
-   **[Select the ServiceNow instance for a chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/choose-instance-chat-arc.md)**  
Select which connected ServiceNow instance a chat works on before you send the first message, so that every ServiceNow action in the chat goes to that instance.
-   **[Manage your ServiceNow instances in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/manage-servicenow-instances-arc.md)**  
Check or renew the connection to a ServiceNow instance, change its label, or disconnect an instance you no longer need.

**Parent Topic:**[Using ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/servicenow-cowork-using.md)

