---
title: Configure ServiceNow Otto for Sourcing and Procurement Operations \(SPO\)
description: Configure the ServiceNow Otto for Sourcing and Procurement Operations \(SPO\) application so that your requesters, procurement specialists, and sourcing managers can use the generative AI skills in Source-to-Pay Workspace, Shopping Hub, and Core UI.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/configure-now-assist-for-spo.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-12-03"
reading_time_minutes: 8
breadcrumb: [ServiceNow Otto for SPO, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Configure ServiceNow Otto for Sourcing and Procurement Operations \(SPO\)

Configure the ServiceNow Otto for Sourcing and Procurement Operations \(SPO\) application so that your requesters, procurement specialists, and sourcing managers can use the generative AI skills in Source-to-Pay Workspace, Shopping Hub, and Core UI.

## Before you begin

**Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/ai-native-sku-overview.md).

Role required: sn\_nowassist\_admin.nsa\_admin

## About this task

The following AI skills for fulfillers are included in the application:

-   Email response for acknowledgement task
-   Email response for negotiation
-   Email response for procurement case
-   Email response for procurement task
-   Email response for purchase requisition
-   Email response for sourcing event
-   Email response for sourcing request
-   Email response for sourcing task
-   Sentiment analysis for procurement case
-   Sourcing request summarization for fulfillers
-   Sourcing event summarization for fulfillers
-   Negotiation summarization for fulfillers
-   Purchase requisition summarization for fulfillers
-   Procurement case summarization for fulfillers
-   KB article generation for procurement case
-   SPO Case Activity Response in NACM

**Important:** Beginning with the December 2026 release, these generative AI skills are turned OFF by default.

To turn on or configure the AI skills, use the AI Admin Hub. The console contains everything that you need to install the plugins and configure the generative AI skills. For more information, see [Overview tab in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configuring-now-assist.md).

You can use Now LLM Service, Azure OpenAI, Google Gemini or Anthropic Claude as the AI model provider for all generative AI skills and AI agents. Use the Configuration Controls in [Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/aict-landing.md) to define which options are available, then set the skill-level preferences in the [AI Admin Hub console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/manage-large-language-models.md). For more information, see [Large language models on the ServiceNow AI Platform®](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/exploring-large-language-models.md).

The following table lists the features and skills that you can access from the AI Admin Hub.

|AI skills|Description|
|---------|-----------|
|Document extraction|Enables requesters to define and customize the fields that ServiceNow Otto extracts from uploaded Statements of Work \(SOWs\), quotes, and other supporting attachments.|
|Email response for acknowledgement task|Generate email responses and suggest templates for acknowledgement tasks based on conversation context to help fulfillers draft emails quickly and maintain clear communication.|
|Email response for negotiation|Generate email responses and suggest templates for negotiations based on conversation context to help fulfillers draft emails quickly and maintain clear communication.|
|Email response for procurement case|Generate email responses and suggest templates for procurement cases based on conversation context to help fulfillers draft emails quickly and maintain clear communication.|
|Email response for procurement task|Generate email responses and suggest templates for procurement tasks based on conversation context to help fulfillers draft emails quickly and maintain clear communication.|
|Email response for purchase requisition|Generate email responses and suggest templates for purchase requisitions based on conversation context to help fulfillers draft emails quickly and maintain clear communication.|
|Email response for sourcing event|Generate email responses and suggest templates for sourcing events based on conversation context to help fulfillers draft emails quickly and maintain clear communication.|
|Email response for sourcing request|Generate email responses and suggest templates for sourcing requests based on conversation context to help fulfillers draft emails quickly and maintain clear communication.|
|Email response for sourcing task|Generate email responses and suggest templates for sourcing tasks based on conversation context to help fulfillers draft emails quickly and maintain clear communication.|
|Negotiation summarization for fulfillers|Summarize negotiations to keep fulfillers informed on their status, progress, and action items.|
|Procurement case summarization for fulfillers|Summarize procurement cases and keep fulfillers informed about their status, progress, and action items.|
|Purchase requisition summarization for fulfillers|Summarize purchase requisitions and keep fulfillers informed about their status, progress, and action items.|
|Purchase requisition summarization for requesters|Summarize purchase requisitions to keep requesters informed about their status, progress, and action items.|
|Product category predictor|Suggests the most likely product category for a fulfiller when the primary ML-based category prediction doesn’t meet the confidence threshold.|
|Purchase order summarization for requesters|Summarize purchase orders to keep requesters informed about their status, progress, and action items.|
|Sentiment analysis for procurement case|Analyze requester sentiment across procurement case to help fulfillers prioritize urgent issues and make informed decisions. This skill provides sentiment evaluations, trend analysis, and AI-generated summaries that explain the reasoning behind each sentiment.|
|Sourcing event summarization for fulfillers|Summarize sourcing events to keep fulfillers informed on their status, progress, and action items.|
|Sourcing request summarization for fulfillers|Summarize sourcing requests and keep fulfillers informed about their status, progress, and action items.|
|Sourcing request summarization for requesters|Summarize sourcing requests to keep requesters informed about their status, progress, and action items.|
|Spend category predictor|Suggests the appropriate spend category for a fulfiller when primary ML-based category prediction doesn’t meet the confidence threshold.|

\[Omitted image "now-assist-spo-explore.png"\] Alt text: AI Skills available for Sourcing and Procurement Operations.

## Procedure

1.  Install the ServiceNow Otto for Sourcing and Procurement Operations \(SPO\) plugin \(sn\_spend\_gen\_ai\).

    -   For information about the plugin dependencies and plugin activation order, see [Supporting information for ServiceNow Otto for Sourcing and Procurement Operations \(SPO\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/now-assist-spo-supporting-info.md).
    -   For information about the installation process, see [Install AI plugins in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/install-now-assist-feature-plugins.md).
2.  Navigate to **All** &gt; **AI Admin Hub** &gt; **Skills** and select the **AI Skills** tab in the AI Admin Hub.

3.  Expand the **Finance and Supply Chain** workflow group and select **Sourcing and Procurement Operations**.

    The Sourcing and Procurement Operations features are grouped under the Finance and Supply Chain workflow group. Each feature has its associated skills.

4.  Activate and configure the AI skills for Sourcing and Procurement Operations.

<table id="table_bcq_z34_tcc"><thead><tr><th>

Skills

</th><th>

Action

</th></tr></thead><tbody><tr><td>

-   Sourcing request summarization for requesters
-   Purchase requisition summarization for requesters
-   Purchase order summarization for requesters
-   Document extraction


</td><td>

On the skill card that you want to activate, select **Activate skill**.

</td></tr><tr><td>

-   Email response for acknowledgement task
-   Email response for negotiation
-   Email response for procurement case
-   Email response for procurement task
-   Email response for purchase requisition
-   Email response for sourcing event
-   Email response for sourcing request
-   Email response for sourcing task
-   Sentiment analysis for procurement case
-   Sourcing request summarization for fulfillers
-   Purchase requisition summarization for fulfillers
-   Procurement case summarization for fulfillers
-   Negotiation summarization for fulfillers
-   Sourcing event summarization for fulfillers


</td><td>

On the skill card that you want to activate, select **Activate skill**.

</td></tr></tbody>
</table>5.  Select **General details** and review the details about the skill and select **Save and continue** to go to the next step in the Guided Setup.

6.  Follow the steps to configure and activate a skill using the Guided Setup.

7.  Select **Choose input** for the skill and review the base input table and input fields, and then select **Save and continue** to go to the next step in the Guided Setup.

8.  Select **Customize and test prompt** to test the prompt on a record.

9.  Select **Save and continue** to go to the next step in the Guided Setup.

10. Select **Define availability** and choose one of the following options.

<table id="choicetable_e25_bvj_1cc"><thead><tr><th align="left" id="d238430e705">

Option

</th><th align="left" id="d238430e708">

Description

</th></tr></thead><tbody><tr><td id="d238430e714">

**Skill is always available**

</td><td>

Skill is continuously available to users.

</td></tr><tr><td id="d238430e723">

**Customize skill availability**

</td><td>

The skill is available only when the certain conditions are met \(Default\).Use the condition builder to set your conditions.

</td></tr></tbody>
</table>11. Select **Save and continue** to go to the next step in the Guided Setup.

12. Choose **Select display** to determine where you'd like to display the skill.

<table id="choicetable_x1c_5b2_1cc"><thead><tr><th align="left" id="d238430e759">

Option

</th><th align="left" id="d238430e762">

Description

</th></tr></thead><tbody><tr><td id="d238430e768">

**In-product desktop**

</td><td>

AI skills are displayed on forms and workspaces.

</td></tr><tr><td id="d238430e777">

**ServiceNow Otto panel**

</td><td>

AI skills are available in the ServiceNow Otto panel. Turn on multi-language support for user-entered text with Dynamic Translation in ServiceNow Otto applications. For more information, see [Configure multilingual service for ServiceNow Otto applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/conversational-interfaces/enable-dynamic-translation-for-now-assist-applications.md).

**Note:** If you don't see this option, you must activate the ServiceNow Otto panel. For more information, see [Activate the ServiceNow Otto panel standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/activate-now-assist-panel.md).

</td></tr></tbody>
</table>13. Select **Save and continue** to go to the next step.

14. Review your choices and select **Activate** to complete the configuration for the skill.

15. Select **Return to Sourcing and Procurement Operations.**.

    The skill is activated.


-   **[Customize an AI skill in Sourcing and Procurement Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/cust-now-assist-spo-skill.md)**  
Customize an AI skill in SPO so that fulfillers and requesters can use the AI skills in the Source-to-Pay Workspace, Shopping Hub, and in the Core UI.
-   **[Skill inputs for ServiceNow Otto for Sourcing and Procurement Operations \(SPO\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/input-triggers-now-assist-spo.md)**  
You can configure some of the inputs for a generative AI skill. Inputs permit you to determine how and when a skill is used.
-   **[Application plugins for AI capabilities in SPO](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/spo-ai-plugins.md)**  
View the consolidated list of plugins required to use AI capabilities in Sourcing and Procurement Operations.
-   **[Activate the Spend categorization agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/activate-spend-categorization-agent.md)**  
The Spend categorization agent predicts product and spend categories on purchase requisition lines. Complete the configuration tasks that activate the agent and its supporting prediction services in ServiceNow Otto for SPO.

**Parent Topic:**[ServiceNow Otto for Sourcing and Procurement Operations \(SPO\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/now-assist-spo.md)

