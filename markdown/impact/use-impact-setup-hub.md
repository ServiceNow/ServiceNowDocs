---
title: Configure Impact
description: Use the Configuration Console to install Impact and complete a sequence of setup activities that configure it on your ServiceNow instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/impact/use-impact-setup-hub.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 4
keywords: [Configure Impact, Impact setup, Configuration Console, Configuration Summary]
breadcrumb: [Configuring Impact, Impact]
---

# Configure Impact

Use the Configuration Console to install Impact and complete a sequence of setup activities that configure it on your ServiceNow instance.

## About this task

The Configuration Console is the guided path for configuring Impact. It replaces the Impact Guided Setup \(Legacy\) steps with a more seamless experience, and installation is part of the same flow.

The Configure Your Product window organizes setup into three levels: Enable AI, Basic setup, and Advanced setup. Each level has a card that shows how many of its items are configured.

## Before you begin

Role required: impact app admin, admin

## Procedure

1.  Navigate to the Configuration Console.

    -   Go to **Admin** &gt; **Impact** &gt; **Configure**. If the **Impact** tile isn't shown, select **See all products**.
    -   Optional, if Impact is already installed, go directly to the Configuration Console by going to **All** &gt; **Impact** &gt; **Configuration**. If you use this option, skip to step 3 and complete the configuration.
2.  Select the Impact tile and install or configure Impact.

    The Impact Product Hub launches:

    1.  If the Configure your product section has the **Configure** button available, then Impact is already installed.

    2.  Review the Apps and plugins sections:

        -   Not installed: If Impact isn't installed, select Install and follow the onscreen steps.
        -   Installed: Impact is already installed. Proceed to the **Configure** option.
    The Configuration Console opens. The Configuration Summary shows the overall setup status, with the items under each setup level and a count of completed items. For example, the Platform Health setup section has seven steps, and its progress shows how many are complete. Use **Search configurations** to find an item by name.

    Every change is recorded in the Configuration activity list, which shows each configured item, its setup level, the user who configured it, and the date and time.

3.  Complete each setup level by selecting **Get Started** or **Continue** on its card.

    -   **Enable AI**

        Turn on AI capabilities in Impact and set guardrails for their usage.

        **Note:** This level appears only for customers with AI entitlements.

        [Enable AI in Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/enable-ai-level-configure-impact.md)

    -   **Basic setup**

        Set up the core of Impact for your organization. Complete this level to start using the Impact Store app.

        [Complete the basic setup in Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/basic-setup-in-configure-impact.md)

    -   **Advanced setup**

        Fine-tune Impact after the basic settings are in place. You can complete this level at any time.

        [Complete the advanced setup in Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/advanced-setup-in-configure-impact.md)

    **Note:** Some activities are sequential. Unless you complete the previous activity, you can't finish the next one.

    See [Activate Scan Engine and review settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configure-initial-scan-engine-settings.md) for the Platform Health steps. They may vary for the onscreen selections in Configuration Console, but, the requirements are the same.

    You can return to the Configuration Console at any time to complete the remaining activities.


## Result

When you finish setting up a configuration item, select **Mark as configured** so that it counts toward your setup progress and appears in the Configuration activity list. Some items start with default settings applied. Your progress doesn't update for these items until you review them and select **Mark as configured**.

## What to do next

After you enable the ServiceNow Otto panel, you can select **Configure with Otto** to get guided help as you set up Impact.

-   **[Enable AI in Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/enable-ai-level-configure-impact.md)**  
Turn on the AI assistant, prepare the data that AI relies on, and set guardrails for AI usage in Impact.
-   **[Complete the basic setup in Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/basic-setup-in-configure-impact.md)**  
Set up access, platform health scanning, usage tracking, expert connections, and performance monitoring to start using the core features of Impact.
-   **[Complete the advanced setup in Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/advanced-setup-in-configure-impact.md)**  
Extend role access, fine-tune scanning, connect other instances, and improve success metric accuracy after you complete the basic setup for Impact.

**Parent Topic:**[Configuring Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configuring-impact-platform.md)

**Previous topic:**[Configuring Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configuring-impact-platform.md)

**Next topic:**[Enable AI in Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/enable-ai-level-configure-impact.md)

**Related topics**  


[Enable AI in Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/enable-ai-level-configure-impact.md)

[Complete the basic setup in Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/basic-setup-in-configure-impact.md)

[Complete the advanced setup in Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/advanced-setup-in-configure-impact.md)

[Activate Scan Engine and review settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configure-initial-scan-engine-settings.md)

