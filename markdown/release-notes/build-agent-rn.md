---
title: Build Agent and Autonomous Engineer release notes
description: The ServiceNow Build Agent and Autonomous Engineer applications enable developers to create, edit, and deploy full-stack applications and metadata through a conversational interface. See the following sections for release notes by version.Build Agent and Autonomous Engineer include error analysis for stopped work items, manual work item editing, and auto-advance plan execution.Build Agent and Autonomous Engineer add support for new AI models.The October 2026 release of Build Agent and Autonomous Engineer includes Git integration, new model support, and more.Build Agent includes enhancements in the September 2026 release, such as Autonomous Engineer for spec-driven full-stack development, expanded Automated Test Framework capabilities, and MCP support.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/build-agent-rn.html
release: brazil
topic_type: topic
last_updated: "2026-12-07"
reading_time_minutes: 13
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, Build Agent, Autonomous Engineer, work items, implementation plan, Test Agent, ATF, Build Agent, Test Agent, ATF, automated testing, test suite, Autonomous Engineer, scheduled prompts, scheduled jobs, implementation plan, GraphQL, ACL, playbook, Playbook Designer, optional activity, launcher configuration, playbook permissions, agentic activity]
breadcrumb: [App development and low-code release notes, Product release notes]
---

# Build Agent and Autonomous Engineer release notes

The ServiceNow® Build Agent and Autonomous Engineer applications enable developers to create, edit, and deploy full-stack applications and metadata through a conversational interface. See the following sections for release notes by version.

## About Build Agent and Autonomous Engineer

-   Accelerate development by reducing backlogs and enabling faster deployment of new business applications, without requiring developers to manually handle repetitive build, test, and deployment steps.
-   Describe an application in natural language to autonomously generate code, organize files, and manage both UI and back-end components, making development available to users at any level.
-   Support automated testing through Automated Test Framework \(ATF\) test suite generation and execution, reducing the manual effort required to validate new or updated applications.
-   Decrease development costs because Build Agent handles code compilation, quality checks, and documentation of existing applications automatically.
-   Enable agentic development by letting you create agentic workflows, custom AI agents, and skills tailored to your organization directly from within ServiceNow Studio.

See [Build Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/build-agent.md) and [Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/autonomous-engineer.md) for more information.

## Activation and other requirements

-   **Activation information**

    Build Agent \(Trial\) is a ServiceNow AI Platform feature that is active by default starting with the Brazil release. For Build Agent, you must install ServiceNow Otto for Creator. You must install Autonomous Engineer.In AI Admin Hub, you must also turn on the Build Agent Premium, Build Agent Preprocessor skills, and the Autonomous Engineer skills.

    **Note:** Unlike Build Agent Premium, Build Agent \(Trial\) is automatically enabled by default.

    On some instances, Build Agent system properties, including `sn_build_agent.foundry_base_url`, are not updated. As a result, Build Agent might not load the correct models from the model registry, and Autonomous Engineer might not work as expected. If you experience these issues, update to the latest version of Build Agent.

-   **Additional requirements**
    -   Build Agent is dependent on ServiceNow Otto for Creator.
    -   Autonomous Engineer is dependent on Build Agent.

**Parent Topic:**[App development and low-code release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/build-automate-rn-landing.md)

## December 2026

Build Agent and Autonomous Engineer include error analysis for stopped work items, manual work item editing, and auto-advance plan execution.

### What's new

-   **[Auto-advance plan execution in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/enable-auto-advance.md)**

    Use the **Auto-advance** setting to advance dependent work items to the **Pending review** state without waiting for a parent work item to reach the **Completed** state. When auto-advance is enabled, Autonomous Engineer processes all work items in a plan continuously, so you can review the full set of completed work at one time rather than approving each dependency level individually.

-   **[Error analysis for stopped work items in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ae-resiliency.md)**

    Review what went wrong when a work item stops. Autonomous Engineer displays a chat card that summarizes the error and suggests a next action.

-   **[Accept all Autonomous Engineer work items in review as a group](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/manage-autonomous-engineer-work-items.md)**

    Complete all work items in a plan group that are in review with a single button instead of completing each one separately. If a work item can't be completed because a prerequisite is incomplete, the button reports that item and completes the rest.

-   **[Cancel plans and work items in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/manage-autonomous-engineer-work-items.md)**

    Cancel a plan or work item that you no longer need without waiting for it to finish by selecting **Cancel** on an active plan or work item. When you cancel a plan, Autonomous Engineer also cancels the active work items in the plan. When you cancel a work item, the confirmation lists the dependent work items that are also cancelled.

    **Note:** You can't undo a cancellation.

-   **[Accessibility skill in Build Agent and Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ba-accessibility-skill.md)**

    Build user interfaces with accessibility considered from the start. Build Agent and Autonomous Engineer support an accessibility skill that guides them to apply accessibility practices, such as keyboard operation, screen reader labels, visible focus, and layouts that adapt to narrow screens, when they create or change user interface code. The skill is enabled by default.

-   **[Domain-aware metadata search in Build Agent and Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ba-domain-separation.md)**

    Query metadata search tables by domain. On an instance that uses domain separation, Build Agent and Autonomous Engineer return only the records that the domain of the current user can see.

-   **[Submit draft work items from Needs Attention in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/manage-autonomous-engineer-work-items.md)**

    Find draft work items in the **Needs Attention** section and submit them for execution by selecting the **Submit for Execution** button.

-   **[Multiple sources for planning in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/use-autonomous-engineer.md)**

    Provide more than one source for a plan, such as a product requirements document \(PRD\) and a backlog.


### What's changed

-   ****

    Starting with the December 2026 release, many AI assets \(generative AI skills, AI agents, agentic workflows, and AI specialists\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents, agentic workflows, or AI specialists, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md).

    **Note:** Unlike Build Agent Premium, Build Agent \(Trial\) is enabled by default.

-   **[Enhanced context management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ba-chat-panel.md)**

    Your Autonomous Engineer and Build Agent chats handle context in the following ways:

    -   Continue long chats in Build Agent and Autonomous Engineer. The agents compact and summarize a chat when it reaches a threshold of the context window that the model supports.
    -   Sub-agent runs no longer stall when the context window runs low.
    -   Attached files stay available, as Build Agent and Autonomous Engineer keep your attachments across follow-up messages and page reloads.
    -   Chats persist when you refresh the page.
    -   Planning interview questions appear in your chat history.
-   **[Build and install improvements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/build-agent-workflow.md)**

    The following improvements apply to how Build Agent and Autonomous Engineer build apps:

    -   Build and install an app on your instance on the first attempt. Previously, the first build and install of some apps failed.
    -   App setup no longer requires access to npmjs.org, which makes it easier to get started in restricted or proxy-controlled networks.
    -   Get UIs and UXs faster, as Build Agent starts from template scaffolding when it builds a UI.
-   **[Smoother approvals and tool use](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/build-agent-tools.md)**
    -   Approve or deny each tool call when Build Agent or Autonomous Engineer run several tool calls in a single turn. Previously, you could approve or deny only the last tool call in the chain, and the turn did not complete.
    -   Use the web fetch tool with improved performance and reliability.
    -   Inspect HTML DOM components with the UI diagnosis tool.
-   **[Test Agent improvements in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ae-test-what-you-built.md)**

    The following improvements apply to Automated Test Framework \(ATF\) tests in Autonomous Engineer and Build Agent:

    -   Track activity from Test Agent in the **Work item log** tab while Autonomous Engineer runs ATF tests.
    -   Read ATF test failure messages in the **Work item log** tab and Work item detail page as formatted text instead of one long block of text.
    -   Verify that your work items pass their tests before you complete them. All ATF tests for a work item must be passing to be completed.
    -   Use ATF tests in Autonomous Engineer with improvements to performance, test reporting, and test failure scenarios.
-   **[Planning improvements in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/use-autonomous-engineer.md)**

    Autonomous Engineer has improved performance and quality of plan generation.

-   **[Retrying state for work items in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ba-spec-mode-work-item-states.md)**

    When a work item fails, Autonomous Engineer retries it automatically three times and displays the **Retrying** state instead of **Stopped**.

-   **[Investigate stopped work items in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ba-spec-mode-work-item-states.md)**

    Investigate a stopped work item without changing its state. When you select **Answer in chat** on a work item in the **Stopped** state, Autonomous Engineer reports the error in the chat and no longer reopens the work item. The work item stays stopped until you decide how to proceed.

-   **[Longer Autonomous Engineer work item descriptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/manage-autonomous-engineer-work-items.md)**

    Add more detail to the **Description** field of a work item. The field limit has increased from 4,000 characters to 40,000 characters.

-   **[Prompt limit warning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ba-properties-installed-with.md)**

    Track remaining prompts in Build Agent \(Trial\) with the warning that appears as you approach the prompt limit, showing how many prompts remain.

-   **[Build Agent governance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/build-agent-governance.md)**

    Update system properties in the global scope that belong to a different package.

-   **[Set more AI agent properties in ServiceNow Fluent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ba-properties-installed-with.md)**

    Set the strategy, proficiency, and research properties for AI agents, and the strategy and base plan properties for agentic workflows, in ServiceNow Fluent. This change applies to Autonomous Engineer and Build Agent.

-   **[Role suggestions when creating a skill in Build Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-custom-ai-agent.md)**

    When you ask Build Agent to create a ServiceNow Otto skill, it displays role suggestions based on the type of skill, such as the itil role for an incident skill. Suggestions depend on the skill, so they don't appear for every skill.

-   **[Plans view improvements in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ae-plan-dashboard.md)**

    The following improvements apply to the **Plans** view:

    -   Search for plans by plan number on the **Plans** dashboard.
    -   The **Plans** view no longer displays the plan progress bar.
-   **[Checkpoints in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/use-autonomous-engineer.md)**

    Checkpoint features no longer appear when you use Autonomous Engineer.


## November 2026

Build Agent and Autonomous Engineer add support for new AI models.

### What's new

-   **[Opus 5.5 model support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ba-models-versions.md)**

    Starting with Brazil Patch 3, you can use the Anthropic Claude Opus 5.5 model with Build Agent and Autonomous Engineer.

-   **[New model support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ba-models-versions.md)**

    Starting with Brazil Patch 2, you can use OpenAI GPT 6.1 Sol and Google Gemini 3.8 Flash models with Build Agent and Autonomous Engineer.

-   **[Reusable test support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/build-agent-testing.md)**

    You can define reusable tests for the Automated Test Framework \(ATF\) in ServiceNow Fluent and call them from other tests to avoid redundant test steps.


## October 2026

The October 2026 release of Build Agent and Autonomous Engineer includes Git integration, new model support, and more.

### What's new

-   **[New model support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ba-models-versions.md)**

    Build Agent and Autonomous Engineer support the Google Gemini 3.7 Flash model in the October 2026 release.

-   **[Additional metadata support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/build-agent-supported-metadata.md)**

    The following metadata are now supported in Build Agent and Autonomous Engineer:

    -   Assessments
    -   Database views
    -   Sys wizard answers
-   **[Support for SPP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/build-agent-limitations.md)**

    Build Agent and Autonomous Engineer now support regulated markets through the ServiceNow Protected Platform for Australia, the EU, and Singapore, a cloud offering that stores and processes all customer data in-country on Microsoft Azure infrastructure.

-   **[Automatic retry for stopped work items](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ae-resiliency.md)**

    Reduce manual intervention during plan execution by automatically retrying work items that stop due to transient failures. Autonomous Engineer retries a stopped work item up to three times before requiring that you take action, resolving intermittent failures without interrupting the execution flow.

-   **[Expanded support for Playbooks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ba-playbooks.md)**

    Build Agent and Autonomous Engineer now include the following updates to Playbook support:

    -   Public playbooks
    -   Variants
    -   Go back to activity definition
    -   Golden path configuration
    -   Using Automation plan pills
    -   Image attachment support for Image to playbook generation
    -   Configure golden path settings and define the ideal path through decision nodes

### What's changed

-   **Autonomous Engineer Test Agent settings enabled by default**

    The Test Agent settings for Autonomous Engineer are enabled by default.

-   **Larger input box for extended prompts**

    The input field for Build Agent and Autonomous Engineer prompts and instructions now expands to accommodate longer text entries.


## Brazil Early Availability

Build Agent includes enhancements in the September 2026 release, such as Autonomous Engineer for spec-driven full-stack development, expanded Automated Test Framework capabilities, and MCP support.

### What's new

-   **[Generate implementations from specifications with Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/autonomous-engineer.md)**

    Use Autonomous Engineer, powered by Build Agent, to generate a complete implementation plan from your requirements.

    1.  Provide requirements as a prompt or a file upload.
    2.  Autonomous Engineer prompts you with questions to clarify ambiguous requirements, queries your instance to identify existing artifacts. For example, it might ask questions about tables, roles, and catalog items, and generates a plan with work items. Work items include acceptance criteria and test criteria in an Agile user story format.
    3.  After you approve the plan, Autonomous Engineer generates a background agent for each work item. It then builds all work items in parallel in the background, generates and runs ATF tests, and attempts to resolve test failures.
    4.  Items that require human intervention appear in the dashboard and in the chat panel.
    5.  When the plan is complete, an update set is generated for deployment to your UAT or production environment.
    Autonomous Engineer uses agent packs to give background agents product-specific domain knowledge during execution. The Custom app development agent pack is available in this release, which gives Autonomous Engineer awareness of platform tables, roles, and configuration patterns specific to custom app development.

-   **[Automatic test generation from plans](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/build-agent-testing.md)**

    When you use Autonomous Engineer to plan an application, Test Agent automatically generates Automated Test Framework tests for each work item and acceptance criteria that can be validated through automated testing. Generated tests are executed immediately, and Test Agent identifies and resolves any failures.

-   **[New model support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ba-models-versions.md)**

    Build Agent and Autonomous Engineer now support the following models:

    -   Azure OpenAI GPT 5.6 Sol
    -   Anthropic Claude Opus 5
-   **[Test suite authoring and execution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/build-agent-testing.md)**

    Create and run ATF test suites from Build Agent and Autonomous Engineer. Group multiple tests under a single suite and execute the suite to run regression testing without selecting individual tests. Execution status and any errors are reported in the chat panel.

-   **[ATF list step support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/build-agent-testing.md)**

    Test Agent can now generate ATF tests that use list and related list test steps, including validate related list visibility and apply filter to list. List step support extends test coverage beyond form-based interactions to include the full list view experience on the ServiceNow AI Platform.

-   **[Support for Box MCP server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/accelerate-design-to-development-with-figma-mcp-server.md)**

    Build Agent now supports integrations with Box MCP server.

-   **[Domain separation for ServiceNow Fluent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ba-domain-separation.md)**

    ServiceNow Fluent, which Build Agent uses to create apps, now supports domain separation on records and APIs. You can set the **sys\_domain** field and use **sys\_override** fields when working with records in domain-separated environments, so ServiceNow Fluent operates correctly across domains in your instance.

-   **[Additional metadata support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/build-agent-supported-metadata.md)**

    The following metadata are now supported in Build Agent and Autonomous Engineer:

    -   Service Catalog dependent question support
    -   Transition condition
    -   UI style
-   **[Right-click to configure ServiceNow AI Platform metadata](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/access-build-agent.md)**

    When you right-click a record or artifact and select **Configure**, the metadata editor now opens in ServiceNow Studio.

-   **[Build Agent \(Trial\) automatically installed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/exploring-build-agent.md)**

    Build Agent \(Trial\) is available by default on all instances, without requiring installation.

-   **[Automatic upgrades for Build Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/install-build-agent.md)**

    Build Agent now supports automatic upgrades through the ServiceNow Store. Instances running Australia Patch 5 and later releases or Zurich Patch 12 and later releases that have Build Agent installed receive automatic upgrades when a new version is published.

-   **[Playbook support updates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ba-update-sets.md)**

    Build Agent includes the following updates to Playbook support:

    -   Build Agent now consolidates all records related to a playbook into a single XML update set file.
    -   Build Agent can now generate runtime permissions at the playbook level and at the stage level.
    -   Build Agent can now generate and configure the Set Playbook Outputs activity for nested playbooks.
    -   Build Agent can now configure agentic fields on form-based and record-based activities when the AI Agent plugin is active.
    -   Build Agent can now generate on-demand playbook launcher configurations.
    -   Build Agent can now define optional activities in a playbook.

### What's changed

-   **[Build Agent in ServiceNow Studio UI updates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/access-build-agent.md)**

    Several changes have been made to how you access Build Agent in ServiceNow Studio:

    -   The central chat area on the ServiceNow Studio home page is the starting point for new Build Agent conversations.
    -   To open an existing conversation, select the Conversations icon \[Omitted image "ba-sns-otto-nav-icon.png"\] Alt text: in the Navigator panel.
    -   The Build Agent panel now opens on the Navigator panel of ServiceNow Studio.

