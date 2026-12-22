---
title: Install Autonomous Engineer
description: Install Autonomous Engineer from the ServiceNow Store to make it available on your instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/install-autonomous-engineer.html
release: australia
topic_type: task
last_updated: "2026-11-23"
reading_time_minutes: 2
keywords: [Autonomous Engineer, install, setup, ServiceNow Studio, Build Agent, agent packs]
audience: programmer
breadcrumb: [Configure, Autonomous Engineer, Agentic development on the ServiceNow AI Platform, Building applications]
category: AI-assisted application development
---

# Install Autonomous Engineer

Install Autonomous Engineer from the ServiceNow Store to make it available on your instance.

## Before you begin

Autonomous Engineer is a separate application available in the ServiceNow Store. Installing Autonomous Engineer also installs Build Agent as a dependency. Installing Build Agent alone does not install Autonomous Engineer.

-   Check your entitlements to confirm your access to Autonomous Engineer before installing.
-   Review the Autonomous Engineer application listing in the ServiceNow Store for information on dependencies, licensing or subscription requirements, and release compatibility.
-   You can use Autonomous Engineer in Developer Sandboxes. For more information, see [Accessing Build Agent in ServiceNow Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/access-build-agent.md).

Role required: admin

## About this task

The Autonomous Engineer skills and the Build Agent and Build Agent Preprocessor skills are turned off by default when you install Autonomous Engineer. An admin must turn on the skills in AI Admin Hub before anyone can use Autonomous Engineer. Autonomous Engineer doesn't run while any of its three skills is off, and it displays a message that directs you to turn them on. If the skills are on before you upgrade to the Brazil Patch 4 release, they stay on after the upgrade.

For instructions on installing ServiceNow products from the ServiceNow Store, see [Install an application or plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/installing-applications-in-application-manager.md).

## Procedure

1.  From the Autonomous Engineer application page on the ServiceNow Store, select **Buy**.

2.  After approval has been granted, on your instance, navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

3.  Using the search bar, search for the Autonomous Engineer application.

4.  Select **Install**.

    Autonomous Engineer and Build Agent are installed on your instance.

5.  Turn on the Autonomous Engineer skills and the Build Agent skills:

    1.  Navigate to **All** &gt; **AI Admin Hub** &gt; **AI Skills**.

    2.  Select the workflow that contains the skills.

    3.  Locate the Autonomous Engineer prompt, Autonomous Engineer work item creation, and Autonomous Engineer work item execution skills, as well as the Build Agent and Build Agent Preprocessor skills.

    4.  On the feature card for each skill, select **View details**, and then select **Activate Skill**.

    5.  Define access by adding the required user roles, choose where to display the skill, and then select **Activate**.

        For more information, see [Activate an AI skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configure-a-now-assist-skill.md).

    The skills are active.


## What to do next

You don't need to install agent packs. Agent packs ship as part of each release, and Autonomous Engineer activates the right pack when it needs it. For more information, see [Agent packs for Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown).

**Parent Topic:**[Configure Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/configure-autonomous-engineer.md)

