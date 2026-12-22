---
title: Build Agent and Autonomous Engineer release notes
description: The ServiceNow Build Agent and Autonomous Engineer applications enable developers to create, edit, and deploy full-stack applications and metadata through a conversational interface. See the following sections for release notes by version.Build Agent and Autonomous Engineer include error analysis for stopped work items, manual work item editing, and auto-advance plan execution.Build Agent and Autonomous Engineer add support for new AI models.The October 2026 release of Build Agent includes support for Autonomous Engineer, Git integration, new model support, and more.The ServiceNow Build Agent application enables developers to create, edit, and deploy full-stack applications and metadata through a conversational interface. Build Agent was enhanced and updated in the Australia release, and its Now Assist features have been rebranded to ServiceNow Otto.The ServiceNow Build Agent application enables developers to create, edit, and deploy full-stack applications and metadata through a conversational interface. Build Agent was enhanced and updated in the Australia release, and its Now Assist features have been rebranded to ServiceNow Otto.The ServiceNow Build Agent application enables developers to create, edit, and deploy full-stack applications and metadata through a conversational interface. Build Agent was enhanced and updated in the Australia release, and its Now Assist features have been rebranded to ServiceNow Otto.The ServiceNow Build Agent application enables developers to create, edit, and deploy full-stack applications and metadata through a conversational interface. Build Agent was enhanced and updated in the Australia release, and its Now Assist features have been rebranded to ServiceNow Otto.The ServiceNow Build Agent application enables developers to create, edit, and deploy full-stack applications and metadata through a conversational interface. Build Agent was enhanced and updated in the Australia release, and its Now Assist features have been rebranded to ServiceNow Otto.The ServiceNow Build Agent application enables developers to create, edit, and deploy full-stack applications and metadata through a conversational interface. Build Agent was enhanced and updated in the Australia release, and its Now Assist features have been rebranded to ServiceNow Otto.The ServiceNow Build Agent application enables developers to create, edit, and deploy full-stack applications and metadata through a conversational interface. Build Agent was enhanced and updated in the Australia release, and its Now Assist features have been rebranded to ServiceNow Otto.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/release-notes/build-agent-rn.html
release: australia
topic_type: topic
last_updated: "2026-12-07"
reading_time_minutes: 22
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, Build Agent, Autonomous Engineer, work items, implementation plan, Test Agent, ATF, ServiceNow Otto, AI Agents, generative AI, agentic AI, ServiceNow Otto, AI Agents, generative AI, agentic AI, ServiceNow Otto, AI Agents, generative AI, agentic AI, ServiceNow Otto, AI Agents, generative AI, agentic AI, ServiceNow Otto, AI Agents, generative AI, agentic AI, ServiceNow Otto, AI Agents, generative AI, agentic AI, ServiceNow Otto, AI Agents, generative AI, agentic AI]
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

See [Build Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent.md) and [Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/autonomous-engineer.md) for more information.

## Activation and other requirements

-   **Activation information**

    Build Agent is a ServiceNow AI Platform feature that is active by default. You must install Autonomous Engineer. In AI Admin Hub, you must also turn on the Build Agent Premium, Build Agent Preprocessor skills, and the Autonomous Engineer skills.

    **Note:** Build Agent is dependent on ServiceNow Otto for Creator. For more information, see [ServiceNow Otto for Creator release notes](). Autonomous Engineer is dependent on Build Agent.

    On some instances, Build Agent system properties, including `sn_build_agent.foundry_base_url`, are not updated. As a result, Build Agent might not load the correct models from the model registry, and Autonomous Engineer might not work as expected. If you experience these issues, update to the latest version of Build Agent.

-   **Additional requirements**
    -   Build Agent is dependent on ServiceNow Otto for Creator.
    -   Autonomous Engineer is dependent on Build Agent.

**Parent Topic:**[App development and low-code release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/build-automate-rn-landing.md)

## December 2026

Build Agent and Autonomous Engineer include error analysis for stopped work items, manual work item editing, and auto-advance plan execution.

### What's new

-   **[Auto-advance plan execution in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/enable-auto-advance.md)**

    Use the **Auto-advance** setting to advance dependent work items to the **Pending review** state without waiting for a parent work item to reach the **Completed** state. When auto-advance is enabled, Autonomous Engineer processes all work items in a plan continuously, so you can review the full set of completed work at one time rather than approving each dependency level individually.

-   **[Error analysis for stopped work items in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ae-resiliency.md)**

    Review what went wrong when a work item stops. Autonomous Engineer displays a chat card that summarizes the error and suggests a next action.

-   **[Accept all Autonomous Engineer work items in review as a group](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/manage-autonomous-engineer-work-items.md)**

    Complete all work items in a plan group that are in review with a single button instead of completing each one separately. If a work item can't be completed because a prerequisite is incomplete, the button reports that item and completes the rest.

-   **[Cancel plans and work items in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/manage-autonomous-engineer-work-items.md)**

    Cancel a plan or work item that you no longer need without waiting for it to finish by selecting **Cancel** on an active plan or work item. When you cancel a plan, Autonomous Engineer also cancels the active work items in the plan. When you cancel a work item, the confirmation lists the dependent work items that are also cancelled.

    **Note:** You can't undo a cancellation.

-   **[Accessibility skill in Build Agent and Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-accessibility-skill.md)**

    Build user interfaces with accessibility considered from the start. Build Agent and Autonomous Engineer support an accessibility skill that guides them to apply accessibility practices, such as keyboard operation, screen reader labels, visible focus, and layouts that adapt to narrow screens, when they create or change user interface code. The skill is enabled by default.

-   **[Domain-aware metadata search in Build Agent and Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-domain-separation.md)**

    Query metadata search tables by domain. On an instance that uses domain separation, Build Agent and Autonomous Engineer return only the records that the domain of the current user can see.

-   **[Submit draft work items from Needs Attention in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/manage-autonomous-engineer-work-items.md)**

    Find draft work items in the **Needs Attention** section and submit them for execution by selecting the **Submit for Execution** button.

-   **[Multiple sources for planning in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/use-autonomous-engineer.md)**

    Provide more than one source for a plan, such as a product requirements document \(PRD\) and a backlog.


### What's changed

-   ****

    Starting with the December 2026 release, many AI assets \(generative AI skills, AI agents, agentic workflows, and AI specialists\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents, agentic workflows, or AI specialists, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/aias-landing.md).

    **Note:** Unlike Build Agent Premium, Build Agent \(Trial\) is enabled by default.

-   **[Enhanced context management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-chat-panel.md)**

    Your Autonomous Engineer and Build Agent chats handle context in the following ways:

    -   Continue long chats in Build Agent and Autonomous Engineer. The agents compact and summarize a chat when it reaches a threshold of the context window that the model supports.
    -   Sub-agent runs no longer stall when the context window runs low.
    -   Attached files stay available, as Build Agent and Autonomous Engineer keep your attachments across follow-up messages and page reloads.
    -   Chats persist when you refresh the page.
    -   Planning interview questions appear in your chat history.
-   **[Build and install improvements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-workflow.md)**

    The following improvements apply to how Build Agent and Autonomous Engineer build apps:

    -   Build and install an app on your instance on the first attempt. Previously, the first build and install of some apps failed.
    -   App setup no longer requires access to npmjs.org, which makes it easier to get started in restricted or proxy-controlled networks.
    -   Get UIs and UXs faster, as Build Agent starts from template scaffolding when it builds a UI.
-   **[Smoother approvals and tool use](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-tools.md)**
    -   Approve or deny each tool call when Build Agent or Autonomous Engineer run several tool calls in a single turn. Previously, you could approve or deny only the last tool call in the chain, and the turn did not complete.
    -   Use the web fetch tool with improved performance and reliability.
    -   Inspect HTML DOM components with the UI diagnosis tool.
-   **[Test Agent improvements in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ae-test-what-you-built.md)**

    The following improvements apply to Automated Test Framework \(ATF\) tests in Autonomous Engineer and Build Agent:

    -   Track activity from Test Agent in the **Work item log** tab while Autonomous Engineer runs ATF tests.
    -   Read ATF test failure messages in the **Work item log** tab and Work item detail page as formatted text instead of one long block of text.
    -   Verify that your work items pass their tests before you complete them. All ATF tests for a work item must be passing to be completed.
    -   Use ATF tests in Autonomous Engineer with improvements to performance, test reporting, and test failure scenarios.
-   **[Planning improvements in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/use-autonomous-engineer.md)**

    Autonomous Engineer has improved performance and quality of plan generation.

-   **[Retrying state for work items in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-spec-mode-work-item-states.md)**

    When a work item fails, Autonomous Engineer retries it automatically three times and displays the **Retrying** state instead of **Stopped**.

-   **[Investigate stopped work items in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-spec-mode-work-item-states.md)**

    Investigate a stopped work item without changing its state. When you select **Answer in chat** on a work item in the **Stopped** state, Autonomous Engineer reports the error in the chat and no longer reopens the work item. The work item stays stopped until you decide how to proceed.

-   **[Longer Autonomous Engineer work item descriptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/manage-autonomous-engineer-work-items.md)**

    Add more detail to the **Description** field of a work item. The field limit has increased from 4,000 characters to 40,000 characters.

-   **[Prompt limit warning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-properties-installed-with.md)**

    Track remaining prompts in Build Agent \(Trial\) with the warning that appears as you approach the prompt limit, showing how many prompts remain.

-   **[Build Agent governance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-governance.md)**

    Update system properties in the global scope that belong to a different package.

-   **[Set more AI agent properties in ServiceNow Fluent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-properties-installed-with.md)**

    Set the strategy, proficiency, and research properties for AI agents, and the strategy and base plan properties for agentic workflows, in ServiceNow Fluent. This change applies to Autonomous Engineer and Build Agent.

-   **[Role suggestions when creating a skill in Build Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/create-custom-ai-agent.md)**

    When you ask Build Agent to create a ServiceNow Otto skill, it displays role suggestions based on the type of skill, such as the itil role for an incident skill. Suggestions depend on the skill, so they don't appear for every skill.

-   **[Plans view improvements in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ae-plan-dashboard.md)**

    The following improvements apply to the **Plans** view:

    -   Search for plans by plan number on the **Plans** dashboard.
    -   The **Plans** view no longer displays the plan progress bar.
-   **[Checkpoints in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/use-autonomous-engineer.md)**

    Checkpoint features no longer appear when you use Autonomous Engineer.


## November 2026

Build Agent and Autonomous Engineer add support for new AI models.

### What's new

-   **[Opus 5.5 model support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-models-versions.md)**

    Starting with Australia Patch 9, you can use the Anthropic Claude Opus 5.5 model with Build Agent and Autonomous Engineer.

-   **[New model support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-models-versions.md)**

    Starting with Australia Patch 8, you can use OpenAI GPT 6.1 Sol and Google Gemini 3.8 Flash models with Build Agent and Autonomous Engineer.

-   **[Reusable test support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-testing.md)**

    You can define reusable tests for the Automated Test Framework \(ATF\) in ServiceNow Fluent and call them from other tests to avoid redundant test steps.


## October 2026

The October 2026 release of Build Agent includes support for Autonomous Engineer, Git integration, new model support, and more.

### What's new

-   **[Generate implementations from specifications with Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/autonomous-engineer.md)**

    Use Autonomous Engineer, powered by Build Agent, to generate a complete implementation plan from your requirements.

    1.  Provide requirements as a prompt or a file upload.
    2.  Autonomous Engineer prompts you with questions to clarify ambiguous requirements, queries your instance to identify existing artifacts. For example, it might ask questions about tables, roles, and catalog items, and generates a plan with work items. Work items include acceptance criteria and test criteria in an Agile user story format.
    3.  After you approve the plan, Autonomous Engineer generates a background agent for each work item. It then builds all work items in parallel in the background, generates and runs ATF tests, and attempts to resolve test failures.
    4.  Items that require human intervention appear in the dashboard and in the chat panel.
    5.  When the plan is complete, an update set is generated for deployment to your UAT or production environment.
    Autonomous Engineer uses agent packs to give background agents product-specific domain knowledge during execution. The Custom app development agent pack is available in this release, which gives Autonomous Engineer awareness of platform tables, roles, and configuration patterns specific to custom app development.

-   **[New model support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-models-versions.md)**

    Build Agent and Autonomous Engineer support the Google Gemini 3.7 Flash model in the October 2026 release.

-   **[Additional metadata support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-supported-metadata.md)**

    The following metadata are now supported in Build Agent and Autonomous Engineer:

    -   Assessments
    -   Database views
    -   Sys wizard answers
-   **[Support for SPP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-limitations.md)**

    Build Agent and Autonomous Engineer now support regulated markets through the ServiceNow Protected Platform for Australia, the EU, and Singapore, a cloud offering that stores and processes all customer data in-country on Microsoft Azure infrastructure.

-   **[Expanded support for Playbooks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-playbooks.md)**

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


## September 2026

The ServiceNow® Build Agent application enables developers to create, edit, and deploy full-stack applications and metadata through a conversational interface. Build Agent was enhanced and updated in the Australia release, and its Now Assist features have been rebranded to ServiceNow Otto®.

### What's new

-   **[Playbook support updates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-update-sets.md)**

    Build Agent includes the following updates to Playbook support:

    -   Build Agent now consolidates all records related to a playbook into a single XML update set file.
    -   Build Agent can now generate runtime permissions at the playbook level and at the stage level.
    -   Build Agent can now generate and configure the Set Playbook Outputs activity for nested playbooks.
    -   Build Agent can now configure agentic fields on form-based and record-based activities when the AI Agent plugin is active.
    -   Build Agent can now generate on-demand playbook launcher configurations.
    -   Build Agent can now define optional activities in a playbook.
-   **[New model support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-models-versions.md)**

    Build Agent now supports the following models:

    -   Azure OpenAI GPT 5.6 Sol
    -   Anthropic Claude Opus 5
-   **[Test suite authoring and execution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-testing.md)**

    Create and run ATF test suites from Build Agent. Group multiple tests under a single suite and execute the suite to run regression testing without selecting individual tests. Execution status and any errors are reported in the chat panel.

-   **[ATF list step support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-testing.md)**

    Test Agent can now generate ATF tests that use list and related list test steps, including validate related list visibility and apply filter to list. List step support extends test coverage beyond form-based interactions to include the full list view experience on the ServiceNow AI Platform.

-   **[Support for Box MCP server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/accelerate-design-to-development-with-figma-mcp-server.md)**

    Build Agent now supports integrations with Box MCP server.

-   **[Domain separation for ServiceNow Fluent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-domain-separation.md)**

    ServiceNow Fluent, which Build Agent uses to create apps, now supports domain separation on records and APIs. You can set the **sys\_domain** field and use **sys\_override** fields when working with records in domain-separated environments, so ServiceNow Fluent operates correctly across domains in your instance.

-   **[Additional metadata support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-supported-metadata.md)**

    The following metadata are now supported in Build Agent:

    -   Service Catalog dependent question support
    -   Transition condition
    -   UI style
-   **[Right-click to configure ServiceNow AI Platform metadata](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/access-build-agent.md)**

    When you right-click a record or artifact and select **Configure**, the metadata editor now opens in ServiceNow Studio.

-   **[Automatic upgrades for Build Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/install-build-agent.md)**

    Build Agent now supports automatic upgrades through the ServiceNow Store. Instances running Australia Patch 5 and later releases or Zurich Patch 12 and later releases that have Build Agent installed receive automatic upgrades when a new version is published.


-   **[Automatic test maintenance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-testing.md)**

    Test Agent in Build Agent automatically updates or removes Automated Test Framework tests that are outdated as your application changes, keeping the test suite aligned with the current state of your code. UI tests don't run automatically during updates, because they can take additional time and interrupt the development flow. To automatically keep tests synced, you must enable the new **Sync ATF tests with app** setting in Build Agent.

-   **[UI testing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-testing.md)**

    Generate comprehensive UI tests for applications you build with Build Agent. UI testing extends the existing functional test capability to cover browser-level interactions, such as multi-step page navigation flows. To run UI tests automatically on update, you must enable the **Run UI ATF tests** setting in Test Agent.

    **Note:** You can also prompt Build Agent to generate UI tests.

-   **[Get prompted to test](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-testing.md)**

    After each development action, Build Agent can prompt you to generate ATF tests for what you just built. Accept or decline the prompt at each step to keep test coverage in sync with your development work.

    **Note:** You must enable getting prompted to test in the Build Agent settings.

-   **[SDK test execution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-testing.md)**

    Execute ATF tests from the ServiceNow SDK. Test execution and troubleshooting were previously available only in ServiceNow Studio and the ServiceNow IDE.

-   **[Updated model support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-models-versions.md)**

    The following new models are supported for Build Agent:

    -   Gemini 3.5 is now the default model for Google
    -   GPT 5.5 is now the default model for Azure OpenAI
    -   Opus 4.8
-   **[Change model version in chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-models-versions.md)**

    Change the AI model versions in Build Agent without navigating out to the table on the ServiceNow AI Platform.

-   **[Define custom skills and rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-configure-custom-skills-rules.md)**

    Create custom skills and rules to control how Build Agent behaves during a session.

    -   Custom rules are injected into the system prompt on every run, so Build Agent behaves consistently at the scope you choose.
    -   Custom skills provide internal guidelines for specific tasks. You can apply skills and rules at the instance level, application level, or user level.
-   **[Background script execution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-tools.md)**

    Run server-side scripts as part of app-building flows in Build Agent using the new run script and rollback script tools. Before a script runs, an approval prompt shows the generated script, its stated intent, and the target application scope so you can review the operation before approving.

-   **[Conversation handoff to Build Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/access-build-agent.md)**

    Build applications by receiving context from ServiceNow Otto \(formerly Now Assist\) conversations and continuing work in Build Agent without repeating yourself. The full conversation transcript is attached to the session so you can reference details beyond the summary. Conversation handoff is available only in ServiceNow Studio.

-   **[Use Build Agent in a sandbox](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/access-build-agent.md)**

    Use Build Agent in Developer Sandboxes to isolate development and provide admin access to developers in a protected environment.

-   **[View MCP tools per server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/accelerate-design-to-development-with-figma-mcp-server.md)**

    View the list of tools available on each connected MCP server in the Build Agent settings panel.

-   **[Knowledge base access metadata support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-supported-metadata.md)**

    Work with the knowledge base access metadata type in Build Agent.


### What's changed

-   **[Build Agent in ServiceNow Studio UI updates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/access-build-agent.md)**

    Several changes have been made to how you access Build Agent in ServiceNow Studio:

    -   The central chat area on the ServiceNow Studio home page is the starting point for new Build Agent conversations.
    -   To open an existing conversation, select the Conversations icon \[Omitted image "ba-sns-otto-nav-icon.png"\] Alt text: in the Navigator panel.
    -   The Build Agent panel now opens on the Navigator panel of ServiceNow Studio.

## August 2026

The ServiceNow® Build Agent application enables developers to create, edit, and deploy full-stack applications and metadata through a conversational interface. Build Agent was enhanced and updated in the Australia release, and its Now Assist features have been rebranded to ServiceNow Otto®.

### What's changed

-   **[Organized settings with tabs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-configure-settings.md)**

    Find Build Agent easier now that the Settings panel has tabs: **General**, **Skills**, **Rules**, and **MCP**.


-   **[ServiceNow Otto rebrand](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/exploring-build-agent.md)**

    ServiceNow Otto is the new AI experience brand. This change is reflected in the name of ServiceNow products, including Build Agent. Your product entitlements remain unchanged. Check your entitlements to determine your access to specific features.

-   **[Licensing change for in-app agents and skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-about-creating-in-app-agents.md)**

    Only users with Build Agent - Prime can create agents and skills.


## July 2026

The ServiceNow® Build Agent application enables developers to create, edit, and deploy full-stack applications and metadata through a conversational interface. Build Agent was enhanced and updated in the Australia release, and its Now Assist features have been rebranded to ServiceNow Otto®.

### What's new

-   **[Web search tool](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-tools.md)**

    Access public web content from Build Agent using two new search tools. Use the web search tool to find information on the public web, and use the web fetch tool to retrieve content from a URL that you supply.

-   **[Consolidated update sets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-update-sets.md)**

    Track changes generated by Build Agent and manual edits in update sets for checkpointing and rollback. Update sets can be merged into a single update set before deployment. All changes to your application are captured in the same scope, making it easier to review what was modified and merge updates to other environments.

-   **[Expanded metadata support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-supported-metadata.md)**

    Work with more metadata types in Build Agent, which now supports connection and credential alias, data lookup, playbooks, rest message/HTTP method, and user criteria.


### What's changed

-   **[Enhanced semantic metadata search tool](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-tools.md)**

    An updated semantic metadata search tool improves performance replaces the previous semantic search tool.


## June 2026

The ServiceNow® Build Agent application enables developers to create, edit, and deploy full-stack applications and metadata through a conversational interface. Build Agent was enhanced and updated in the Australia release, and its Now Assist features have been rebranded to ServiceNow Otto®.

### What's new

-   **[MCP server support in ServiceNow Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-connct-mcp-server.md)**

    Connect Build Agent to external MCP servers in ServiceNow Studio. Previously, MCP server connectivity was only available in the ServiceNow IDE.

-   **[Additional MCP server integrations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/accelerate-design-to-development-with-figma-mcp-server.md)**

    Integrate Build Agent with newly supported MCP servers.

-   **[Access update sets from Build Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-update-sets.md)**

    View update sets created by Build Agent from within the chat panel in ServiceNow Studio. Each checkpoint includes a button that opens the relevant update set in a new tab.

-   **[UI validation tool in ServiceNow Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-tools.md)**

    Validate user interface output during app creation with the UI validation tool in Build Agent, available in ServiceNow Studio.

-   **[Search retrieval tool support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-about-creating-in-app-agents.md)**

    Use the Search retrieval tool to enable agents to fetch and present relevant information from configured data sources in response to user queries. Agents can retrieve knowledge articles, catalog items, and other indexed content directly within the agentic workflow, reducing the need for users to navigate to separate search interfaces.

-   **[Support for more file types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-supported-file-types.md)**

    Upload more types of files to Build Agent to describe what you want to build, including images, documents, and text and code files.


### What's changed

-   **[New button prompt to add AI to an app](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/create-a-new-application-using-build-agent.md)**

    A new **Add AI** button when you first open the Build Agent chat panel starts a guided conversation to help you define and generate a skill or agent.

    **Note:** You must have a ServiceNow Otto for Creator license for the new button to appear.

-   **[Open Build Agent from ServiceNow Studio banner](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/access-build-agent.md)**

    A new icon in the ServiceNow Studio application banner provides another way to access Build Agent.


-   **[Improved checkpoint and update set management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-conversational-change-log.md)**

    Build Agent handles checkpoints and update sets differently in the following ways:

    -   Checkpoint 0 no longer creates an update set.
    -   Checkpoint 1 is the base update set for all subsequent changes.
    -   Update sets use human-readable naming.

## Australia General Availability

The ServiceNow® Build Agent application enables developers to create, edit, and deploy full-stack applications and metadata through a conversational interface. Build Agent was enhanced and updated in the Australia release, and its Now Assist features have been rebranded to ServiceNow Otto®.

### What's new

-   **[Expanded metadata support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-supported-metadata.md)**

    Work with more metadata types in Build Agent, which now supports assignment rules, forms, and data policies.


-   **[Create agentic workflows, agents, and skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/create-custom-ai-agent.md)**

    Turn business requirements into fully configured agents, skills, and agentic workflows for your custom applications. Build Agent inspects the existing tables, roles, business rules, and metadata in your app to create tailored in-app agents and tools.

-   **[Test Agent for Build Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-testing.md)**

    Use Test Agent to execute Automated Test Framework \(ATF\) tests right from the Build Agent chat panel for test artifacts created in the same session. When tests fail, the generated tests and test results are saved in the standard ATF record tables and can be scheduled for continued regression testing for the app. If Test Agent modifies tests during troubleshooting, those changes are automatically saved to the test records.

-   **[UI validation tool](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/exploring-build-agent.md)**

    Validate user interface output during Build Agent app creation in the ServiceNow IDE using the integrated UI validation. UI validation runs Playwright-based UI checks on Cloud Runner and surfaces failures with diagnostic context directly in the Build Agent panel.

-   **[Semantic search for instance artifact discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-tools.md)**

    Use semantic search in Build Agent to locate relevant instance artifacts, including tables, scripts, and business rules during build and edit tasks. Find files, applications, and knowledge on your instance based on meaning instead of exact keywords.

-   **[Additional model support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/exploring-build-agent.md)**

    Choose the provider and model that fits your organizational needs in Build Agent, which now supports Anthropic Claude Sonnet 4.6 and Azure OpenAI GPT 5.4.

-   **[Expanded metadata support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-supported-metadata.md)**

    Work with more metadata types in Build Agent, which now supports flows, Service Catalog configurations, inbound email actions, dictionary overrides, choice lists, condition builder query conditions, and enhanced Service Portal capabilities.

-   **[Contextual launch for Build Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/access-build-agent.md)**

    Include context from ServiceNow Studio tabs and component preview screens when you open Build Agent. Context helps reduce the need to manually search for and specify context in the chat panel.

-   **[MCP Client integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ba-connct-mcp-server.md)**

    Connect Build Agent to external MCP servers to bring tools and data sources directly into your build workflow. External resources participate alongside Build Agent on the ServiceNow AI Platform, which reduces the need to switch between tools and transfer data manually.


### What's changed

-   **[Generated artifact preview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/edit-an-existing-application-using-build-agent.md)**

    Preview generated tables, flows, and scripts that Build Agent creates in ServiceNow Studio so you can review and approve changes inline before saving or committing them to the application.



## April 2026

The ServiceNow® Build Agent application enables developers to create, edit, and deploy full-stack applications and metadata through a conversational interface. Build Agent was enhanced and updated in the Australia release, and its Now Assist features have been rebranded to ServiceNow Otto®.

### What's new

-   **[ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/ai-native-sku-overview.md)**

    The ServiceNow AI Platform now brings you a new AI experience with three licensing tiers available:

    -   Foundation: AI basics to deliver insights
    -   Advanced: AI to boost productivity across relevant use cases
    -   Prime: Act autonomously with all AI assets, and create your own
    Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents.

-   **[Additional metadata support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-supported-metadata.md)**

    Work with more metadata types in Build Agent, which now supports email.


### What's changed

-   **[Build Agent version parity for PDIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/exploring-build-agent.md)**

    Personal development instances \(PDIs\) are now updated to match the latest Build Agent version, delivering a consistent experience across both personal and production-track instances. Developers testing and building on PDIs have access to the same capabilities available in production environments.

-   **[Updated interaction limits](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/exploring-build-agent.md)**

    To provide developers more room to iterate, the following Build Agent limits have been increased:

    -   Build Agent \(Trial\): 100 prompts per instance per 30-day cycle
    -   PDIs: 25 prompts per instance per cycle
    **Note:** Limits are per-instance, not per-user. Only submitted prompts contribute to the limit. Plan approvals are not counted.


## Australia Early Availability

The ServiceNow® Build Agent application enables developers to create, edit, and deploy full-stack applications and metadata through a conversational interface. Build Agent was enhanced and updated in the Australia release, and its Now Assist features have been rebranded to ServiceNow Otto®.

### What's new

-   **[Build Agent in ServiceNow Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-in-servicenow-studio.md)**

    Access Build Agent in ServiceNow Studio to build apps conversationally in a consolidated development environment.

-   **[Improved LLM support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/exploring-build-agent.md)**

    Use AWS Claude Opus 4.6 and Sonnet 4.5 in Build Agent for contextual conversations.

-   **[New metadata support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/build-agent-supported-metadata.md)**

    Work with more metadata types, as Build Agent now supports the following:

    -   Email integration
    -   List controls
    -   Service Catalog items
    -   UI components
    -   UI policies
    -   UI views
    -   Workspaces

### What's changed

-   **[Support for global scope](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/exploring-build-agent.md)**

    Build apps and metadata in the global scope.


