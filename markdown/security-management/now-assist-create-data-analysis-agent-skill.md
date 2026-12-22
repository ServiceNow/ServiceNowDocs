---
title: Create a data analysis agent skill
description: Create a knowledge article in the Common AI Skills knowledge base to add a skill to the Security Exposure 360 agentic workflow. After you publish the article, the Data Analysis Agent can discover the skill and use it to answer matching questions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/security-management/now-assist-create-data-analysis-agent-skill.html
release: australia
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 4
keywords: [data analysis agent, agent skill, Common AI Skills, Security Exposure 360, knowledge article]
breadcrumb: [Evaluate vulnerability exposure data using generative AI with Security Exposure 360, Use, Unified Security Exposure Management, Security Operations]
---

# Create a data analysis agent skill

Create a knowledge article in the Common AI Skills knowledge base to add a skill to the Security Exposure 360 agentic workflow. After you publish the article, the Data Analysis Agent can discover the skill and use it to answer matching questions.

## Before you begin

Before you begin, review the concepts in [Data analysis agent skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/now-assist-data-analysis-agent-skills.md).

Role required: sn\_cmn\_ai.data\_analysis\_agent\_admin

## Procedure

1.  Navigate to **All** &gt; **Knowledge Center** to open the Knowledge Center workspace

2.  Locate the Actions card on the Home page and select **Create an article**.

3.  Select **Create new**.

4.  Select **Common AI Skills**.

5.  Select a **Standard** article template, and then select **Next**.

    The Create New Knowledge tab opens a new record. With the Details tab selected, fill in the fields.

<table id="table_esk_mtl_hlc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Short description

</td><td>

Enter a name for the skill in the Short description field.

 The short description is the name of the skill. Use a distinct, descriptive name to describe what the skill does.

 To review the articles published for the Security Exposure 360 agentic workflow, navigate to the Knowledge Bases \(kb\_knowledge\_base\) table. Locate the Common AI Skills knowledge base and open he record. On the Knowledge tab you can open the Vulnerability Exposure Analysis and Remediation Compliance Insights articles in HTML.

</td></tr><tr><td>

Knowledge base

</td><td>

If not displayed, in the **Knowledge base** field, select **Common AI Skills**. Only articles that belong to this knowledge base are discovered as skills for the Security Exposure 360 agentic workflow.

</td></tr><tr><td>

Category

</td><td>

Optional.

</td></tr><tr><td>

Language

</td><td>

English

</td></tr><tr><td>

Article type

</td><td>

Select the format.-   HTML- Select the **&lt;/&gt;** icon in the upper right to open the HTML editor. The article renders with formatting such as headings, bullets, and numbered lists. This method typically requires a technical author.
-   Wiki
-   Markdown
-   Text- Drag a text block from the blocks panel to the main section of the editor, and then type your content. The content remains as plain text after you publish it.
You might prefer to select the HTML format so that you can copy and paste HTML content into the editor.

Begin the Article body with an opening sentence of about 100 characters that states what the skill does. The platform derives the meta description from the first 100 characters of the body, and the agent uses this description to match the question of a user to the skill. No warning appears when the opening sentence exceeds 100 characters, so write the most important information first.

The body also includes the following parts:

-   A deterministic workflow that describes the steps, and the branches where applicable, for what data to retrieve and how to analyze it.
-   Optionally, a disambiguation statement that describes when to use the skill and when not to.
-   An output format that defines the structure of the final answer.


</td></tr><tr><td>

Scheduled publish date

</td><td>

Enter a date you want the article published. After you select **Publish**, the article is released on the date you select.

</td></tr><tr><td>

Valid to

</td><td>

Enter an expiration date.

</td></tr><tr><td>

Version

</td><td>

Read-only.

</td></tr><tr><td>

Translated from

</td><td>

 

</td></tr><tr><td>

Attachment link

</td><td>

 

</td></tr><tr><td>

Display attachments

</td><td>

 

</td></tr></tbody>
</table>6.  When you're done editing, select **Save**.

    Keep the skill in a draft state or inactive until you're ready to use it. The article is saved in a draft state and is added to the knowledge article table \(Knowledge Bases \(kb\_knowledge\_base\).

    **Note:** Saving the article does not publish it.

7.  Edit the draft to refine the short description and the article body.

8.  Select **Publish** to make the article available and activated.

    The article must be in the published workflow state for the agent to discover it.

    The agent can discover the skill and uses it when the intent of a question matches the skill.

9.  Test the skill by submitting a question that you expect to match it.

    You can test the skill in any of the following locations:

    -   The Security Exposure 360 agentic workflow
    -   The Agent Studio playground
    -   The conversational interface
    Confirm that the agent follows the skill instead of its default workflow.

10. If the agent doesn't match the skill to relevant questions, or matches it to unrelated questions, revise the article.

    Refine the opening sentence and the disambiguation statement, and then test the skill again.


## What to do next

Navigate to **AI Agent Studio** &gt; **Data analysis agent**. Locate the Retrieve skill instructions and Fetch skills catalog tools. These tools look for and invoke any metadata and instructions that are in published skills in the Common AI Skills Knowledge Base.

**Parent Topic:**[Evaluate vulnerability exposure with Security Exposure 360](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/now-assist-review-vulnerability-exposure-data.md)

**Related topics**  


[Data analysis agent skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/now-assist-data-analysis-agent-skills.md)

[Evaluate vulnerability exposure with Security Exposure 360](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/now-assist-review-vulnerability-exposure-data.md)

