---
title: Install Build Agent
description: For the Premium version of Build Agent, install the ServiceNow Otto for Creator application from the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/install-build-agent.html
release: australia
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 3
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configure, Build Agent, Agentic development on the ServiceNow AI Platform, Building applications]
solution_area: Platform
---

# Install Build Agent

For the Premium version of Build Agent, install the ServiceNow Otto for Creator application from the ServiceNow Store.

## Before you begin

The Premium version of Build Agent is part of ServiceNow Otto for Creator, and is a ServiceNow AI Platform® feature that's turned off by default when ServiceNow Otto for Creator is installed. You don't need an entitlement to start exploring Build Agent.

-   Review the [ServiceNow Otto for Creator](https://store.servicenow.com/sn_appstore_store.do#!/store/application/8178fec0ce0431105a7c9305875b2dca) application listing in the ServiceNow Store for information on dependencies, licensing or subscription requirements, and release compatibility.
-   You can use Build Agent on a Personal Developer Instance \(PDI\) or in Developer Sandboxes. For more information, see [Accessing Build Agent in ServiceNow Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/access-build-agent.md).
-   Build Agent supports the following models:
    -   Azure OpenAI GPT 5.4
    -   Azure OpenAI GPT 5.5

        **Note:** GPT 5.5 support is not available in the APAC region.

    -   Azure OpenAI GPT 5.6 Sol 
    -   Azure OpenAI GPT 6.1 Sol 
    -   Google Gemini 3.8 Flash
    -   Google Gemini 3.7 Flash
    -   Google Gemini 3.5 Flash
    -   Gemini 2.5 Pro
    -   Claude Opus 4.6
    -   Claude Opus 4.8
    -   Claude Opus 5.0
    -   Claude Opus 5.5

Role required: admin

## About this task

The Build Agent and Build Agent Preprocessor skills are turned off by default after you install ServiceNow Otto for Creator. An admin must turn on both skills in AI Admin Hub before anyone can use Build Agent. When the skill is off, Build Agent displays a message that it's turned off, and you can't enter prompts. If the skills are on before you upgrade to the Brazil Patch 4 release, they stay on after the upgrade.

**Note:** Unlike Build Agent Premium, Build Agent \(Trial\) is automatically enabled by default.

**Note:** The trial app was formerly called "Build Agent" and has been renamed to "Build Agent \(Trial\)."

Instances running Australia Patch 5 or Zurich Patch 12 and later that have Build Agent installed receive automatic upgrades when a new version is published to the ServiceNow Store. That is, you don't need to manually install new versions on qualifying instances. For more information on how automatic upgrades work, including blackout windows and failure resolution, see [Auto-upgrade](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/um-auto-upgrade.md).

**Note:** Autonomous Engineer is a separate application available in the ServiceNow Store. Installing Autonomous Engineer also installs Build Agent as a dependency. Installing Build Agent alone does not install Autonomous Engineer.

For instructions on installing ServiceNow products from the ServiceNow Store, see [Install an application or plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/installing-applications-in-application-manager.md).

## Procedure

1.  From the ServiceNow Otto for Creator application page on the ServiceNow Store, select **Buy**.

2.  After approval has been granted, on your instance, navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

3.  Using the search bar, search for the ServiceNow Otto for Creator application \(sn\_now\_creator\).

4.  Select **Install**.

5.  Turn on the Build Agent and Build Agent Preprocessor skills:

    1.  Navigate to **All** &gt; **AI Admin Hub** &gt; **AI Skills**.

    2.  Select the workflow that contains the skills.

    3.  On the feature card for each skill, select **View details**, and then select **Activate Skill**.

    4.  Define access by adding the required user roles, choose where to display the skill, and then select **Activate**.

        For more information, see [Activate an AI skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configure-a-now-assist-skill.md).

    The skills are active.


**Parent Topic:**[Build Agent configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/configure-build-agent.md)

**Related topics**  


[Install ServiceNow Otto for Creator](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/now-assist-for-creator/install-now-assist-for-creator.md)

