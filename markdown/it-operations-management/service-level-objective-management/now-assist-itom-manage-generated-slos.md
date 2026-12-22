---
title: Manage SLO creator agent settings
description: Turn on or off the service level objective \(SLO\) creator agent and configure its notification settings.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/service-level-objective-management/now-assist-itom-manage-generated-slos.html
release: australia
product: Service Level Objective Management
classification: service-level-objective-management
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configuring SLO Management, Service Level Objective Management, ITOM AIOps, IT Operations Management]
---

# Manage SLO creator agent settings

Turn on or off the service level objective \(SLO\) creator agent and configure its notification settings.

## Before you begin

ServiceNow Otto for ITOM and Service Reliability Management \(SRM\) must be installed on your instance. For more information, see [Install AI plugins in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/install-now-assist-feature-plugins.md) and [Install Service Reliability Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-reliability-management/sr-install-sr-store-app.md).

Agentic workflows and their AI agents use [role masking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/implement-aias-security-new.md) to determine which users can access them. Ones installed with your applications have specific roles that come included with the application. If you select **Users with specific roles** for user access, you must configure the security controls to include these roles. For the instructions to change the security controls, see [Define security controls for an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/define-sec-controls-aw.md).

For an overview of how and when the SLO creator agent generates SLOs, see [Generating service level objectives](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-level-objective-management/now-assist-itom-slo-generation.md).

Role required: srm\_admin

## About this task

The steps in this task turn the agent on or off in Service Operations Workspace Admin Center. When you turn on the agent, you must also activate it in AI Agent Studio. For more information, see [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/aias-landing.md).

**Important:** Beginning with the December 2026 release, this AI agent is turned OFF by default.

## Procedure

1.  Navigate to **All** &gt; **Service Operations Workspace Admin Center** &gt; **Configurations**.

2.  Select **Service Reliability Management** &gt; **Activate** &gt; **AI-generated SLOs**.

3.  Configure the SLO creator agent settings.

<table id="choicetable_bxh_g3y_23c"><thead><tr><th align="left" id="d584103e184">

Setting

</th><th align="left" id="d584103e187">

Description

</th></tr></thead><tbody><tr><td id="d584103e193">

**Allow the agent to automatically generate SLOs from service alerts and outages**

</td><td>

Turns on or off the SLO creator agent.When the agent is active, it generates SLOs based on alerts, incidents, and outages for eligible services and configuration items \(CIs\).

**Note:** To turn on the agent, you must also activate it in AI Agent Studio.

</td></tr><tr><td id="d584103e209">

**Include a policy to email the assigned team if the error budget is less than or equal to 25%**

</td><td>

Sends an email notification to the team assigned to the service or CI when the SLO error budget reaches 25% or lower.

</td></tr><tr><td id="d584103e218">

**Email team managers when an SLO is generated, or the team if no manager is assigned**

</td><td>

Sends an email notification when the agent generates a new SLO.If a team manager is assigned to the service or CI, the manager receives the notification. Otherwise, the notification is sent to the group email. If no group email exists, all group members with an email address receive the notification.

</td></tr></tbody>
</table>4.  Select **Save** to implement your changes.

    The UI displays `Settings saved`.


## What to do next

To view generated SLOs and learn how to modify them, see [View generated SLOs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-level-objective-management/now-assist-itom-view-slos.md) and [Edit a reliability metric](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-level-objective-management/sr-edit-sli-slo.md).To configure advanced agent behavior, see [SLO creator agent system properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-level-objective-management/slo-creator-agent-system-properties.md).

**Parent Topic:**[Configuring SLO Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-level-objective-management/configuring-slo-management.md)

**Previous topic:**[Configuring SLO Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-level-objective-management/configuring-slo-management.md)

**Next topic:**[Using SLO Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-level-objective-management/using-service-level-objective-management.md)

