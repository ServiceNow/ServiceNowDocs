---
title: Configure the Monitor project tasks AI agent in AI Agent Studio
description: Monitor project tasks autonomously by configuring the AI agent in the AI Agent Studio.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/project-workspace/configure-agents-project-task-monitoring.html
release: brazil
product: Project Workspace
classification: project-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Configure AI Admin features, Configuring Project Workspace, Project Workspace, Project Portfolio Management, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure the Monitor project tasks AI agent in AI Agent Studio

Monitor project tasks autonomously by configuring the AI agent in the AI Agent Studio.

## Before you begin

The Project insights generation skill is activated by default. For more information on how to activate the skill if it isn't automatically activated or if you want to change the skill configuration, see [Configure AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/configuring-na-spm.md).

Role required: admin or it\_project\_manager

## Procedure

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Create and manage**.

2.  From the Agentic workflows list, select Monitor project tasks AI agent.

    From the Monitor project tasks agentic workflow, each AI agent is shipped as active by default.

    **Note:** Only users with the AI admin role can access agents, even if the current agentic workflow doesn’t require that role.

3.  Enable the Monitor project tasks AI agent:

    1.  From Define key requirements screen, select **Continue**.
    2.  From Define user access screen, select **Continue**.
    3.  From Define data access screen, select **Continue**.
    4.  From Add triggers screen, select the **Project task update monitoring** and turn on the Trigger. Select **Save** and select **Continue**.
    5.  From the Select channels and status screen, select **Save and test**.
    The agentic workflow trigger defines the events that invoke AI agents for this agentic workflow. The trigger verifies that the AI agents can only start working on specific key updates to project tasks.

4.  Navigate to **Workspaces** &gt; **Project Workspace** and select the project.

    Project insights emails are sent only for projects that meet the email condition. To receive them, set up a cadence for the project insights email. For more information on how to set up an email cadence, see the [Schedule the project insights email](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/email-project-summary-pw.md).


## Result

The Monitor project tasks agentic workflow is enabled.

**Parent Topic:**[Configure AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/configuring-na-spm.md)

**Related topics**  


[Configure AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configuring-ai-agents.md)

[Install ServiceNow Otto AI Agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/install-ai-agents-plugins.md)

[Use AI agent or agentic workflows in ServiceNow Otto for Strategic Portfolio Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/using-na-spm-ai-agents.md)

[Strategic Portfolio Management AI agents for the monitor project tasks agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/na-spm-task-monitoring-usecase.md)

