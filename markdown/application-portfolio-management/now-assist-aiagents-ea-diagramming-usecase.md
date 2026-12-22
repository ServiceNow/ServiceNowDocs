---
title: Enterprise Architecture AI agent diagramming agentic workflow
description: The Enterprise architecture diagrams AI agent generates Enterprise Modeling and Visualization diagrams for business application hierarchies and summarizes them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-portfolio-management/now-assist-aiagents-ea-diagramming-usecase.html
release: australia
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 5
breadcrumb: [Working with AI agents and agentic workflows in ServiceNow Otto for Enterprise Architecture \(EA\), Manage, Enterprise Architecture Workspace, Enterprise Architecture]
---

# Enterprise Architecture AI agent diagramming agentic workflow

The Enterprise architecture diagrams AI agent generates Enterprise Modeling and Visualization diagrams for business application hierarchies and summarizes them.

**Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/ai-native-sku-overview.md).

**Important:** Beginning with the December 2026 release, this agentic workflow is turned OFF by default.

**Note:** Starting with the September 2026 release, Gemma 4 joins our growing portfolio of open-weight models available through Now LLM Service. The latest industry advancements are available alongside sovereignty-focused options. All models are hosted and governed by ServiceNow with the same infrastructure and data protections. Older models will remain available for existing published AI skills, agents, and agentic workflows, but will no longer be available for new development or configuration. For details, see the [KB3066214: ServiceNow Otto Model Upgrades](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3066214) article in the Now Support Knowledge Base.

## Generate enterprise architecture diagram overview

Use the Generate enterprise architecture diagram agentic workflow to create enterprise architecture diagrams for business application hierarchies through a conversation with an AI agent in the ServiceNow Otto panel. This agentic workflow helps enterprise architects build business hierarchy diagrams. It also enables non-enterprise architects to understand the context of an architectural diagram.

After generating the diagram, the AI agent offers to summarize the created business application hierarchy diagram, listing all entities in the diagram and describing the relationship between them.

The agentic workflow and its AI agent are inactive by default. To activate both, see [Activate ServiceNow Otto for Enterprise Architecture \(EA\) AI agents and agentic workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/activate-ea-ai-agents-workflows.md). To change instructions for this agentic workflow, duplicate it and adjust the settings to suit your specific needs. Then activate the duplicated version instead. For information on how to duplicate an agentic workflow, see [duplicate the agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/clone-aia-usecase.md).

**Important:**

-   The ServiceNow Otto Panel user role \(now\_assist\_panel\_user\) is required to view the ServiceNow Otto panel on your instance.
-   The Enterprise Architecture user role \(sn\_apm.apm\_user\) is required to use the Generate enterprise architecture diagram agentic workflow.

## Role masking

Required role: sn\_apm.apm\_user.

## Generate enterprise architecture diagram agentic workflow

Generate Enterprise Architecture diagrams for business application hierarchies and summarize them.

For administrators to access or activate the agentic workflow:

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic Solutions**.
2.  On the **Agentic workflows** tab, select **Generate enterprise architecture diagram**.

For users to invoke the agentic workflow:

1.  Select the ServiceNow Otto icon \(\[Omitted image "now-assist-panel-icon.png"\] Alt text: ServiceNow Otto icon.\) anywhere in your instance.
2.  Enter a prompt to create a diagram for a particular business application.

    Your prompt must contain the word `diagram` in some form. An example prompt is **Create a diagram for XYZ business application**.


## AI agents used in the Generate enterprise architecture diagram agentic workflow

The Enterprise architecture diagrams AI agent is used in the Generate enterprise architecture diagram agentic workflow.

## Activate the Generate enterprise architecture diagram agentic workflow

To activate the Generate enterprise architecture diagram agentic workflow and the Enterprise architecture diagrams AI agent, see [Activate ServiceNow Otto for Enterprise Architecture \(EA\) AI agents and agentic workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/activate-ea-ai-agents-workflows.md).

**Note:** No triggers are required for the Generate enterprise architecture diagram agentic workflow.

On the Define security controls page, in the **Define user access** section, you can review the roles that can access the agentic workflow. For **Generate enterprise architecture diagram** agentic workflow, sn\_apm.apm\_user role is applied by default.

To add access to more roles, perform the following:

1.  Set your application scope to ServiceNow Otto for Enterprise Architecture \(EA\). For information on how to change the application scope, see [Select an application from the application picker](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/t_SelectAnAppFromTheAppPicker.md).
2.  Select the edit icon \(\[Omitted image "edit-icon.png"\] Alt text: Edit icon.\).
3.  On the Access Control page, in the **Requires role** section, select **Insert new row**.

    \[Omitted image "acl-add-new-user.png"\] Alt text: Access Control page for Generate Enterprise Architecture Diagram agentic workflow with a row to add new roles highlighted.

4.  On the pop-up window, enter the new role and select the save icon \(\[Omitted image "save-icon.png"\] Alt text: Save icon.\).

    \[Omitted image "save-icon-highlighted.png"\] Alt text: Save icon highlighted in the Requires role section.

5.  Select the header of the access control record and select **Save**.

    The new role is added to the **Define user access** section of the Define security controls page.

    **Note:** For more information about security in ServiceNow Otto AI agents with Access Control Lists \(ACLs\), see [Implement access control in AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/aia-security-implementation.md).


Also, on the Select channels and status page, do the following:

1.  Turn on the **Display** toggle for **Engage via the ServiceNow Otto panel**.
2.  Select **Save and test**.
3.  On the Test on example of behavior page, in the **Task** box, enter an instruction to test the Generate enterprise architecture diagram agentic workflow.

    An example instruction: **Create a business hierarchy map for XYZ business application**.

4.  Select **Continue to test chat response**.

    The agent executes the request for the agentic workflow.


For information about creating AI agents and agentic workflows and using AI Agent Studio, see the following topics:

-   [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/ai-agent-studio.md)
-   [Install the AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/install-ai-agents-plugins.md)
-   [Configure AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configuring-ai-agents.md)
-   [Create an AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configure-next-best-action-agent.md)
-   [Create an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configure-use-case-ai-agents.md)
-   [Manually test the execution of an AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/test-ai-agent.md)
-   [Manually test the execution of an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/test-aia-use-case.md)

**Related topics**  


[Activate ServiceNow Otto for Enterprise Architecture \(EA\) AI agents and agentic workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/activate-ea-ai-agents-workflows.md)

[Working with AI agents and agentic workflows in ServiceNow Otto for Enterprise Architecture \(EA\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/using-na-ea-ai-agents.md)

[Exploring ServiceNow Otto for Enterprise Architecture \(EA\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/exploring-now-assist-for-ea.md)

[Configure ServiceNow Otto for Enterprise Architecture \(EA\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/configure-now-assist-ea.md)

[ServiceNow Otto for Enterprise Architecture \(EA\) access roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/sn-otto-access-roles.md)

