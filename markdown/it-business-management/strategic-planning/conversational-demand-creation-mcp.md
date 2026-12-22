---
title: Conversational demand management using MCP for Strategic Portfolio Management
description: Create, update, and track demands by chatting with an AI assistant that is connected to MCP for Strategic Portfolio Management. Describe the work in your own words or share a document, and the assistant maps your content to demand fields for you.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/strategic-planning/conversational-demand-creation-mcp.html
release: australia
product: Strategic Planning
classification: strategic-planning
topic_type: concept
last_updated: "2026-12-07"
reading_time_minutes: 5
keywords: [MCP, AI assistant, create demand, similar demands]
breadcrumb: [Manage demands, Use, Next Experience for Demand Management in Strategic Planning, Strategic Planning, Strategic Portfolio Management]
---

# Conversational demand management using MCP for Strategic Portfolio Management

Create, update, and track demands by chatting with an AI assistant that is connected to MCP for Strategic Portfolio Management. Describe the work in your own words or share a document, and the assistant maps your content to demand fields for you.

**Important:**

Generative AI may produce inaccurate or incomplete information. Review the demand details that the AI assistant shows you before you confirm any change.

Demand users often capture new work in a document or chat while they collaborate with stakeholders. Instead of copying that content into the demand form field by field, you can ask an AI assistant to create the demand for you. Additionally, you can use it to check whether a similar demand already exists and keep the demand up to date afterward.

The Model Context Protocol \(MCP\) server for SPM connects an AI assistant, such as Claude, to your instance. Any AI client that supports MCP can use the demand tools.

For more information on the setup and use of MCP for Strategic Portfolio Management, see [MCP for Strategic Portfolio Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/spm-mcp-server-landing-page.md).

## How it works

A typical conversation follows these stages:

1.  **Describe the work:** You describe the work in the chat, and optionally attach or paste a supporting document.
2.  **Check for similar demands:** The assistant searches for existing demands that match your idea and lists any it finds. You decide whether to create a demand or work with an existing one.
3.  **Review the details:** The assistant fills in the demand fields it can from your content and asks you for anything it couldn't find.
4.  **Preview and create:** The assistant shows a preview of the demand. After you confirm, it creates the demand in the Draft state and gives you the demand number and a link.
5.  **Fill in the gaps:** You can add or change field values later in the same chat. The assistant previews each change and saves it after you confirm.
6.  **Track progress:** You come back to the assistant to ask for the status of your demands and to read their latest comments.

To refer to an example of how this process looks, see [Raising and tracking a demand with an AI assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/strategic-planning/raising-tracking-demand-ai-assistant.md).

## Demand tools

The following demand tools are available to AI clients through the MCP for Strategic Portfolio Management server:

|Tool name \[ID\]|Description|
|----------------|-----------|
|Get Demands \(sn\_spm\_mcp.get\_demands\)|Finds demands that you can read by number, text in the title or description, your own demands, or field filters. Results are listed newest first. This tool doesn't change any records.|
|Get Similar Demands \(sn\_spm\_mcp.get\_similar\_demands\)|Finds demands that are similar to an existing demand or to an idea that you describe, so that you can avoid creating duplicates.|
|Get Demand Work Notes and Comments \(sn\_spm\_mcp.get\_demand\_work\_notes\_and\_comments\)|Returns the comments of a demand, newest first. Returns work notes instead when you ask for them and have access to them.|
|Create Demand \(sn\_spm\_mcp.create\_demand\)|Creates a demand in the Draft state after showing you a preview, and returns the demand number and a link to the record.|
|Update Demand \(sn\_spm\_mcp.update\_demand\)|Changes one or more fields on an existing demand after showing you a preview, and returns the old and new value of each changed field.|

Each tool except Create Demand requires a minimum role of it\_demand\_user. Any user can use the Create Demand tool to create a demand. The assistant can only return or change demands that you have access to in your instance.

## Considerations

Consider the following when you work with demands through an AI assistant:

-   Demands created through the assistant don't go through the Service Catalog request form, so its notifications and routing don't run. Demand business rules still apply.
-   Setting fields such as the assignment group or demand manager only saves those values. It doesn't start a workflow.
-   The assistant can read a document that you share in the chat, but it can't attach files to the demand. Add attachments on the demand record after it's created.
-   The assistant can't change the state of a demand, and it can't update demands that are in the Rejected or Completed state. Use Next Experience for Demand Management to move a demand forward.
-   For an existing demand, the assistant first returns the similar demands already saved on that demand. Otherwise, AI Search finds demands that match the text beyond the platform similarity threshold. Results don't include a similarity score.
-   The assistant can't search for demands by date.

**Related topics**  


[Raising and tracking a demand with an AI assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/strategic-planning/raising-tracking-demand-ai-assistant.md)

[Create a demand](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/strategic-planning/create-demand-from-dw.md)

[MCP for Strategic Portfolio Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/spm-mcp-server-landing-page.md)

[Configuring MCP for Strategic Portfolio Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/configuring-spm-mcp-server.md)

