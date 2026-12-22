---
title: Configure Create stories agentic workflow with ServiceNow Otto for SPM
description: Using the AI Agent Studio, you can review and edit the configuration of the Create stories agentic workflow to modify the workflow description, steps, and agents included.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/enterprise-agile-planning/configure-create-stories-agentic-workflow-now-assist-for-spm.html
release: brazil
product: Enterprise Agile Planning
classification: enterprise-agile-planning
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Configure, Enterprise Agile Planning, Strategic Planning, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure Create stories agentic workflow with ServiceNow Otto for SPM

Using the AI Agent Studio, you can review and edit the configuration of the Create stories agentic workflow to modify the workflow description, steps, and agents included.

## Before you begin

Ensure that the Application scope of your ServiceNow instance is set to ServiceNow Otto for Strategic Portfolio Management.

**Important:** Beginning with the December 2026 release, this agentic workflow is turned OFF by default.

Role required: sn\_aia.admin

## Procedure

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Create and manage**.

2.  From the list of Agentic workflows, select **Create stories**.

    **Note:** Only users with the Now Assist panel \(NAP\) role can access agents, even if the current agentic workflow doesn’t require that role.

3.  Review and modify the Create stories AI workflow using the following sections:

    1.  From the Define key requirements section, review the workflow description, steps involved, and AI agents added.
    2.  From the Define user access section under Define security controls, select which users can access this agentic workflow. An access control list \(ACL\) is generated when you save your choices.
    3.  From the Define data access section under Define security controls, choose the user identity that this agentic workflow runs as and its approved roles.
    4.  From the Add triggers section, add triggers if you want this agentic workflow to launch based on conditions or schedules that you set. Triggers are optional.
    5.  From the Select channels and status section, choose the channels where your users can access this agentic workflow. Use the **Display** toggle on a channel to make the workflow available there. By default, the toggle is on for the **Engage via the Otto panel** channel.
4.  Select **Save and test**.

    The Create stories agentic workflow can only be tested in the Enterprise Agile Planning \(EAP\) workspace, from an epic or a feature record. To access EAP, navigate to **Workspaces** &gt; **Strategic Planning Workspace** &gt; **Enterprise Agile Planning**. For more information on how to use this agentic workflow in EAP, see [Generate multiple stories at once in EAP using ServiceNow Otto](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/enterprise-agile-planning/generate-stories-from-epics-now-assist-eap.md).

    After testing the workflow, you can come back to AI Agent Studio to make any further changes.


**Related topics**  


[Configure AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configuring-ai-agents.md)

[Install ServiceNow Otto AI Agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/install-ai-agents-plugins.md)

[Use AI agent or agentic workflows in ServiceNow Otto for Strategic Portfolio Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/using-na-spm-ai-agents.md)

[Strategic Portfolio Management AI agents for the monitor project tasks agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/na-spm-task-monitoring-usecase.md)

