---
title: Create demands by using the conversational experience in Virtual Agent
description: Use the conversational experience of ServiceNow Otto for Virtual Agent to create a demand from any application that supports Virtual Agent.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/strategic-planning/demand-creation-using-now-assist.html
release: brazil
product: Strategic Planning
classification: strategic-planning
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [Create a demand,]
breadcrumb: [Create a demand, Manage demands, Use, Next Experience for Demand Management in Strategic Planning, Strategic Planning, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create demands by using the conversational experience in Virtual Agent

Use the conversational experience of ServiceNow Otto for Virtual Agent to create a demand from any application that supports Virtual Agent.

## Before you begin

**Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-native-sku-overview.md).

-   An application that supports Virtual Agent is installed.
-   The conversational experience for demand creation is configured.

Role required: none

## About this task

In the application that supports Virtual Agent, for example Employee Service Center, start with a prompt to create a demand in the chat. Through a series of questions, Virtual Agent prompts you to provide information for the questions that you configured for a catalog item. Virtual Agent understands the context and maps the information that you provide in response to a question to an appropriate catalog item, in this case, a demand.

## Procedure

1.  Navigate to **All** &gt; **Self-Service** &gt; **Employee Center**.

2.  Select **Open chat window**.

3.  Enter an instruction to start the conversation with Virtual Agent.

    You can start with a basic instruction such as **Create demand** or an elaborate instruction that includes the demand's information. The following examples show how each instruction is handled in the chat.

<table id="table_msb_5jw_hbc"><thead><tr><th>

Instruction

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Short: **Create demand**

</td><td>

Virtual Agent starts a conversation to ask more information from you about the demand through a series of questions:-   What is the name of your demand?
-   What is the reason for this demand?
-   What are the risks associated with performing this demand?
The information you provide is used to fill in the fields of the Demand form. You can skip answering a question that is related to non-required fields by entering **skip**.

\[Omitted image "now-assist-demand-short-prompt.png"\] Alt text: Basic instruction to create a demand using Virtual Agent chat in the Employee Center.

</td></tr><tr><td>

Elaborate: **Create a demand with the name Upgrade MyApp and business justification as upgrade and risk of not performing as milestones will be missed.**

</td><td>

Using the context that you provided, Virtual Agent automatically matches it to the relevant field on the Demand form.

 It then instructs you to enter information of only those fields that you haven't provided, such as the risk associated with performing the demand, assumption, and others.

 You can skip answering a question that is related to non-required fields by entering **skip**.

</td></tr></tbody>
</table>4.  Review the information that Virtual Agent filled in for the Demand form fields.

    You can choose to make changes or submit.

5.  Add attachments for the demand.

    The information that you provided is submitted to create a demand. Virtual Agent creates a demand and provides the information such as its number, short description, and state.

    The conversation is now complete.


**Related topics**  


[Using ServiceNow® Otto for Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/using-now-assist-in-va.md)

