---
title: ServiceNow Arc release notes
description: The ServiceNow Arc application is a desktop AI agent that plans and runs multistep tasks across your enterprise applications within the governance and security policies your administrators define. See the following sections for release notes by version.ServiceNow Arc is now available, with a choice of AI models, connectors, MCP servers, skill and sub-agents all governed by policies, tiered approvals and Auto Mode, and usage insights and analytics.ServiceNow Arc now runs on Windows, builds ServiceNow apps with Fluent, and brings policy authoring into Control Tower. This release also adds notifications for approvals and reminders and MCP servers managed by administrators, and improves auto mode, schedules, Microsoft 365 connector permissions, approvals, and error messages.ServiceNow Arc now deploys through MDM, connects to more than one ServiceNow instance, and works in multiple languages. This release also adds a Zoom connector, skills that administrators publish, skill editing, and Web Automation for web tasks, and improves app development and notifications on Windows, schedules, the model picker, supported models, and Microsoft 365 connector scopes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/release-notes/servicenow-cowork-rn.html
release: australia
topic_type: topic
last_updated: "2026-09-27"
reading_time_minutes: 13
keywords: [ServiceNow Cowork release notes, Cowork release notes, ServiceNow Arc release notes, Arc release notes, ServiceNow Arc release notes, Arc release notes]
breadcrumb: [AI Experiences release notes, Product release notes]
---

# ServiceNow Arc release notes

The ServiceNow Arc application is a desktop AI agent that plans and runs multistep tasks across your enterprise applications within the governance and security policies your administrators define. See the following sections for release notes by version.

## About ServiceNow Arc

-   Delegate multistep work to an AI agent on your desktop that works alongside the applications you already use.
-   Control agent autonomy with tiered approval gates, auto mode for lower risk actions, priority based policies that administrators author in Control Tower, and administrator governance of MCP servers.
-   Choose from Anthropic Claude and Google Gemini models through Generative AI Controller.
-   Extend the agent with skills that you create and edit or that your administrators publish, and track adoption and policy activity in Usage Insights.
-   Schedule recurring tasks and reminders from chat or the Schedules view, starting from ready made blueprints.
-   Connect more than one ServiceNow instance and choose the instance each chat works on.
-   Complete web tasks that have no connector or API in a browser inside Arc.

See [ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/servicenow-cowork-landing.md) for more information.

## Activation and other requirements

**Note:** ServiceNow Arc is available in the ServiceNow Store. For details, see the activation information below.

-   **Activation information**

    Install ServiceNow Arc by requesting it from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

-   **Additional requirements**

    The desktop app runs on macOS computers with Apple silicon or Intel processors, and on Windows computers.


**Parent Topic:**[AI Experiences release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/intelligent-experiences-rn-landing.md)

## Version 1.0.0

ServiceNow Arc is now available, with a choice of AI models, connectors, MCP servers, skill and sub-agents all governed by policies, tiered approvals and Auto Mode, and usage insights and analytics.

### What's new

-   **[Microsoft 365 and GitHub connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/connectors-in-cowork.md)**

    Connect ServiceNow Arc to Microsoft 365 and GitHub so the agent can work with your mail, calendar, files, and repositories. Administrators control which connector operations the agent can perform through connector scopes.

-   **[Sandboxed execution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/cowork-architecture-arc.md)**

    The agent runs scripts and commands in an isolated virtual machine sandbox on the Mac, with access to the files you share. The sandbox image comes from your connected instance, so updates to it apply the next time you launch, sign in, or switch instances.

-   **[Policy management and governance in ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/policy-management-cowork.md)**

    Control what the agent can reach and change with network allowlists, sandbox rules, file type rules, and connector scopes, alongside tool gates and approval patterns. Target each policy to specific users and groups with user criteria. The Default Policy applies to everyone, and clients keep enforcing their last policy if the instance is unreachable. Override the Default Policy by creating a policy with a higher priority. The policy with the lowest priority number wins, and when priorities tie, the most restrictive rule wins. The same resolution applies to tool gates, connector scopes, and capability overrides. Tool gates offer an auto approval option alongside Allow, Deny, and require approval.

-   **[Tiered approvals and Auto Mode](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/action-approval-flow-cowork.md)**

    Assign each approval pattern a hard gate or a soft gate. Hard asks for approval every time, with **Allow**, and **Deny** options. Soft gates add an **Always allow** option that persists across sessions. Users can review and revoke these grants from the **Approvals** list in Settings.

    To reduce prompts, administrators turn on the Auto Approval capability \(**auto\_approval**, off by default\), an AI classifier evaluates soft gate and unmatched tool calls against the user's goal and either proceeds or asks for approval. Hard gates never auto-approve. If the classifier is unavailable, soft gate and unmatched calls proceed, and every classifier and fallback decision is logged.

-   **[Priority-based policy resolution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/policy-stacking-precedence-cowork.md)**

    Override the default policy by creating a policy with a lower priority number. The lowest priority number wins. When priorities tie, the approval pattern with the more specific match wins, and then the more restrictive rule. The same resolution applies to all policy components, including tool gates, connector scopes, and capability overrides. Tool gates offer Allow, Deny, HITL, and Auto.

-   **[Approval pattern Match Mode](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/action-approval-flow-cowork.md)**

    Define how an approval pattern matches commands with a single Match Mode field: **Exact**, **Relaxed**, or **Keyword**. Keyword mode requires a tool filter and matches whole words only. Write verbs for the bash tool live in a Keyword approval pattern instead of the bash tool gate. Commands that read credential paths or set sensitive environment variables require approval.

-   **[Skills catalog and slash commands](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/extending-cowork.md)**

    Browse skills by source \(Default or Custom\), invocation \(agent invoked or user invoked\), and connector, and see whether each skill's required connector is connected. User invoked skill has a unique slash command; typing it in the composer expands the skill's instructions before you send.

    Create custom skills by adding a folder with a SKILL.md file, or let the agent create them from a conversation. When a skill script fails, the agent diagnoses and detects the error, applies a correction to fix it, and retries.

-   **[Bundled skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/extending-cowork.md)**

    ServiceNow Arc ships with a focused set of default skills, including separate skills for ServiceNow, Microsoft 365, planning and meeting skills.

-   **[Usage Insights analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/cowork-trace-evaluation.md)**

    View ServiceNow Arc as an application in Usage Insights, with active users, monthly and daily active users, and sessions. Report on conversations by how they start, success and error rates, user interventions, and the model used, along with connector, MCP, and policy block events.

    Build funnels, cohorts, and retention reports, and drill down from aggregate charts to individual users and tasks. Data is scoped to your instance only, and user IDs are hashed.

-   **[Observability in Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/cowork-trace-evaluation.md)**

    Register ServiceNow Arc as a managed AI system in Control Tower to monitor its use across your organization. Sessions and traces flow into Control Tower, where each trace receives quality, safety, and risk assessment scores. You can drill down from a session to its individual steps, including tool calls and policy decisions.

-   **[Kill switch and heartbeat monitoring in Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/cowork-architecture-arc.md)**

    Monitor and control ServiceNow Arc across your organization from Control Tower. The fleet view shows who installs ServiceNow Arc and who is active. Heartbeat monitoring checks each installation at regular intervals and flags any that stop responding, so you can find offline installations before they affect users. If an agent takes unsafe actions, use the kill switch to stop them from escalating. The kill switch revokes credentials and terminates running actions.

-   **[Predictable retry behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/set-agent-limits-safeguards.md)**

    The agent stops and reports the problem after a bounded number of attempts on the same task, instead of retrying indefinitely or working around a policy block. When a policy blocks an action, the agent reports the block and the reason and makes no further attempts.

-   **[Automatic app updates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/update-cowork.md)**

    The app checks for updates at start-up, during onboarding, every 30 minutes, and on demand from Settings. A required update shows an Update and Restart screen; updates found in the background appear as a dismissible notification. Each update is signature verified before it installs.

-   **[Model choice across](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/select-model-folders.md)Anthropic Claude, GPT, and Google Gemini**

    Choose a model from Anthropic Claude \(Opus 4.6, 4.7, 4.8, and Sonnet 4.6\), OpenAI GPT \(5.4 and 5.5\), and Google Gemini \(3.5 Flash\), all routed through Generative AI Controller. After you connect, the model list comes from the models configured on your instance. Opus 4.8 is the default.

-   **Assist metering and entitlements**

    User initiated requests consumes assists, recorded in the generative AI log under the feature name ServiceNow Arc Execution. Check your entitlements to determine whether you have access to ServiceNow Arc.


### Plugin information

-   **New plugins**

    ServiceNow Arc \(sn\_app\_cowork\): Provides the Arc policy, approval, and configuration records that govern the desktop agent.


## Version 1.1.2

ServiceNow Arc now runs on Windows, builds ServiceNow apps with Fluent, and brings policy authoring into Control Tower. This release also adds notifications for approvals and reminders and MCP servers managed by administrators, and improves auto mode, schedules, Microsoft 365 connector permissions, approvals, and error messages.

### What's new

-   **[Windows support](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/install-arc-windows.md)**

    ServiceNow Arc now supports Windows. On Windows desktop, the Arc application acts as an AI agent that plans and runs multi-step tasks across your enterprise applications, within the governance and security policies your administrators define.

-   **[Arc policies in Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/manage-arc-policies-aict.md)**

    Administrators author and manage ServiceNow Arc agent policies in Control Tower, on the **Arc policies** tab under **Govern** &gt; **Policies**.

-   **[MCP servers managed by administrators](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/add-mcp-server-arc.md)**

    MCP server connectors that administrators configure on the instance appear in ServiceNow Arc ready to connect, so users don't enter a server URL or client ID.

    When an administrator deactivates a connector, Arc ends any active session, blocks reconnection, and tells the user why. After the connector is reactivated, users reconnect it themselves.

-   **[Notifications for approvals and reminders](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/notifications-arc.md)**

    ServiceNow Arc notifies users about pending approvals and reminders, with one notification for each pending approval before it times out. When users are in another chat, a banner appears at the top of the Arc window. When they're in another app, a desktop notification appears. Users can approve or reject the action from either one.

    For more information, see [Turn notifications on or off](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/manage-notification-settings.md).

-   **[Fluent app development for MacOs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/app-development-arc.md)**

    Build, deploy, and edit ServiceNow scoped applications from a conversation in ServiceNow Arc, using the Now SDK, which is preinstalled in the sandbox. The agent presents a build plan for approval, then creates a TypeScript project and authors the data model, server and client logic, flows, UI, AI agents, and tests.

    App development isn't supported on Windows.

-   **[File preview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/preview-files-arc.md)**

    Users can preview Word, Excel, PowerPoint, PDF, and PNG files in ServiceNow Arc. From the preview, they can download a file, open it in its native app or its folder, zoom in or out, and view it full screen.


### What's changed

-   **[Auto mode for each chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/use-auto-mode-chat.md)**

    Users choose **Standard** or **Auto** approval for each chat in ServiceNow Arc from the message box, and set a default approval mode in **Settings** &gt; **Approvals** for new chats and background runs, such as scheduled tasks.

    To make auto mode available, administrators turn on the Auto Mode capability \(**auto\_approval**\), which is off by default, and set tool gates to **Auto Approval** for the tools that auto mode can cover.

-   **[Microsoft 365 connector permissions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/set-m365-permissions.md)**

    Users set each Microsoft 365 connector capability to **Allow**, **Ask me first**, or **Deny**. With **Ask me first**, an approval card asks the user to allow or deny the action every time it runs, and auto mode never skips it.

    Administrators set the upper limit with the **Approval gate** field on each connector scope in a policy. Users can choose only a stricter setting, and capabilities the policy limits show **Set by your organization**. Microsoft 365 scopes turned off on the instance now appear in the list. Existing policies keep their behavior, and the audit log records policy changes and Microsoft 365 write actions.

-   **[Clearer approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/action-approval-flow-cowork.md)**

    Approval cards in ServiceNow Arc now name the action and describe what's at stake, such as what the action changes or sends and whether it can be undone. For a command under a hard gate, the card names the command that triggered it.

    **Allow always** is renamed **Always Allow**, and standing approvals in **Settings** &gt; **Approvals** describe the whole group of actions they cover.

    Accessing a folder outside the workspace asks for approval with a soft gate that offers **Always Allow**, unless an approval pattern in the policy applies a hard gate to that call.

-   **[Schedules management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/create-scheduled-tasks.md)**

    Users create scheduled tasks from **Schedules** in the ServiceNow Arc sidebar or through chat. They can start from a blueprint or a custom reminder, and select **Reminder only** to get a notification instead of running a task.

    The list shows every schedule, whether created in chat or in **Schedules**. Users can search the list, run, duplicate, edit, pause, or delete any schedule, and see when it last ran and when it runs next.


## Version 2.0.0

ServiceNow Arc now deploys through MDM, connects to more than one ServiceNow instance, and works in multiple languages. This release also adds a Zoom connector, skills that administrators publish, skill editing, and Web Automation for web tasks, and improves app development and notifications on Windows, schedules, the model picker, supported models, and Microsoft 365 connector scopes.

### What's new

-   **[Deployment through MDM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/deploy-arc-mdm.md)**

    IT teams deploy Arc to managed Mac and Windows devices through their existing MDM tools, such as Jamf for macOS and Microsoft Intune for Windows.

-   **[Multiple ServiceNow instances](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/multiple-servicenow-instances-arc.md)**

    Users connect one or more Secondary ServiceNow instances alongside their Primary instance, each with its own sign in.

    The Primary instance continues to govern policy, approvals, usage, and audit, and approval audit entries record the instance each action ran on. To make Secondary instances available, administrators turn on the **multi\_instance** capability, which is off by default.

-   **[Multiple languages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/languages-arc.md)**

    Arc shows its interface in the user's ServiceNow language, with English as the fallback, with right to left layouts for Arabic and Hebrew. Arc replies in the language of the user's latest message, and documents, emails, summaries, and scheduled task output follow the language of the conversation.

-   **[Zoom connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/zoom-arc.md)**

    Users connect Zoom from **Settings** &gt; **MCP servers** to work with meeting content in Arc: search meetings, find recordings, recall decisions, turn next steps into tasks, and prepare for calls. Zoom tools are available in briefings, follow ups, plans, scheduled tasks, and task capture.

-   **[Skills published by administrators](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/organization-skills-arc.md)**

    Administrators publish skills to specific groups of Arc users through policy. A published skill is either installed for users by default or available for users to install from **Discover**.

-   **[Web Automation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/in-app-browser-arc.md)**

    Arc completes web tasks, such as exporting a report from a site that requires sign in or updating a record on a vendor portal, in a browser inside Arc.


### What's changed

-   **[Skill editing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/skills-arc.md)**

    Users edit the `SKILL.md` file of a custom skill in **Settings** &gt; **Skills**, and the agent picks up the change without a restart.

-   **[Conversational onboarding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/set-up-cowork.md)**

    New users now set up Arc through a short conversation: connect their ServiceNow instance, say their role and preferred communication style, choose a workspace, and pick a first task, which starts as soon as the sandbox is ready. Connecting Microsoft 365 during onboarding opens a browser sign in instead of a device code.

-   **[Arc policies in Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/manage-arc-policies-aict.md)**

    Arc policy pages in Control Tower now include **Skills** and **MCPs-Connectors** tabs, so administrators add connectors to a policy and attach skills, marked as enforced or not, from the policy itself.

-   **[App development and notifications on Windows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/app-development-arc.md)**

    Users build and deploy ServiceNow apps with the Now SDK from Arc on Windows. For Windows, desktop notifications now cover approvals and input requests, and approval notifications.

-   **[Schedules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/create-scheduled-tasks.md)**

    Users pick the model each scheduled task uses, or keep the default from **Settings**. With more than one ServiceNow instance connected, they also pick the instance. **Generate with AI** turns a short description into full task instructions.

-   **[Supported models](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/select-model-folders.md)**

    Arc supports Opus 4.8, Opus 5, Opus 5.5, Sonnet 5, and Gemini 3.5 Flash, Gemini 3.7 Flash, and Gemini 3.8 Flash through GAIC. When a response takes longer than expected, Arc shows a progress message.

-   **[Your own Microsoft 365 app](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/connect-single-tenant-m365-arc.md)**

    Administrators can turn off the default Microsoft 365 connector and add a connector record tied to their own Microsoft 365 app.

-   **[Microsoft 365 connector scopes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/connect-cowork-microsoft.md)**

    Customers using the multi tenant Microsoft 365 app reduce or increase its scopes in their admin app and manage them through policy connector scopes.


