---
title: Control Web Automation access for Arc users
description: Turn Web Automation on or off for the users a policy covers, choose which sites it and the sandbox can reach when no network rule names them, and require users to confirm before ServiceNow Arc opens a site.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/browser-network-access-arc.html
release: brazil
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 5
keywords: [browser\_feature, browser\_network, agent\_runtime\_network, capability overrides, network rules, browser\_open]
breadcrumb: [Configure, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Control Web Automation access for Arc users

Turn Web Automation on or off for the users a policy covers, choose which sites it and the sandbox can reach when no network rule names them, and require users to confirm before ServiceNow Arc opens a site.

## Before you begin

Role required: sn\_app\_arc.admin

## About this task

You control Web Automation with three settings on an agent policy, in this order: the **browser\_feature** capability turns it on or off, network rules and the **browser\_network** default decide which sites it can open, and the **browser\_open** tool gate decides whether users confirm before Arc opens a site.

Network rules take precedence. A site that a network rule names is allowed or denied as the rule says. For a site that no rule names, the **browser\_network** default decides.

-   Network rules apply to the sandbox, where the agent runs commands and calls APIs, and to Web Automation. The sandbox appears as **Agent runtime** in a rule's **Applies To** field, and as **agent\_runtime\_network** in capability overrides. A host that a rule names is allowed or denied as the rule says. If more than one rule matches a host, the most specific host wins, such as `ok.example.com` over `*.example.com`. Between rules for the same host, the policy with the lower priority number wins, then Enforce over Audit, then Deny over Allow. When the browser default is `read` or `allow`, a Deny rule blocks its host on every port and protocol. For a host that no rule names, each of them follows its own default, which you set with a capability override. Both defaults start as deny.
-   Whatever the settings, the browser refuses addresses on the user's computer or private network. A site you allow by name isn't checked for resolving to a private address, so allow only hosts you trust. Your primary instance is reachable over HTTPS unless a network rule denies it. Secondary instances aren't exempt. Like any other site, they follow your network rules, and then the browser default. With the default set to `deny`, add a network rule that allows them. For what users see when a site is blocked, see [Web Automation in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/in-app-browser-arc.md).
-   The browser reads network rules this way:

    -   `example.com` matches only that host. `*.example.com` matches its subdomains at any depth, but not `example.com` itself.
    -   A blank port means 443, and a blank protocol means HTTPS. For an http site, set **Protocol** to HTTP or Any, and **Port** to 80.
    -   For the browser, **Enforcement** set to **Audit** allows the site and logs it, and **Disabled** skips the rule. A Deny rule set to **Audit** doesn't block the site. It only logs it. To block the site, set **Enforcement** to **Enforce**.
    -   The browser applies exact hosts and `*.example.com` wildcards. An Allow rule with any other host, such as an IP range, has no effect.

**Warning:** If an enforced Deny rule uses a host the browser can't apply, such as an IP range, the browser blocks every site except your primary instance. Only these rules leave the primary instance open. A Deny rule that names your primary instance still blocks it.

Network rules check the addresses Web Automation goes to, including redirects, pop-ups, and links. They don't check the requests a page makes in the background, such as images and scripts.

## Procedure

1.  Navigate to **All** &gt; **ServiceNow Arc** &gt; **Policies** &gt; **Arc Agent Policies**, and open the policy for the users you want to change.

2.  To turn Web Automation on or off, select the **Capability Overrides** tab, and then select **New**.

3.  In the **Capability** field, select **browser\_feature**, and in the **Override Value** field, enter `true` or `false`.

    Web Automation is on by default. When set to `false`, Arc can't use Web Automation, and users see that it's turned off by policy. The browser default no longer applies, and scheduled jobs that need Web Automation don't start. Arc refuses to save a value that isn't listed.

4.  Confirm that **Active** is selected, and then select **Submit**.

5.  To set what Web Automation can do on a site that no network rule names, add a capability override for **browser\_network** in the same way, with `deny` \(default\), `read`, or `allow`.

    With `read`, Arc can open and read the site, but can't click, type, select, or answer dialog boxes on it. With `allow`, Arc can work on any public site, meaning any site on the internet outside a private network, unless a Deny rule blocks it. To let users work on only some sites, keep `read`, and add Allow rules for those sites in the next step.

6.  To apply a network rule to only the sandbox or only the browser, open the rule on the **Network Rules** tab and set the **Applies To** field.

    Leave **Applies To** as **-- None --** to apply the rule to both. Select **Agent runtime** for the sandbox only, or **In-app browser** for the browser only. For example, a rule that allows a site for the browser only lets users work on the site but stops scripts and API calls to it.

7.  To set what the sandbox can reach on a host that no network rule names, add a capability override for **agent\_runtime\_network**, with `deny` \(default\) or `allow`.

    The sandbox is where Arc runs commands and calls APIs. Its default doesn't affect Web Automation. With `allow`, the sandbox on macOS can reach any public host on ports 80 and 443, but never private or loopback addresses, or cloud metadata addresses, which cloud providers use to share details about a machine. On Windows, `allow` has no effect, and the sandbox can reach only hosts that a network rule allows.

8.  To require users to confirm before Arc opens a site, open **browser\_open** on the **Tool Gates** tab, set the gate to **Require Approval — HITL every call**, and select **Update**.

    By default, Arc opens sites without asking.

    The Arc Default Policy also includes an approval pattern for opening sites, **Open a site in the in-app browser**, on its **Approval Patterns** tab.

    **Note:** To turn Web Automation off, use the **browser\_feature** capability instead of setting **browser\_open** to **Deny — hard block**, because the capability turns off every browser tool and tells users why.

    When approval is required, Arc asks `Open this site in the in-app browser?`, and users can choose **Allow**, **Always allow**, or **Deny**. If network rules block a site, Arc refuses it without asking.


**Parent Topic:**[Configuring ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/servicenow-cowork-configuring.md)

