---
title: Install AI Agent Studio
description: Install ServiceNow Otto AI agents on your ServiceNow instance to enable the agentic AI experience.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/install-aias-new.html
release: australia
topic_type: task
last_updated: "2026-06-11"
reading_time_minutes: 2
keywords: [Install AI Agents]
breadcrumb: [Configure AI Agent Studio, AI Agent Studio, Enable AI experiences]
---

# Install AI Agent Studio

Install ServiceNow Otto AI agents on your ServiceNow instance to enable the agentic AI experience.

## Before you begin

To get started with AI agents, you must have:

-   **License requirements**:

    **Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-native-sku-overview.md).

-   **Instance requirements**: An instance on Australia Patch 1 or later.
-   **Application requirements**: The following store applications and all the dependency applications must be installed and updated:
    -   ServiceNow Otto for IT or HRSD \(or other workflows\).

        **Note:** AI agents aren’t standalone applications that you can install directly. To enable AI agents on your instance, you must install and activate other ServiceNow Otto applications that include AI agents, such as ServiceNow Otto for IT Service Management \(ITSM\) or ServiceNow Otto for Customer Service Management \(CSM\).

    -   ServiceNow Otto AI Agents store application
-   AI Search enabled on your instance.
-   The ServiceNow Otto panel must be turned on.

    **Note:**

    -   You can access AI agents in the ServiceNow Otto panel. To enable the ServiceNow Otto panel, see [Turn on the ServiceNow Otto panel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/activate-now-assist-panel.md)
    -   Ensure that all dependent ServiceNow Otto applications are maintained on a single, compatible suite version. Updating one application without the others can block access to AI Agent Studio.

Role required: sn\_aia.admin

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Plugins**.

2.  Search for and select a ServiceNow Otto application, such as ServiceNow Otto for IT Service Management \(ITSM\).

    **Note:** ServiceNow Otto for Platform installs as a dependency of this application. You can't install it on its own.

3.  Select **Install**.


## Result

AI agents associated with the ServiceNow Otto application are installed on your instance.

## What to do next

-   **Assign the admin role**

    Add the role `sn_aia.admin` to the user who will administer the AI Agent Studio, and then navigate to **All &gt; AI Agent Studio &gt; Overview**.

-   **Access the AI Agent Studio**

    Navigate to **All &gt; AI Agent Studio &gt; Overview** in the AI Agent Studio application navigator where you can create and manage AI agents and agentic workflows.


Group Action Framework \(GAF\) is an optional way for AI agents to identify and access records using AI-generated indexes and clusters. GAF can be faster and more reliable than AI Search, the default, in some cases. If you want to set up GAF, which can be used instead of AI Search results for gathering related records, see [Set up Group Action Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/configure-gaf.md).

