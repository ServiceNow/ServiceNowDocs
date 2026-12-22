---
title: Approvals in Arc
description: Before ServiceNow Arc takes a sensitive action, such as changing a record, deleting a file, or sending email, it pauses and asks for your approval. Your administrator's policy decides which actions need it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/approvals-arc.html
release: australia
topic_type: concept
last_updated: "2026-12-09"
reading_time_minutes: 3
keywords: [approvals, approval card, Always Allow, auto mode, TOTP]
breadcrumb: [Use, ServiceNow Arc, Enable AI experiences]
---

# Approvals in Arc

Before ServiceNow Arc takes a sensitive action, such as changing a record, deleting a file, or sending email, it pauses and asks for your approval. Your administrator's policy decides which actions need it.

## When Arc asks

When an action needs your approval, an approval card appears in the chat, and the task pauses until you respond. The card says what the action does and what's at stake. If you're in another chat or another app, a banner or a desktop notification lets you know.

Commands that only read data don't need approval, so routine work isn't interrupted. When a policy blocks an action, Arc tells you why.

If you use more than one ServiceNow instance, your primary instance's policy decides which actions need approval on every instance.

## Your choices

-   **__Allow__**

    Arc takes the action and allows it for the rest of the task.

-   **__Always Allow__**

    Arc takes the action and doesn't ask again for that type of action. Only some actions offer this choice.

-   **__Deny__**

    Arc doesn't take the action.


If you set up TOTP authorization, you also enter a code from your authenticator app to approve sensitive actions.

## Auto mode

When your administrator makes auto mode available, you can turn it on for a chat. An AI model reviewer then approves some actions for you and sends the rest to you as approval cards. Steps it approves show **Auto-mode allowed this**. The reviewer is an AI model, so its decisions can be wrong, and actions your organization always wants a person to approve still come to you.

## Review what you've allowed

In **Settings** &gt; **Approvals**, you can see every **Always Allow** decision you've made, revoke any of them, and choose whether new chats start in auto mode.

## Work with approvals

-   [Respond to approval requests in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/respond-approval-requests.md)
-   [Use auto mode in an Arc chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/use-auto-mode-chat.md)
-   [Review and revoke standing approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/review-revoke-approvals.md)
-   [Set up TOTP authorization for sensitive actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/setup-totp-security.md)
-   [Approve or reject an action from a notification in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/respond-approval-notification.md)

For how your administrator's policy shapes what you see, see [Policy effects on ServiceNow Arc users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/policy-effect-cowork-users.md).

-   **[Respond to approval requests in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/respond-approval-requests.md)**  
Respond to the approval requests that Arc shows before it takes a sensitive action, such as changing a record or deleting a file.
-   **[Use auto mode in an Arc chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/use-auto-mode-chat.md)**  
Switch a chat to auto mode so that a safety check approves lower risk actions for you, and set the mode that new chats start in.
-   **[Review and revoke standing approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/review-revoke-approvals.md)**  
Review the actions you have allowed Arc to take without asking, and revoke any you no longer require.
-   **[Set up TOTP authorization for sensitive actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/setup-totp-security.md)**  
Require a time based one time password \(TOTP\) code before you approve a sensitive action, such as changing records, deleting files, or sending messages for you.

**Parent Topic:**[Using ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/servicenow-cowork-using.md)

