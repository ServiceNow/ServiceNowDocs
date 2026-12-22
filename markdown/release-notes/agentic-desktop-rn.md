---
title: AI Desktop Actions release notes
description: The ServiceNow AI Desktop Actions application enables you to automate repetitive tasks on your desktop and web. These desktop actions are executed by AI agents created in AI Agent Studio.This release adds reusable skills for adaptive desktop actions for web, controlled by a new system property. Many AI assets are also turned off by default.Adaptive desktop actions now automatically record your steps and convert them into reusable action blocks, powered by Claude Sonnet 4.6. AI-powered search instantly suggests matching actions for similar tasks, eliminating repetitive work and accelerating automation.Adaptive path AI Desktop Actions now gather stored credentials and dynamic parameters automatically, attach and track files during a task, and start faster with fewer stray browser tabs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/agentic-desktop-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 5
breadcrumb: [AI Experiences release notes, Product release notes]
---

# AI Desktop Actions release notes

The ServiceNow® AI Desktop Actions application enables you to automate repetitive tasks on your desktop and web. These desktop actions are executed by AI agents created in AI Agent Studio.

## About AI Desktop Actions

-   Automate multi-step desktop and web tasks that involve conditional logic, freeing your users to focus on work that needs a human touch.
-   Adapt to changes in application state and UI in real-time, reducing the need to maintain rigid scripts.
-   Detect errors during execution and recover by evaluating context and trying alternative approaches.
-   Let AI agents process instructions and generate execution plans autonomously or semi-autonomously, reducing manual setup for repetitive tasks.

See [AI Desktop Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/agentic-desktop-landing-page.md) for more information.

## Activation and other requirements

-   **Activation information**

    AI Desktop Actions is available with activation of any ServiceNow Otto plugin from the ServiceNow Store. For more information about the prerequisites for using AI Desktop Actions, see [Configure AI Desktop Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/configure-agentic-desktop.md).

-   **Upgrade information**

    Upgrade the currently installed AI Desktop Actions Software Installers \(MSIs\) by downloading and installing the newer version of the application. Make sure to close the current execution and close the desktop app before staring the installation for upgrade. For more information, see [Download AI Desktop Actions installer for defined desktop actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/download-agentic-desktop-installer.md).

-   **Browser requirements**

    ServiceNow Otto AI agents support various browsers, including Google Chrome and Microsoft Edge. ServiceNow Otto AI agents aren't supported in Internet Explorer.

-   **Additional requirements**

    The following are required to use defined AI Desktop Actions:

    -   Operating system: Microsoft Windows 11.
    -   .NET 9.0 runtime v9.0.10 or .NET 9 Desktop Runtime v9.0.10.
    -   No extended monitors are connected.
    To use adaptive desktop actions, Web Automation Chrome browser extension is required for web and AI Desktop Actions for macOS is required for desktop and web.

    You must first install the supported ServiceNow Otto version of ServiceNow to be able to use the ServiceNow Otto AI agents. For more information, see [Install ServiceNow Otto AI Agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/install-ai-agents-plugins.md).

    You must enable Next Experience UI Framework before you can use the ServiceNow Otto panel.


**Parent Topic:**[AI Experiences release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/intelligent-experiences-rn-landing.md)

## Brazil patch 4

This release adds reusable skills for adaptive desktop actions for web, controlled by a new system property. Many AI assets are also turned off by default.

### What's new

-   **[New system property added](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/components-installed-with-agentic-desktop.md)**

    The sn\_naa.adaptive\_learning.enabled system property controls recording and replay of reusable skills for adaptive desktop actions. The default value is `false`. With the property set to `false`, steps aren't recorded or replayed.


### What's changed

-   **AI assets default OFF**

    Starting with the December 2026 release, many AI assets \(generative AI skills, AI agents, and agentic workflows\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents and agentic workflows, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md).

-   **Reuse recorded steps in adaptive desktop actions for web**

    Adaptive desktop actions for web can now learn from their own successful runs and replay what they learned. Set the system property sn\_naa.adaptive\_learning.enabled to `true` to turn on this feature.

    -   When a run succeeds, the steps are recorded as reusable skills for that website.
    -   When a goal targets a website that has recorded skills, the steps the goal needs are replayed directly.

## Brazil Patch 1

Adaptive desktop actions now automatically record your steps and convert them into reusable action blocks, powered by Claude Sonnet 4.6. AI-powered search instantly suggests matching actions for similar tasks, eliminating repetitive work and accelerating automation.

### What's new

-   **[Execute recorded desktop actions on macOS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/reusable-skills-adaptive-da.md)**
    -   Enable the system property to automatically record adaptive desktop actions during execution and reuse them for similar tasks.
    -   Automated recording captures your exact steps and converts them instantly into reusable skills.
    -   AI-powered search automatically suggests matching skills based on your current task.
-   **[New system property added](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/components-installed-with-agentic-desktop.md)**

    The sn\_desktop\_core.enable\_reusable\_assets system property is added to manage the reusable skills feature. The system property creates reusable skills from adaptive desktop action recordings and enables deterministic replay. The default value is false.


### What's changed

-   **[Claude Sonnet 4.6 supported](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-llm-model-updates.md)**
    -   Adaptive desktop actions now support version 4.6 of Claude Sonnet. It is now the default model for adaptive desktop actions.
    -   Use function keys \(F1–F12\) and combo keys \(cmd+a, alt+F4, ctrl+c\) in desktop automation without manual intervention.

## Brazil Patch 0

Adaptive path AI Desktop Actions now gather stored credentials and dynamic parameters automatically, attach and track files during a task, and start faster with fewer stray browser tabs.

### What's new

-   **[Execute adaptive desktop actions on macOS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ai_desktop_actions_adaptive.md)**

    Download the new AI Desktop Actions installer for macOS with M-series processor support \(ARM64 architecture\). The adaptive desktop actions enable AI agents to navigate applications and browsers and perform tasks on macOS systems. Both adaptive and defined desktop actions are now available with platform-specific installers.

    -   Review the AI agent's execution plan before it runs and pause execution to make manual adjustments at any time.
    -   Explicit user consent is required before the AI agent can access desktop, third-party services, and files.
    -   Monitor the live execution of adaptive desktop actions in the preview window.
    -   Refer the real-time status tracking that shows whether the AI agent is initiating, running, or paused.
    -   Take control of the execution where your input is needed.
    -   The AI agent batches consecutive actions into single execution calls where possible, minimizing round trips and reducing overall execution time.
-   **[Control resource access using policy and rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/security_policy_governance_concept.md)**

    Create policies and rules to control which resources AI agents can access.

    -   Policies: Collection of resource access rules that applies to a specific user group or set of users based on defined user criteria.
    -   Resource access rules: Specific restrictions controlling agent access to various resource types, such as files, folders, websites, and applications.
    -   Bi-directional policy-rule mapping: Link policies to rules from either the policy record or the rule record, enabling rule reuse across multiple policies.
-   **[Credential and dynamic parameter management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/credential-storage.md)**

    Reference credentials or other user-specific values by name in your instructions. The agent resolves them securely at execution time, so you never have to type them in yourself.

-   **[File upload and download](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/upload-download-file.md)**

    Upload files to web forms and track file downloads during automated browser tasks. The agent validates file safety, confirms the target field with the reasoning model, and escalates to the user when it can't proceed safely.


### What's changed

-   **[Browser startup and tab behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/na-ai-wa-access-using-nap.md)**

    Browser session now opens to an empty page instead of Google's homepage. Automation actions within the same chat window now reuse the existing browser tab instead of opening a new tab for every action. A new tab opens only when a new chat session starts or you close the current tab.

-   **[Improved security for adaptive desktop actions system properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/components-installed-with-agentic-desktop.md)**

    Adaptive desktop actions system properties now require appropriate read and write roles. This change prevents unauthorized users from viewing or modifying the configuration settings, while automation continues to work as expected.


