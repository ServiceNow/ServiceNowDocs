---
title: Rules and skills apply best practices consistently in Autonomous Engineer
description: Use rules and skills to make Autonomous Engineer follow your standards and repeat your processes the same way every time. Rules set the standard. Skills set the process.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/ae-rules-skills.html
release: australia
topic_type: concept
last_updated: "2026-12-03"
reading_time_minutes: 4
keywords: [rules, skills, instructions, Autonomous Engineer, standards]
audience: programmer
breadcrumb: [Overview, Autonomous Engineer, Agentic development on the ServiceNow AI Platform, Building applications]
category: AI-assisted application development
---

# Rules and skills apply best practices consistently in Autonomous Engineer

Use rules and skills to make Autonomous Engineer follow your standards and repeat your processes the same way every time. Rules set the standard. Skills set the process.

## Why use rules and skills

Instructions that you type in a chat last only as long as that chat. The next session starts from zero. When several developers make the same request, they can also get different names, structure, and results.

Rules and skills solve both problems by storing your standards and processes in the instance, so they apply without anyone retyping them.

-   A rule holds the standard. It loads on every turn, so the standard applies without anyone retyping it.
-   A skill holds the process. It loads when it is called by name, so the same steps run the same way every time.

## How to create rules and skills

For instructions on how to create rules and skills, see [Configure custom skills and rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ba-configure-custom-skills-rules.md).

**Note:** Check your entitlements to determine whether you have access to custom skills and rules in Build Agent or Autonomous Engineer.

## Rules compared with skills

| |Rule|Skill|
|---|----|-----|
|When it loads|On every turn|On demand, when called by name|
|What it defines|A standard that applies on every turn|A process for one kind of task|
|Typical use|Naming conventions, required fields, or organizational standards|Internal guidelines for creating a specific type of record or handling a particular workflow pattern|
|Example|Reuse existing artifacts before creating new ones|Guide the creation of a catalog item from requirements through completion|

## Anatomy of an instruction

Rules and skills are records with the following key fields.

|Field|Description|
|-----|-----------|
|Type|How the instruction loads. A rule loads on every turn. A skill loads on demand when called by name.|
|Applies To|Coverage. Use **Instance** for team standards, **Application** for one app, and **Me** for personal preferences.|
|Instructions for Build Agent|Plain text that Build Agent follows, up to 2,000 characters. Clear, structured prose works best.|
|Active|On or off setting for the instruction, controlled from the Build Agent settings. No restart is needed.|

## Applies To coverage levels

The **Applies To** setting controls which Build Agent or Autonomous Engineersessions can use the instruction. The coverage levels from broadest to narrowest are as follows:

-   **Instance**

    Applies to all Build Agent and Autonomous Engineer sessions on the instance.

-   **Application**

    Applies only when Build Agent or Autonomous Engineer is working within a record's application scope.

-   **Me**

    Applies only to sessions for the user who created the instruction. These instructions are stored separately from instance and application instructions.


## Practices for consistent results

-   Keep rules short: Every active rule uses context on every turn, so write only what must always apply.
-   Keep skills focused: Give each skill one job with clear steps. A short skill runs consistently and reads the same way every time.
-   Add an approval gate: Have the skill display its plan before it builds, so you review the plan instead of cleaning up afterward.
-   Scope deliberately: Use **Me** for personal preferences, **Application** for one app, and **Instance** for team standards.

## Example: standardize catalog item creation

A rule and a skill work together to keep catalog items consistent.

-   The catalog\_item\_standards rule loads on every turn. It defines the standards that every catalog item must follow. For example, the rule can require Build Agent or Autonomous Engineer to do the following:
    -   Check for an existing item, variable set, or flow before creating one.
    -   Attach the requestor variable set instead of rebuilding its questions.
    -   Use Select Box variables with a **None** option and a default value for fixed choices.
    -   Make no changes in the global scope.
-   The new\_catalog\_item skill runs when called by name. It guides the creation process from requirements through completion. For example, the skill can direct Build Agent or Autonomous Engineer to do the following:
    -   Attach the requestor variable set first.
    -   Ask only for missing information.
    -   Present the planned item, variables, and flow for approval before building.
    -   Create the item, flow, and user criteria, and then report what it created.

## Additional instruction examples

Some example instructions are:

-   Rules:
    -   `reuse_before_create`

        `Check for existing artifacts before generating new ones. Before creating a table, field, business rule, script include, flow, or UI action, search the instance for something that already covers the requirement. Prefer extending an approved existing artifact over creating a near-duplicate. If a close match exists, tell me about it and wait before proceeding.`

    -   `naming_convention`

        `Use our application prefix. All tables and fields you create use our approved prefix followed by the application short name. Match existing naming in the app you're working in rather than introducing a new pattern.`

-   Skill:

    `security_review`

    `Audit the app for access control and risky patterns. Review the current application and report on tables with missing or overly broad ACLs, client scripts using GlideRecord, scripts running with elevated privileges they don't need, and roles granted more broadly than the workflow requires. For each finding, give the artifact name, the risk in one sentence, and the change you recommend. don't make changes. Report only.`


**Parent Topic:**[Exploring Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/exploring-autonomous-engineer.md)

