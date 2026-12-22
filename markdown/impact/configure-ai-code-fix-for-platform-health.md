---
title: Configure real-time code resolution with AI
description: Follow these steps to configure real-time code resolution with AI suggested fixes for Impact Platform Health.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/impact/configure-ai-code-fix-for-platform-health.html
release: brazil
topic_type: task
last_updated: "2026-11-30"
reading_time_minutes: 2
breadcrumb: [Configure Scan Engine properties, Scan Engine properties, Activate Scan Engine and review settings, Guided Setup \(Legacy\), Configuring Impact, Impact]
---

# Configure real-time code resolution with AI

Follow these steps to configure real-time code resolution with AI suggested fixes for Impact Platform Health.

## Before you begin

Role required: Scan Engine Admin \(sn\_se.scan\_engine\_admin\)

Real-time messaging enforcement can be disabled on the Scan Engine properties page. When enforcement is disabled, users see the messaging but aren't required to make corrections for Act and Recommend findings.

Visibility of real-time messaging can also be configured to limit which users receive finding notifications. You can restrict messaging to a specific group.

## About this task

The following are minimum prerequisites:

-   Install and configure the Impact Store App. See [Configuring Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configuring-impact-platform.md) for details.
-   Scan Engine configured: See [Activate Scan Engine and review settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configure-initial-scan-engine-settings.md) for details.
-   Now Assist for Impact, version 3.03: See [Activate Now Assist Skills for Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/activate-now-assist-skills-in-now-assist-for-impact.md) for details.
-   Now Assist for Platform, version 13.1.0
-   Activate the ServiceNow Otto panel: See [ServiceNow Otto panel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-panel-overview.md) for details. Standard, enhanced, and premium chat are all supported.

## Procedure

1.  Set system to enforce real-time validation.
2.  Navigate to **All** &gt; **Impact** &gt; **Configuration** &gt; **Scan Engine Properties**.

3.  On the **Real Time Scanning** related list, select **Enforce real-time validation**.

    Real-time Messaging must not be disabled, as the feature is tied to findings being present for either All users or Only users with role scan\_engine\_user.

    \[Omitted image "real-time-messaging-enabled.png"\] Alt text: Real time messaging visiblity enabled options.

4.  Activate the Code Fix AI Skill. See [Activate Now Assist Skills for Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/activate-now-assist-skills-in-now-assist-for-impact.md) for additional information.
5.  Navigate to **All** &gt; **AI Admin Hub** &gt; **Skills**.

6.  On the **AI Skills** tab, select **Impact** from the navigation menu.

7.  On the **Code Fix** tile, select **Activate skill.**

    The button on the tile updates to **Edit Configuration** when the option has been selected and the status will show **Active**.

8.  Select the `sn_impact_gen_ai.ai_fix.enabled` property.

    **Note:** Enables the **Generate fixes with AI** button to display on script records.

9.  Navigate to **All** &gt; **sys\_properties.list**.

10. Locate the `sn_impact_gen_ai.ai_fix.enabled` property in the list and set the value to `true`.

    This value is inactive by default.

11. Assign users to have access to the Fix code in real-time panel. See [Roles installed with Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/impact-roles.md) for details.
12. Navigate to **All** &gt; **System Security** &gt; **Users and Groups** &gt; **Users**.

13. Assign the role to relevant users or groups.


**Parent Topic:**[Configure Scan Engine properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configure-scan-engine-properties.md)

