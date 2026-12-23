---
title: Managing AI agents in Assistant Designer Asset library
description: View AI agents created in AI Agent Studio through Assistant Designer Asset library.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/conversational-interfaces/virtual-agent/managing-use-cases-ai-agents.html
release: zurich
product: Virtual Agent
classification: virtual-agent
topic_type: concept
last_updated: "2025-08-06"
reading_time_minutes: 2
keywords: [Virtual Agent, Designer, AI Agents]
breadcrumb: [Getting started with Assistant Designer Asset library, Build and deploy, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Managing AI agents in Assistant Designer Asset library

View AI agents created in AI Agent Studio through Assistant Designer Asset library.

**Note:** An updated Assistant Designer Asset library user interface is available when you install ServiceNow Otto in Virtual Agent. This content assumes that you can see the list view. If ServiceNow Otto in Virtual Agent is not installed, you see the legacy UI and topics page. For more information, see [Virtual Agent Designer legacy topics page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/vad-prev-topics-page.md).

**Role required**: virtual\_agent\_admin

When you select an AI agent, it opens in AI Agent Studio. AI agents currently can't be created or edited in Assistant Designer Asset library. You can only view them in Assistant Designer Asset library. They can be created, edited, tested, and deleted only in AI Agent Studio. For more details, see [AI Agent Studio overview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/intelligent-experiences/ai-agent-studio.md).

## AI agents in Assistant Designer Asset library

Select the **AI agents** option to see all the AI agents activated for Assistant Designer Asset library.

|Column|Description|
|------|-----------|
|Name|Name of the AI agent. Select the AI agent to open it in AI Agent Studio.|
|Type|AI agent.|
|Status|Status type such as Published.|
|Active|Whether the AI agent is active or inactive.|
|Last modified|Time when the AI agent was last modified.|
|Description|Description of the AI agent.|

Use the row actions icon \( \[Omitted image "kebab-menu.png"\] Alt text:\) to work with visibility settings for **Promoted**, **Discoverable**, **Visible**, and **Active**:

<table id="table_fsb_pt1_cfc"><thead><tr><th>

Option

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Promoted

</td><td>

Option to toggle the AI agent's **Promoted** status to show as a suggested conversational asset in the virtual assistant.You must first select an assistant to promote the AI agent.

</td></tr><tr><td>

Discoverable

</td><td>

Option to toggle the AI agent's **Discoverable** status. If discoverable, the AI agent is invoked when matched with a user's utterance.

</td></tr><tr><td>

Visible

</td><td>

Option to toggle the AI agent's visibility to users. If visible, the AI agent appears whenever the **Show me everything** option is selected in the conversation.

</td></tr><tr><td>

Active

</td><td>

Option to toggle the AI agent's active status. If active, the AI agent is available within the conversation.

</td></tr><tr><td>

Delete

</td><td>

Delete option for AI agent is inactive in Assistant Designer. The AI agent can only be deleted from AI Agent Studio.

</td></tr></tbody>
</table>AI agents become available in Assistant Designer Asset library based on the display settings in AI Agent Studio. To enable an AI agent to appear in Assistant Designer Asset library, perform the following:

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Overview** and select the AI agent.
2.  Select the **Define availability** tab.
3.  In the **Engage via Virtual Agent assistants** card:

    -   Activate the **Allow** toggle switch.
    -   Under **Choose chat assistants**, select the assistants where the AI agent becomes discoverable.
    \[Omitted image "va-card-ai-agent-2.png"\] Alt text: Virtual Agent card in an AI agent.


For detailed information about creating AI agents, see [Create an AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/intelligent-experiences/configure-next-best-action-agent.md).

**Parent Topic:**[Getting started with Assistant Designer Asset library](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/conversation-designer-virtual-agent.md)

**Related topics**  


[Agentic conversations in Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/agentic-conversations-vad.md)

