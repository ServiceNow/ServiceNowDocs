---
title: Data analysis agent skills
description: A data analysis agent skill gives the Data Analysis Agent a deterministic workflow for a known, repeatable analysis pattern. You author a data analysis skill as a knowledge article, and agentic workflows use it automatically after you publish it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/security-management/now-assist-data-analysis-agent-skills.html
release: australia
topic_type: concept
last_updated: "2026-12-10"
reading_time_minutes: 7
keywords: [data analysis agent, agent skill, agentic workflow, Vulnerability Exposure Analysis, Common AI Skills]
breadcrumb: [Evaluate vulnerability exposure data using generative AI with Security Exposure 360, Use, Unified Security Exposure Management, Security Operations]
---

# Data analysis agent skills

A data analysis agent skill gives the Data Analysis Agent a deterministic workflow for a known, repeatable analysis pattern. You author a data analysis skill as a knowledge article, and agentic workflows use it automatically after you publish it.

## How the Data Analysis Agent uses a skill

By default, the Data Analysis Agent \(DAA\) reasons dynamically, turn by turn, about how to retrieve and analyze data for an open-ended question. A skill is the opposite approach. It encapsulates specific, repeatable business logic as a fixed sequence of steps that DAA follows instead of its default reasoning.

At the start of every turn, the DAA receives a lightweight catalog of all available skills that lists only their names and descriptions. The DAA semantically matches the intent of the user's question against this catalog.

A match requires exactly one clearly fitting skill. If more than one skill might apply, or none clearly applies, the DAA falls back to its standard dynamic workflow. When a skill matches, DAA loads the full instructions of the skill and follows them for the remainder of the turn. Any references or links that the skill produces are consolidated into the final answer automatically.

The catalog is read at runtime on every turn. After you publish a skill, the DAA can discover and invoke it without a code change, an agent configuration change, or a redeployment.

## Data Analysis Agents and knowledge base articles

Generative AI skills are knowledge articles that are stored in the Knowledge base \(kb\_knowledge\_base\) table. These articles are linked to **Common AI Skills** and used by agentic workflows to answer the questions you submit to an AI agent.

For example, the Security Exposure 360 agentic workflow is linked to two knowledge base articles that are shipped with the ServiceNow Otto for Unified Security Exposure Management \(sn\_vul\_ai\) application. These skills are used by the Exposure 360 workflow to help the agent answer questions about your vulnerability data in plain language. It does this through the Data Analysis Agent which retrieves and analyzes data from your instance. By default, the agent explores your data to answer each question, working out which tables to query and how to assemble the answer. This exploratory approach can answer almost any question, but the path the agent takes can vary from one question to the next.

Skills add deterministic logic to answer your questions. A skill, or, in this context, a knowledge article, defines the route the agent follows and the format of the answer for a known and repeatable question pattern. When the intent of a question matches a skill, the agent follows the instructions in the article instead of searching so questions of the same type return consistent results.

These skills complement agentic workflows such as the Security Exposure 360 workflow. When a question matches a known analysis pattern, the skill returns consistent, predictable results. Otherwise, the DAA uses its standard dynamic workflow.

The Security Exposure 360 agentic workflow includes two skills by default, Vulnerability Exposure Analysis and Remediation Compliance Insights located in the Common AI Skills knowledge base. You can add skills of your own by creating articles in the Common AI Skills knowledge base for analysis patterns that are specific to your organization. Because a skill is a knowledge article, you create it and publish it with the existing knowledge management features of the platform. You don't need to change the agent or its configuration.

The agent discovers skills through a skills catalog tool. This tool retrieves the names and descriptions of every skill that is published in the Common AI Skills knowledge base in your instance.

## Skill structure

The skills used by the Security Exposure 360 agentic workflow are knowledge articles in the **Common AI Skills** knowledge base. You can create a skill in the Knowledge Center workspace, and it ships from the scope of your own application. The only artifact is the knowledge article record. No accompanying script or agent configuration change is required. See [Create a data analysis agent skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/now-assist-create-data-analysis-agent-skill.md) for more information.

You must have the sn\_cmn\_ai.data\_analysis\_agent\_user or sn\_cmn\_ai.data\_analysis\_agent\_admin roles to view the Data Analysis Agent data.

The short description of the article is the name of the skill. Use a distinct, descriptive name, because the DAA uses this value to identify and invoke the skill. Treat the name as a stable identifier after you publish the skill.

The article body contains the following parts, in any order:

-   An opening sentence that summarizes what the skill does. Keep it to approximately 100 characters, because it is the basis of the discoverable description of the skill.
-   A deterministic workflow that describes the sequence of steps, and the branches where applicable, for what data to retrieve and how to analyze it.
-   An optional disambiguation statement, placed last, that describes when to use the skill and when not to. Include one whenever the scope of a skill could be confused with another skill.
-   An output format that defines the required structure of the final answer. The instructions of the skill replace the default formatting guidance of DAA for the turn.
-   An output format that defines a structured report for each branch, requires reference records to appear by display name, and prohibits fabricated counts or severities.

## How a skill becomes discoverable

A skill is discoverable only when its record in the knowledge article table \(`kb_knowledge`\) meets the requirements in the following table.

|Field or table|Purpose|Constraint|
|--------------|-------|----------|
|**kb\_knowledge\_base**|Knowledge base table that contains the skill.|Must be **Common AI Skills**.|
|**short\_description**|Name of the skill, shown in the catalog and used to invoke the skill.|Mandatory. Maximum of 100 characters.|
|**text**|Article body that contains the full instructions of the skill.|Approximately 65,000 characters.|
|**meta\_description**|Discoverable description that DAA uses for matching.|Derived automatically from the article body.|
|**workflow\_state** and **active**|Publication status of the skill.|Must be `published` and `true`.|

## Key constraints

You don't author the discoverable description of a skill directly. After every save, the Populate Meta Description business rule derives it from the article body. The rule strips formatting and truncates the text to a maximum of 100 characters. The truncation is word-aware, so it extends only as far as needed to complete the word in progress instead of cutting mid-word.

The first 100 characters of the body must be carefully written, because the platform derives a field called Meta description from it. The skill creates this field with the first hundred characters of the body. To see examples, you can look at the Vulnerability Exposure Analysis and Remediation Compliance Insights skills on the Knowledge Base table \[kb\_knowledge\_base\].

The DAA reads this derived value for skill matching. The more precise the opening sentence of the article body, the more reliable the match.

The entire article body is capped at approximately 65,000 characters, which is the effective limit on the length of the instructions of a skill. Split a skill that approaches this size into narrower, more focused skills.

## Considerations for managing skills

Because the catalog surfaces every published and active article without distinction, keep skills that you are drafting or testing inactive or in a draft state until they are ready.

Overlapping skill scopes reduce matching reliability. Write disambiguation statements so that they are mutually exclusive across skills.

After you publish a skill, validate it in the Agent Studio playground or the conversational interface. Submit a question that you expect to match, and confirm that DAA dispatches the skill instead of using its default workflow. If DAA fails to match the skill on relevant questions, or matches it on unrelated questions, refine the opening sentence and the disambiguation statement, and then test again.

**Parent Topic:**[Evaluate vulnerability exposure with Security Exposure 360](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/now-assist-review-vulnerability-exposure-data.md)

**Related topics**  


[Evaluate vulnerability exposure with Security Exposure 360](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/now-assist-review-vulnerability-exposure-data.md)

