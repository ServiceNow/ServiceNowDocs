---
title: Activate ERP agentic workflows and AI agents
description: Activate the Explore ERP models agentic workflow and the AI agents that you want to use.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/erp-integration-framework/erpc-activate-erp-agentic-workflows.html
release: brazil
product: ERP Integration Framework
classification: erp-integration-framework
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 1
breadcrumb: [Configuring, Zero Copy Connector for ERP, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Activate ERP agentic workflows and AI agents

Activate the Explore ERP models agentic workflow and the AI agents that you want to use.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Overview**.

2.  Select **Create and manage**.

3.  Select the **Agentic workflows** tab.

4.  Select the agentic workflow that you want to activate, for example, **Explore ERP models**.

5.  On the agentic workflow page, under the **Add AI agents that can perform these steps** section \(you may need to scroll down\), select an AI agent.

    \[Omitted image "erp-activate-agentic-workflow1.png"\] Alt text: Define key requirements screen with available ERP agents listed.

6.  On the AI agent page, perform the following steps:

    1.  In **Define the specialty**, review the details and select **Save and continue** to proceed to the next section.

    2.  In **Add tools and information**, review the agent's scripts and select **Save and continue** to proceed to the next section.

    3.  In the **Define user access** and **Define data access** steps, review and edit \(if necessary\) which roles can access the AI agent and the AI agent's user identity.

    4.  Select **Save and continue**.

    5.  In **Add triggers**, define triggers for the AI agent.

    6.  Select **Save and continue**.

    7.  In **Select channels and status**, make sure that the **This AI agent is active** field is enabled to activate the AI agent.

        \[Omitted image "erp-activate-agentic-workflow2.png"\] Alt text: Activation status screen with AI agent option set to active.

    8.  Select **Save and test**.

    9.  In **Test one example of behavior**, fill in the fields and select **Continue to test chat response**.

        For testing details, see [Manually test the execution of an AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/test-ai-agent.md).

7.  Repeat steps 4-6 for all the AI agents.

8.  On the agentic workflow page, perform the following steps:

    1.  Under the **Define key requirements**, review the details and select **Continue** to proceed to the next section.

    2.  Under the **Add a preferred trigger** section, review the details and select **Continue** to proceed to the next section.

    3.  Under the **Select a UI display** section, set the display as active.

    4.  Select **Save and test**.

    5.  On the Test AI reasoning page, select the **Version** and then enter details for **Task**.

    6.  Select **Start test** to initiate the testing of the agentic workflow.


**Parent Topic:**[Configuring Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erp-integration-configuration-overview.md)

