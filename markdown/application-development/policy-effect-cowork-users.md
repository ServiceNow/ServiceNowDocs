---
title: Policy effects on ServiceNow Arc users
description: Your administrator's policies determine what ServiceNow Arc can do for you. You see the result as approval prompts and blocked actions, and you can narrow some permissions yourself.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/policy-effect-cowork-users.html
release: brazil
topic_type: concept
last_updated: "2026-09-29"
reading_time_minutes: 1
keywords: [approval prompts, Always Allow, user controls, second factor]
breadcrumb: [Policy management and governance in ServiceNow Arc, Explore, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Policy effects on ServiceNow Arc users

Your administrator's policies determine what ServiceNow Arc can do for you. You see the result as approval prompts and blocked actions, and you can narrow some permissions yourself.

You can't see or change policy records. What you experience is the result:

-   **Approval prompts**

    A card describes an action before it runs and asks you to approve or deny it. For some actions, the card offers **Always Allow**, which saves your decision.If you use more than one ServiceNow instance, your primary instance's policy decides which actions need approval on every instance. An action you approve with **Always Allow** is approved in every chat and on every instance, not only the one where you approved it.

-   **Blocked actions**

    When a policy blocks an action or an external network call, Arc tells you why.

-   **Read only work**

    Commands that only read are exempt from prompts, so routine work isn't interrupted.


## Controls you can set

These controls can only narrow what your administrator allows.

|Control|Where|What it does|
|-------|-----|------------|
|Microsoft 365 connector scopes|**Settings** &gt; **Connectors**|For each capability, choose **Allow**, **Ask me first**, or **Deny**. If your administrator limits a capability, it shows **Set by your organization**, and only the choices within that limit are available. For more information, see [Manage Microsoft 365 action permissions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/set-m365-permissions.md).|
|Saved approvals|**Settings** &gt; **Approvals**|See every **Always Allow** decision you've made, and revoke any of them.|
|Approval mode|**Settings** &gt; **Approvals**|Choose whether new chats start in **Standard** or **Auto** mode, when your administrator makes auto mode available.|
|Soft deletes|**Settings** &gt; **General**|Keep deleted files recoverable in a dump folder instead of removing them right away.|

**Parent Topic:**[Policy management and governance in ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/policy-management-cowork.md)

