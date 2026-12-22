---
title: USEM agentic workflows
description: You must activate the AI agents that support the agentic workflows supported by USEM.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/security-management/now-assist-vr-acticvate-agentic-workflow.html
release: australia
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 3
breadcrumb: [Activating AI skills, AI agents, and using agentic workflows for USEM, Implement, Unified Security Exposure Management, Security Operations]
---

# USEM agentic workflows

You must activate the AI agents that support the agentic workflows supported by USEM.

## Before you begin

**Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/ai-native-sku-overview.md).

Agentic workflows and their AI agents use [role masking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/implement-aias-security-new.md) to determine which users can access them. Ones installed with your applications have specific roles that come included with the application. If you select **Users with specific roles** for user access, you must configure the security controls to include these roles. For the instructions to change the security controls, see [Define security controls for an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/define-sec-controls-aw.md).

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

The ServiceNow Otto® panel must be activated. See [Activate the ServiceNow Otto panel standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/activate-now-assist-panel.md) for more information.

You must activate the supporting AI agents for an agentic workflow before you can use it. See [Activate a USEM AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/activate-ai-agent.md) for more information.

See [Unified Security Exposure Management AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/usem-ai-agents-overview.md) for more information about AI agents and workflows for USEM.

Role required: aia-admin

## Procedure

1.  Navigate to **Workspaces** &gt; **Security Exposure Management**.

2.  Select the ServiceNow Otto® icon \(\[Omitted image "bus-ai-otto.svg"\] Alt text:\) on the header page from anywhere in your instance.

    The ServiceNow Otto® panel is displayed. If you don't see the ServiceNow Otto® icon in the header on the page, you must activate the ServiceNow Otto® panel. For more information, see [Activate the ServiceNow Otto panel standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/activate-now-assist-panel.md).

3.  Select a pill in the panel for the workflow that you want, for example, **Security Exposure 360**

4.  Locate the agentic workflow that you want to verify is activated and select the **link**.

    Depending on your subscription, you will see only the agentic workflows that you're entitled to.

    -   Create a data visualization
    -   Generate a KB Article
    -   Analyze vulnerability remediation status
    -   Assess vulnerability exposure
    -   Error Analysis and Remediation Workflow
    -   Retrieve VR data
    -   Security Exposure 360
    -   Review AI validation findings and their guardrails - This agentic workflow is used for AI Security Exposure Management and you must install the AI Security Exposure Management \[sn\_sec\_ai\] and ServiceNow Otto for Unified Security Exposure Management \[sn\_vul\_ai\] applications to see this workflow. See [Using the AI guardrails helper skill and agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/ai-security-exposure-skill-agent.md) for more information.

If `I'm unable to run the live exposure-data query in the current context. Please try again when live data-query support is available` is displayed in the panel after you select a workflow, verify you have [Activated a USEM AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/activate-ai-agent.md) to support the workflow that you want to use.

## What to do next

[Use the generative AI skills and workflows available in USEM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/using-unified-security-exposure-management.md).

