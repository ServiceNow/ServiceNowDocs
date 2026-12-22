---
title: Add a secondary ServiceNow instance
description: Connect ServiceNow Arc to another ServiceNow instance, alongside your primary instance, so that you can work on both from Arc.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/add-secondary-instance-arc.html
release: brazil
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 1
keywords: [secondary instance, add instance, multiple instances]
breadcrumb: [Primary and secondary instances in Arc, Use, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Add a secondary ServiceNow instance

Connect ServiceNow Arc to another ServiceNow instance, alongside your primary instance, so that you can work on both from Arc.

## Before you begin

-   Your administrator allows secondary instances for your policy.
-   You have an account on the instance you add.

Role required: none

## Procedure

1.  Select **Settings**.

2.  Select **Connectors**, and on the ServiceNow connector, select the **Manage instances** icon.

3.  Select **Add secondary**.

4.  In the **Instance URL** field, enter the instance name or the full instance URL.

5.  In the **Label** field, enter a short name for the instance.

6.  Under **Sign-in method**, select how you log in.

    -   **Sign in within Arc**: Enter a password or PIN in Arc. This option is selected by default.
    -   **Sign in via browser**: Use any login method that your ServiceNow instance offers.
7.  Select **Add Instance**.

    The instance card shows `Signing in...`, and for browser login, the ServiceNow login page opens in your browser. To stop, select **Cancel** on the card.

8.  Log in with your account on that instance.

    The card shows the instance with the **Secondary** label and **Connected**. If Arc can't reach the instance, you can try again and reconnect.


## What to do next

To use the instance, start a chat on it. For more information, see [Select the ServiceNow instance for a chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/choose-instance-chat-arc.md).

**Parent Topic:**[Primary and secondary instances in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/multiple-servicenow-instances-arc.md)

