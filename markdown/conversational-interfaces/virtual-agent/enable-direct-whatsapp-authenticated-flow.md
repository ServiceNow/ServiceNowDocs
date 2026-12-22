---
title: Enable the authenticated user flow for WhatsApp
description: Enable the authenticated user flow so that requesters can sign in with their ServiceNow account from a WhatsApp conversation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/conversational-interfaces/virtual-agent/enable-direct-whatsapp-authenticated-flow.html
release: brazil
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
breadcrumb: [Configure, WhatsApp Cloud API, Integrate VA with messaging apps, Conversational Integration apps for Virtual Agent, Conversational Interfaces]
category: translation-type:source
solution_area: Platform
solution_area_id: SOLU014
---

# Enable the authenticated user flow for WhatsApp

Enable the authenticated user flow so that requesters can sign in with their ServiceNow account from a WhatsApp conversation.

## Before you begin

Role required: admin

## About this task

When the authenticated user flow is enabled, a requester who sends a message on WhatsApp receives a link to the ServiceNow login page. After the requester logs in, a confirmation page asks them to confirm that their WhatsApp account is linked to their ServiceNow account. This flow is disabled by default.

## Procedure

1.  Navigate to **All**, and then enter `sys_cs_provider.list` in the navigation filter.

2.  In the Provider Channels list, select **VA WhatsApp Adapter Provider**.

3.  Select the **Allow account linking** check box.

4.  Select **Update**.

5.  Make sure that your requesters have the role required to open the account linking page.

    1.  Navigate to **All**, and then enter `sys_security_acl.list` in the navigation filter.

    2.  Open the access control record named `account_linking_confirmation` that has the type `ui_page` and the operation `read`.

    3.  In the Requires role list, add the roles that your requesters have.

    4.  Select **Update**.

    By default, only users with the **snc\_internal** role can open the account linking page. Requesters without a required role see the message `Security constraints prevent access to requested page`.


## Result

Requesters who message your WhatsApp business number can sign in with their ServiceNow account. To finish linking, the requester selects **Confirm** on the confirmation page.

**Note:** The confirmation link expires in 5 minutes. If the link expires, the requester must start the sign-in again from WhatsApp.

**Parent Topic:**[Configure Conversational Integration with WhatsApp \(WhatsApp Cloud API\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/virtual-agent/messg-direct-whatsapp-configure.md)

