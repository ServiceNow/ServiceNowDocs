---
title: Exploring Autonomous Engineer
description: Autonomous Engineer is an agentic worker that accepts requirements, generates a structured implementation plan, and builds all work items in parallel using background agents.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/exploring-autonomous-engineer.html
release: australia
topic_type: concept
last_updated: "2026-11-09"
reading_time_minutes: 5
keywords: [Autonomous Engineer, Build Agent, planning phase, execution phase, work items, agent packs, background agents, implementation plan, ATF tests, ServiceNow Studio]
audience: programmer
breadcrumb: [Autonomous Engineer, Agentic development on the ServiceNow AI Platform, Building applications]
category: AI-assisted application development
---

# Exploring Autonomous Engineer

Autonomous Engineer is an agentic worker that accepts requirements, generates a structured implementation plan, and builds all work items in parallel using background agents.

## Autonomous Engineer overview

Implementing applications on the ServiceNow AI Platform can require manual effort between defining requirements and building the application. Autonomous Engineer takes your requirements as input and drives the full implementation lifecycle end-to-end.

Autonomous Engineer follows two sequential phases: planning and execution. You remain in control throughout both phases. Autonomous Engineer requires your review and approval before building.

Autonomous Engineer is available in ServiceNow Studio and supports custom applications. Autonomous Engineer uses agent packs with platform knowledge to run implementations.

## How Autonomous Engineer works

-   **Planning phase**

    Provide your requirements in any of the following forms:

    -   A natural language prompt or paragraph.
    -   A file upload, such as a CSV of user stories.
    Autonomous Engineer reads your requirements and conducts an interview to resolve ambiguous or incomplete details. It queries your instance to identify existing artifacts and metadata such as tables, roles, fields, and catalog items, so existing artifacts aren't duplicated.

    The output of planning is a plan with work items. Work items are structured in an Agile user story format and include a description and acceptance criteria. They are grouped into logical sections and sequenced using a dependency graph so that each work item executes only after its dependencies are complete.

    Review every work item before execution begins. You can read the details, edit the content, and make changes to align the plan with your requirements. Nothing is built until you approve the plan and its work items.

-   **Execution phase**

    After you approve the plan, Autonomous Engineer generates a background agent for each work item and builds all work items in parallel. Each agent runs in isolation. The plan dashboard displays the status of each work item as it progresses.

    For each work item, Autonomous Engineer builds the required metadata, runs Test Agent to generate Automated Test Framework \(ATF\) tests, and runs those tests. If tests fail, Autonomous Engineer identifies the root cause and attempts to resolve the failure through several retry cycles. Work items that can't be resolved automatically appear in the plan dashboard and the chat panel for your review.

    When all work items are complete, Autonomous Engineer generates an update set for the plan. Export the update set and deploy it for user acceptance testing or to a production environment.

    To view and manage all your plans across sessions, use the **Plans** view in the Build Agent navigator panel. For more information, see [Plans in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-plans.md).


## Manual steps

Some implementation tasks fall outside what Autonomous Engineer can perform autonomously, such as activating plugins. When a plan includes steps that require manual action, Autonomous Engineer lists those steps in a manual verification section before you run the plan. Completing manual steps before execution reduces the risk of work items failing because of missing dependencies.

## Autonomous Engineer benefits

Autonomous Engineer supports application development on the ServiceNow AI Platform in the following ways:

-   Parallel execution of work items.
-   Automatic ATF test generation and retry cycles for failed tests.
-   Structured planning with dependency sequencing so artifacts are built in the correct order.
-   A single update set output, ready for deployment to test or production environments.
-   Consolidation of requirements across multiple sources and systems.
-   Clarification and validation of complex requirements.

## What to explore next

For more information about configuring and using Autonomous Engineer, see:

-   [Configure Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/configure-autonomous-engineer.md)
-   [Using Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-using-autonomous-engineer.md)
-   [Autonomous Engineer reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/autonomous-engineer-reference-landing.md)

-   **[Autonomous Engineer and Build Agent modes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-mode-comparison.md)**  
Compare how you work, plan, build, test, and receive output in Autonomous Engineer and Build Agent.
-   **[Autonomous Engineer and Build Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-build-agent-relationship.md)**  
Autonomous Engineer and Build Agent are separate products that work together. Autonomous Engineer uses Build Agent as its execution layer.
-   **[Agent packs for Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown)**  
Agent packs bundle the domain knowledge, tools, and skills that Autonomous Engineer uses to plan and implement custom applications.
-   **[Rules and skills apply best practices consistently in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-rules-skills.md)**  
Use rules and skills to make Autonomous Engineer follow your standards and repeat your processes the same way every time. Rules set the standard. Skills set the process.
-   **[Accessibility skill in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-accessibility-skill.md)**  
Autonomous Engineer supports an accessibility skill that directs it to apply accessibility practices when it creates or changes user interface code. The accessibility skill is enabled by default.
-   **[Autonomous Engineer conversations panel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-chat-panel.md)**  
The Autonomous Engineer conversations channel, also called the chat panel, within Build Agent is where you interact with the AI agent during planning and development. Use it to submit requests, review responses, run tests, and apply generated code.
-   **[Using the dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-plan-dashboard.md)**  
The Autonomous Engineer dashboard displays the status of every work item in your plan and provides navigation to individual work items, milestones, and pre-flight verification items.
-   **[Resilience in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-resiliency.md)**  
Autonomous Engineer monitors background agents during execution and automatically detects and retries work items that get stuck or unresponsive.
-   **[Supported models for Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-supported-models.md)**  
Learn which AI models and versions Autonomous Engineer supports and how to change them. Use this information to verify compatibility and select the right model for your task.
-   **[Supported tools for Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-supported-tools.md)**  
Autonomous Engineer tools support application development tasks such as semantic search, schema inspection, code search, planning, UI validation, database querying, app navigation, and script execution. Each tool extends what Autonomous Engineer can do during a build session.
-   **[MCP connections and Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-mcp-connections.md)**  
MCP connections enable Autonomous Engineer to access external tools and resources through standardized communication, extending the planning and implementation workflow with data and context from third-party systems.
-   **[Playbooks in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-playbooks.md)**  
Use Autonomous Engineer to author and manage Playbook Designer artifacts through a chat. You can generate playbook structures, configure activities, set runtime permissions, and define launcher configurations without manually navigating the Playbook Designer UI.
-   **[Autonomous Engineer governance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-governance.md)**  
Governance controls for Autonomous Engineer are managed through Build Agent.
-   **[Autonomous Engineer limitations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-limitations.md)**  
Understand the constraints that apply to Autonomous Engineer before you build or deploy. Because Autonomous Engineer depends on Build Agent as its execution layer, limitations affecting Build Agent, including regulated environment restrictions and deployment constraints also apply.

**Parent Topic:**[Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/autonomous-engineer.md)

