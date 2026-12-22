---
title: AI Desktop Actions release notes
description: The ServiceNow AI Desktop Actions application enables you to automate repetitive tasks on your desktop and web. These desktop actions are executed by AI agents created in AI Agent Studio.This release adds reusable skills for adaptive desktop actions for web, controlled by a new system property. Many AI assets are also turned off by default.Adaptive desktop actions now automatically record your steps and convert them into reusable action blocks, powered by Claude Sonnet 4.6. AI-powered search instantly suggests matching actions for similar tasks, eliminating repetitive work and accelerating automation.Adaptive path AI Desktop Actions now gather stored credentials and dynamic parameters automatically, attach and track files during a task, and start faster with fewer stray browser tabs.Long-running sessions now preserve context by automatically summarizing older step history. Three new system properties are added to manage the compaction feature.A streamlined automation creation journey now enables users to request automations from Task Mining for desktop activities, generate them in Automation Center, automatically create AI agents configured with these desktop action tools, and deploy them directly from AI Agent Studio.Record on-screen task desktop actions, validate anchor positions, and generate screen contexts using AI. Provide dynamic values, such as credentials and user-specific inputs to on-screen task desktop actions by creating Desktop action parameter records.Agentic Desktop is rebranded as AI Desktop Actions, get a quick overview of the application by using the onboarding wizard, and use the ServiceNow Web Automation chrome extension for AI agent to interact with web applications.Enhanced error and informational messaging provides better guidance during desktop action testing and troubleshooting. A new Delete button enables quick screen removal from the image canvas, and a Test button in the Design tab allows direct screen testing while designing desktop actions.The Application field in the Details tab is now optional and descriptions for Excel, Word, PDF, and System Actions connectors are enhanced.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/release-notes/agentic-desktop-rn.html
release: australia
topic_type: topic
last_updated: "2026-03-12"
reading_time_minutes: 12
breadcrumb: [AI Experiences release notes, Product release notes]
---

# AI Desktop Actions release notes

The ServiceNow® AI Desktop Actions application enables you to automate repetitive tasks on your desktop and web. These desktop actions are executed by AI agents created in AI Agent Studio.

## About AI Desktop Actions

-   Automate multi-step desktop and web tasks that involve conditional logic, freeing your users to focus on work that needs a human touch.
-   Adapt to changes in application state and UI in real-time, reducing the need to maintain rigid scripts.
-   Detect errors during execution and recover by evaluating context and trying alternative approaches.
-   Let AI agents process instructions and generate execution plans autonomously or semi-autonomously, reducing manual setup for repetitive tasks.

See [AI Desktop Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/agentic-desktop-landing-page.md) for more information.

## Activation and other requirements

-   **Activation information**

    AI Desktop Actions is available with activation of any ServiceNow Otto plugin from the ServiceNow Store. For more information about the prerequisites for using AI Desktop Actions, see [Configure AI Desktop Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configure-agentic-desktop.md).

-   **Upgrade information**

    Upgrade the currently installed AI Desktop Actions Software Installers \(MSIs\) by downloading and installing the newer version of the application. Make sure to close the current execution and close the desktop app before staring the installation for upgrade. For more information, see [Download AI Desktop Actions installer for defined desktop actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/download-agentic-desktop-installer.md).

-   **Browser requirements**

    ServiceNow Otto AI agents support various browsers, including Google Chrome and Microsoft Edge. ServiceNow Otto AI agents aren't supported in Internet Explorer.

-   **Additional requirements**

    The following are required to use defined AI Desktop Actions:

    -   Operating system: Microsoft Windows 11.
    -   .NET 9.0 runtime v9.0.10 or .NET 9 Desktop Runtime v9.0.10.
    -   No extended monitors are connected.
    To use adaptive desktop actions, Web Automation Chrome browser extension is required for web and AI Desktop Actions for macOS is required for desktop and web.

    You must first install the supported ServiceNow Otto version of ServiceNow to be able to use the ServiceNow Otto AI agents. For more information, see [Install ServiceNow Otto AI Agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/install-ai-agents-plugins.md).

    You must enable Next Experience UI Framework before you can use the ServiceNow Otto panel.


**Parent Topic:**[AI Experiences release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/intelligent-experiences-rn-landing.md)

## December 2026

This release adds reusable skills for adaptive desktop actions for web, controlled by a new system property. Many AI assets are also turned off by default.

### What's new

-   **[New system property added](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/components-installed-with-agentic-desktop.md)**

    The sn\_naa.adaptive\_learning.enabled system property controls recording and replay of reusable skills for adaptive desktop actions. The default value is `false`. With the property set to `false`, steps aren't recorded or replayed.


### What's changed

-   **AI assets default OFF**

    Starting with the December 2026 release, many AI assets \(generative AI skills, AI agents, and agentic workflows\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents and agentic workflows, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/aias-landing.md).

-   **[Reuse recorded steps in adaptive desktop actions for web](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/wa-reusable-skills.md)**

    Adaptive desktop actions for web can now learn from their own successful runs and replay what they learned. Set the system property sn\_naa.adaptive\_learning.enabled to `true` to turn on this feature.

    -   When a run succeeds, the steps are recorded as reusable skills for that website.
    -   When a goal targets a website that has recorded skills, the steps the goal needs are replayed directly.

## October 2026

Adaptive desktop actions now automatically record your steps and convert them into reusable action blocks, powered by Claude Sonnet 4.6. AI-powered search instantly suggests matching actions for similar tasks, eliminating repetitive work and accelerating automation.

### What's new

-   **[Execute recorded desktop actions on macOS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/reusable-skills-adaptive-da.md)**
    -   Enable the system property to automatically record adaptive desktop actions during execution and reuse them for similar tasks.
    -   Automated recording captures your exact steps and converts them instantly into reusable skills.
    -   AI-powered search automatically suggests matching skills based on your current task.
-   **[New system property added](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/components-installed-with-agentic-desktop.md)**

    The sn\_desktop\_core.enable\_reusable\_assets system property is added to manage the reusable skills feature. The system property creates reusable skills from adaptive desktop action recordings and enables deterministic replay. The default value is false.


### What's changed

-   **[Claude Sonnet 4.6 supported](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/now-llm-model-updates.md)**
    -   Adaptive desktop actions now support version 4.6 of Claude Sonnet. It is now the default model for adaptive desktop actions.
    -   Use function keys \(F1–F12\) and combo keys \(cmd+a, alt+F4, ctrl+c\) in desktop automation without manual intervention.

## September 2026

Adaptive path AI Desktop Actions now gather stored credentials and dynamic parameters automatically, attach and track files during a task, and start faster with fewer stray browser tabs.

### What's new

-   **[Execute adaptive desktop actions on macOS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/ai_desktop_actions_adaptive.md)**

    Download the new AI Desktop Actions installer for macOS with M-series processor support \(ARM64 architecture\). The adaptive desktop actions enable AI agents to navigate applications and browsers and perform tasks on macOS systems. Both adaptive and defined desktop actions are now available with platform-specific installers.

    -   Review the AI agent's execution plan before it runs and pause execution to make manual adjustments at any time.
    -   Explicit user consent is required before the AI agent can access desktop, third-party services, and files.
    -   Monitor the live execution of adaptive desktop actions in the preview window.
    -   Refer the real-time status tracking that shows whether the AI agent is initiating, running, or paused.
    -   Take control of the execution where your input is needed.
    -   The AI agent batches consecutive actions into single execution calls where possible, minimizing round trips and reducing overall execution time.
-   **[Control resource access using policy and rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/security_policy_governance_concept.md)**

    Create policies and rules to control which resources AI agents can access.

    -   Policies: Collection of resource access rules that applies to a specific user group or set of users based on defined user criteria.
    -   Resource access rules: Specific restrictions controlling agent access to various resource types, such as files, folders, websites, and applications.
    -   Bi-directional policy-rule mapping: Link policies to rules from either the policy record or the rule record, enabling rule reuse across multiple policies.
-   **[Credential and dynamic parameter management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/credential-storage.md)**

    Reference credentials or other user-specific values by name in your instructions. The agent resolves them securely at execution time, so you never have to type them in yourself.

-   **[File upload and download](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/upload-download-file.md)**

    Upload files to web forms and track file downloads during automated browser tasks. The agent validates file safety, confirms the target field with the reasoning model, and escalates to the user when it can't proceed safely.


### What's changed

-   **[Browser startup and tab behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/na-ai-wa-access-using-nap.md)**

    Browser session now opens to an empty page instead of Google's homepage. Automation actions within the same chat window now reuse the existing browser tab instead of opening a new tab for every action. A new tab opens only when a new chat session starts or you close the current tab.

-   **[Improved security for adaptive desktop actions system properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/components-installed-with-agentic-desktop.md)**

    Adaptive desktop actions system properties now require appropriate read and write roles. This change prevents unauthorized users from viewing or modifying the configuration settings, while automation continues to work as expected.


## August 2026

Long-running sessions now preserve context by automatically summarizing older step history. Three new system properties are added to manage the compaction feature.

### What's new

-   **[Preserve context across long-running sessions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/na-ai-wa-access-using-nap.md)**

    Preserve context across long-running sessions by summarizing older step history instead of discarding it. When history exceeds the configured window, older steps are automatically summarized instead of being discarded. They preserve context about earlier actions, failed approaches, and application state.

-   **[New system properties introduced to manage compaction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/components-installed-with-agentic-desktop.md)**

    Three new system properties are included to manage the compaction feature:

    |Property|Type|Default|Purpose|
    |--------|----|-------|-------|
    |sn\_naa.web\_agent.compaction\_enabled|true \| false|true|Enables summarization of steps that exceed the history limit, rather than discarding them. When turned off, only the most recent configured number of steps are retained.|
    |sn\_naa.web\_agent.compaction\_history\_limit|Integer|15|Sets the maximum number of unsummarized steps allowed before the oldest batch is summarized. When unsummarized steps exceed this value, compaction is triggered.|
    |sn\_naa.web\_agent.summarization\_batch\_size|Integer|10|Sets the number of steps combined into a single summary. Larger batches reduce how often summarization runs, but produce less granular summaries.|


### What's changed

-   **[Renamed ServiceNow AI experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/agentic-desktop-landing-page.md)**

    ServiceNow Otto is the new AI experience brand. This change is reflected in the name of ServiceNow products, including AI Desktop Actions. Your product entitlements remain unchanged. Check your entitlements to determine your access to specific features.


## July 2026

A streamlined automation creation journey now enables users to request automations from Task Mining for desktop activities, generate them in Automation Center, automatically create AI agents configured with these desktop action tools, and deploy them directly from AI Agent Studio.

### What's new

-   **[Unified automation workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/explore-agentic-desktop.md)**

    Use the unified automation creation journey that eliminates manual intervention and saves time.

    -   Request automations from Task Mining to automate desktop activities collected by the Task Mining agent.
    -   Generate automations in Automation Center to create on-screen and background desktop actions.
    -   From Automation Center, automatically create an AI agent that uses these desktop action tools.
    -   Test and deploy the AI agent in AI Agent Studio.

## June 2026

Record on-screen task desktop actions, validate anchor positions, and generate screen contexts using AI. Provide dynamic values, such as credentials and user-specific inputs to on-screen task desktop actions by creating Desktop action parameter records.

### What's new

-   **[Record desktop actions with AI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/record-with-ai-ad.md)**

    -   Record on-screen task desktop actions using AI to automatically validate anchor positions and generate screen contexts at design time, reducing automation failures caused by fragile anchors at testing or runtime.
    -   Use a new role, sn\_desktop\_core.desktop\_action\_user that enables users to record desktop action with AI.
    -   Enable AI to analyze the recording in three stages: analyzing the recording, inserting anchors, and generating screen contexts by selecting **Record with AI \(recommended\)** in the **Create desktop action** dialog and finish recording.
    -   Identify AI-generated anchors and screen contexts that are marked with an AI badge in the properties panel. Each screen includes an editable screen context that helps AI agents understand the screen's intent at runtime.
    -   Regenerate screen context and anchor positions that don't meet your expectations by selecting **Retry** in the screen properties panel.
    -   Resolve anchor issues before activation by responding to the alert that appears when any screens have failed anchors in a desktop action recorded with AI.
    -   Reduce manual setup time by letting AI auto-fill the desktop action intent in the **Action description** field when you select the **Record with AI** option. An AI badge confirms that the description was filled by AI.
    -   Control whether **Record with AI** is the default recording option by configuring the new **sn\_desktop\_core.record\_with\_ai** property. By default, its value is set to true.
    **Important:** Record with AI requires the ServiceNow AI Lens skill to be active and you must have the sn\_desktop\_core.desktop\_action\_user role. If any of these conditions is not met, the **Record with AI** option is unavailable. You can still create desktop actions using auto-capture mode. Contact your ServiceNow administrator to enable these settings.

-   **[Configure parameters for dynamic values](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configure-parameter-record-ad.md)**

    -   Provide dynamic values, such as credentials and user-specific inputs to on-screen task desktop actions by creating Desktop action parameter records in your ServiceNow instance.
    -   Make a single stored parameter value available to all users by selecting the **Shared** field on a parameter record. When **Shared** is selected, the agent uses the one associated parameter value record, regardless of which user triggered the agent. Only a user with the sn\_aia.admin role can create the parameter value record for a shared parameter.
    -   Encrypt all associated parameter value records by selecting the **Mark As Sensitive** field on a parameter record. The agent decrypts the value at execution time. For non-sensitive parameters, the value is passed to the agent as plain text.
    -   In the AI Desktop Actions client application, enable the Set Text and Send Keys step types to use parameters by selecting the **Use parameter** property.
    -   In AI Agent Studio, when you add an on-screen task desktop action tool that contains inputs configured for parameters, the **Map parameters** section appears. You can map inputs of on-screen task desktop actions to parameter records. These parameter values aren't exposed in agent instructions. Select a parameter record for each input to define the value the AI agent uses when executing the desktop action.
    **Important:**

    The **Shared** and **Mark As Sensitive** fields can only be modified when no Desktop action parameter value records exist under the parameter record.


## Australia General Availability

Agentic Desktop is rebranded as AI Desktop Actions, get a quick overview of the application by using the onboarding wizard, and use the **ServiceNow Web Automation** chrome extension for AI agent to interact with web applications.

### What's new

-   **[Use the new application name](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/agentic-desktop-landing-page.md)**

    The product formerly referred to as Agentic Desktop has been rebranded as AI Desktop Actions. All UI labels, navigation elements, and in-product text updated to reflect the new name.

-   **[Automate dynamic steps with desktop actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/web-agents-overview.md)**
    -   Use the desktop action to automate dynamic steps that are determined by AI during execution.
    -   Install the **ServiceNow Web Automation** chrome extension for AI agent to interact with web applications.
    -   Use the default Web Automation Agent AI agent and Web Automation agentic workflow to automate repetitive tasks.
    -   See every click, keystroke, and scroll your AI agent makes in real time, with consent prompts before execution kicks off and timely warnings before your session expires.
    -   Pause a running AI agent, provide corrective input, and resume. The AI agent replans based on your instructions, keeping execution on the right track.
-   **[Use the onboarding wizard to get the app overview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/desktop-actions.md)**

    Get a quick overview of the application by using the onboarding wizard that highlights recording, refining, testing, and activating desktop actions.

    Select **Skip intro** to bypass the onboarding wizard and go to the home page. Select the **Don't show this again** option to prevent the wizard from appearing the next time you open the app. After completing the onboarding wizard, select **Get started** to start creating desktop actions.

-   **[Filter required inputs for testing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/test-activate-desktop-action-ad.md)**

    Use filtering options to filter the inputs that are required.

    -   **Show Inputs** — Filters the screens with required input fields.
    -   **Show All** — Removes the filter and displays all screens.

## April 2026

Enhanced error and informational messaging provides better guidance during desktop action testing and troubleshooting. A new Delete button enables quick screen removal from the image canvas, and a Test button in the Design tab allows direct screen testing while designing desktop actions.

### What's new

-   **[Improved error and informational messages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/test-activate-desktop-action-ad.md)**

    Improved error and informational messages for better guidance and troubleshooting during testing of desktop actions.

-   **[Delete button on image canvas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/agentic-desktop-overview.md)**

    Added a **Delete** button to the image canvas to remove a screen.

-   **[Test button for a screen in the Design tab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/agentic-desktop-overview.md)**

    Test screens directly from the design tab while designing desktop actions.


## Australia

The Application field in the Details tab is now optional and descriptions for Excel, Word, PDF, and System Actions connectors are enhanced.

### What's changed

The system now suggests a full URL instead of a partial URL. For example, `https://<instance name>.servicenow.com`.

Pagination is implemented for desktop actions on the AI Desktop Actions home page, which helps improve navigation and load times.

-   **[Optional Application name field](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/add-details-desktop-action-ad.md)**

    The Application field in the Details tab is now optional, enabling you to save and run desktop actions without entering an application name.

-   **[Improved connectors descriptions for non-UI block desktop actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/desktop-actions-designer-workspace-ad.md)**

    Descriptions for Excel, Word, PDF, and System Actions connectors are enhanced to improve accuracy and selection.


