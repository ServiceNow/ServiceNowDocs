---
title: Manage your ServiceNow instances in Arc
description: Check or renew the connection to a ServiceNow instance, change its label, or disconnect an instance you no longer need.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/manage-servicenow-instances-arc.html
release: brazil
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 1
keywords: [disconnect instance, reconnect instance, Disconnect and log out, secondary instance]
breadcrumb: [Primary and secondary instances in Arc, Use, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Manage your ServiceNow instances in Arc

Check or renew the connection to a ServiceNow instance, change its label, or disconnect an instance you no longer need.

## Before you begin

Role required: sn\_app\_arc.user

## About this task

-   When you disconnect a secondary instance, Arc removes its saved login. Chats on it stay in your history but can't take new messages until you reconnect it.
-   You can't disconnect your primary instance and stay logged in. Disconnecting it logs you out of Arc. Your secondary instances are saved and reconnect when you log back in, and the instance you log in with is set to your primary instance.

## Procedure

1.  Select **Settings**.

2.  Select **Connectors**, and on the ServiceNow connector, select the **Manage instances** icon.

    Each instance card shows its role, **Primary** or **Secondary**, and its connection status.

3.  On the instance card, choose an action.

    -   To check the connection, select the **Test connection** icon on the card.
    -   To change the instance's short name, select the **Edit label** icon.
    -   To log in again after the connection expires or fails, open the **More actions** menu, and select **Reconnect**.
    -   To remove a secondary instance, open the **More actions** menu, select **Disconnect**, and then select **Disconnect** to confirm.
    -   To disconnect your primary instance, open its **More actions** menu, select **Disconnect and log out**, and confirm.

**Parent Topic:**[Primary and secondary instances in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/multiple-servicenow-instances-arc.md)

