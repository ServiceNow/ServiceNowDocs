---
title: Super Intelligence Control Tower release notes
description: The ServiceNow Super Intelligence Control Tower application provides a centralized workspace to track and act on AI governance work across the enterprise. See the following sections for release notes by version.The Brazil Patch 4 release adds AI Passport and improvements for discovery, policies, security, and lifecycle playbooks in Super Intelligence Control Tower.The Brazil Patch 2 release adds improvements for policy management, security, discovery, and client-based access controls for AI Gateway.The Brazil Patch 1 release adds improvements for policy management, improved monitoring visualizations, and more.The Brazil Early Availability release adds support for domain separation, policies, quality and safety metrics for specific assets, and more.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/ai-control-tower-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 27
breadcrumb: [AI Experiences release notes, Product release notes]
---

# Super Intelligence Control Tower release notes

The ServiceNow® Super Intelligence Control Tower application provides a centralized workspace to track and act on AI governance work across the enterprise. See the following sections for release notes by version.

## About Control Tower

-   Discover and maintain a complete, current inventory of AI systems, models, datasets, and prompts across ServiceNow and external platforms.
-   Track regulatory compliance posture against frameworks like NIST AI RMF and EU AI Act across your entire AI portfolio.
-   Secure AI systems across platforms with automated scoring and access hygiene, model vulnerability and validation findings, real-time guardrails against prompt injection and data leakage, and graduated containment for AI agents.
-   Evaluate the quality and safety of AI interactions across your portfolio using automated scoring, configurable metrics, and trend analysis for both ServiceNow and external AI systems.
-   Quantify the business value of AI investments with productivity, cost savings, and adoption metrics tied to individual AI systems.
-   Coordinate governance work across cross-functional teams with lifecycle playbooks, approval routing, and AI-generated recommendations.

See [Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-landing.md) for more information.

## Activation and other requirements

-   **Activation information**

    Install Control Tower by requesting it from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

-   **Upgrade information**

    For details on upgrading to the redesigned Control Tower experience, see the [Super Intelligence Control Tower Migration \[KB3144679\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3144679) article in Now Support.

-   **Activating skills, agents, and workflows**

    Starting with the December 2026 release, many AI assets \(generative AI skills, AI agents, agentic workflows, and AI specialists\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents, agentic workflows, or AI specialists, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md).


**Important:** AI Risk and Compliance workstream activities, including impact assessments, risk assessments, control attestations, issues, policy exceptions, AI cases, and AI inquiries, aren't supported in the AI-native experience. This also applies to business configuration and administration activities, such as setting up risk assessment methodologies and assessment templates. Access and view the system of record through the workspace-based experience.

## Accessibility and localization

-   **Accessibility information**
    -   AI asset security score details, AI agent containment, and configuration pages on the Security tab are fully navigable by keyboard and compatible with screen readers.
-   **Localization information**

    Strings in AI asset security score details, AI agent containment, and configuration pages on the Security tab are available in your organization's configured language, including strings that were previously untranslated.


**Parent Topic:**[AI Experiences release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/intelligent-experiences-rn-landing.md)

## Brazil Patch 4

The Brazil Patch 4 release adds AI Passport and improvements for discovery, policies, security, and lifecycle playbooks in Super Intelligence Control Tower.

### What's new

-   **[AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-agent-passport.md)**

    Issue and sign AI Passport from Control Tower to keep a verified record for each agent. Each passport is stored as the authoritative record for its agent. You can view passports, manage their lifecycle, reissue them, and retrieve them through the passport API.

-   **[AI agent containment and AI Passports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-exploring-ai-agent-containment.md)**

    Contain a risky AI agent at the identity level, not just the platform level. When you contain an AI agent manually or with a Threat Response policy, its AI Passport is also revoked if it exists. When you reinstate the agent, its AI Passport is also reinstated.

-   **[Automatic updates for AI assets added through indirect discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-discovering-trace-connectors.md)**

    Keep each AI system’s inventory current without manual updates. Control Tower now periodically requests a sample trace from each AI system and reads it to add newly found sub-agents, models, prompts, and tools to the system’s inventory. It also updates existing components when a field changes. This applies to all trace-based \(indirect\) discovery, including the Trace Loop SDK, Trace Collector, and NVIDIA NeMo Relay.

-   **[Add asset relationships after intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-asset-add-remove-relationships.md)**

    Keep an AI asset's relationships accurate by adding the assets that it depends on from your AI asset inventory, or by removing relationships that no longer apply.

-   **[NVIDIA NeMo Relay trace collection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-discovering-trace-connectors.md)**

    Discover AI systems that you observe with NVIDIA NeMo Relay. You can configure NeMo Relay to send traces directly to Control Tower, which uses them to add each system and its sub-agents, models, prompts, and tools to your inventory. For details about configuring the connection to your NeMo Relay environment, see the [\[KB3241333\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB3241333) article in the Now Support Knowledge Base.

-   **[NeMo Relay policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-managing-nemo-relay-policies.md)**

    Block specific tools for an AI agent with Gate policies that NVIDIA NeMo Relay enforces on your users’ devices. A policy names the AI agent and the tools to block. NeMo Relay retrieves published policies on a schedule and then stops the agent from calling those tools.

-   **[Persona-based access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-users-and-roles.md)**

    Give each person the access their job calls for by adding them to a persona user group. Control Tower provides user groups for the Control Tower admin, AI steward, AI executive, AI product owner, and AI risk and compliance manager personas. Each group grants a persona role that contains the granular roles for the pages and actions that persona uses. The new AI executive persona has read-only access to a summary Home page, the AI inventory, risk and compliance posture, and value dashboards. Control Tower admins manage group membership on the Users and roles page.

-   **[Page layouts, asset form layouts, and custom widgets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-page-widgets.md)**

    Arrange Control Tower pages around the information that your teams review most. On the Monitor, Risk and compliance, Strategize, Prioritize, and Execute pages, and on the Overview, Details, Monitor, Risk and compliance, Security, Value &amp; engagement, and Templates tabs of asset records, Control Tower admins can move, resize, remove, and add cards, and restore the default layout of a page area. Admins can also choose which fields and sections the asset forms show, and build their own cards with Widget Builder. Layouts apply to every user.

-   **[Indicator guide for Value templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mv-indicator-guide-for-value-templates.md)**

    Find the right usage, time, and quality indicators while you build a Value template. The indicator guide groups Performance Analytics indicators by their role in the productivity formula, describes each indicator, and adds an indicator to the formula with one selection.

-   **[Hashed user details on the Usage by user tab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mv-user-identity-display.md)**

    The **By user** tab of the **Usage by user and department** page now shows a hashed ID for each user instead of the user name. Each ID maps to one user, so per-user usage and cost totals remain available without identifying individuals.

-   **[In-app help for Value dashboard widgets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/md-dashboards.md)**

    Learn how the metrics on the Value dashboards are calculated. Select the information icon next to a widget title. This opens a popover that explains what the widget displays. It also defines key terms and lists the formulas used to calculate its values. Additionally, it identifies the tables from which the data is sourced.

-   **[Security design-time metrics show Wiz assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configure-design-time.md)**

    Use the Wiz data source integration to view Wiz AI agent metrics in the security Design-time tab. Requires the AI Security Exposure Management plugin.

-   **[AI Service Graph Connector for LangGraph](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3074885)**

    Starting from version 1.3.0, you can discover sub-agents, models, prompts, and tools for agents deployed on an agent server.

-   **[AI Service Graph Connector for GitHub Copilot](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233434)**

    Starting from version 1.1.0 of the GitHub Copilot connector, you can create a connection using the GitHub OAuth App \(key-based authentication\).

-   **[AI Service Graph Connector for Amazon](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3074844)**
    -   The Advanced settings \(non-commercial AWS environments only\) section has been added to the connection setup that is available with enabling the system property **sn\_ai\_disc\_aws\_sgc.show\_advanced\_settings\].**
    -   The Amazon connector includes new additional attributes.
-   **[AI Service Graph Connector for Snowflake](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3115215)**

    The Snowflake connection now supports creating an X.509 certificate during the setup.

-   **[AI Service Graph Connector for Microsoft - Agent 365](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3157064)**

    The Microsoft A365 connector includes new additional attributes.

-   **[AI Service Graph Connector for Salesforce](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3074918)**

    The Salesforce connector includes new additional attributes.

-   **[AI Service Graph Connector for n8n](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3074914)**

    The AI Service Graph Connector for n8n connection includes the MID Server support in the setup.

-   **[AI Service Graph Connector for Microsoft Copilot Lite](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241271)**

    **Copilot Lite** is now a source system, independent of the Copilot connection, which can be selected for creating a Copilot Lite connection.

    The Copilot Lite Connector includes new additional attributes.

-   **[AI Service Graph Connector for Microsoft Copilot Studio](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3074871)**

    The Copilot Studio connector includes new additional attributes.

-   **[Skills and MCP servers in Arc policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-working-with-arc-policy-rules.md)**

    Give the users an Arc policy covers the skills and MCP servers they need. On a policy's **Skills** tab, add a published skill and choose whether Arc installs it for users automatically or offers it in Discover. On the **MCPs &amp; Connectors** tab, add an MCP server so that Arc can use its tools. MCP servers are available only to the users that a policy covers, and the default Arc policy includes none.

-   **[Guided setup with Otto](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-guided-setup.md)**

    If you have the administrator role \[admin\] or the sn\_ia\_config.ia\_user role, you can set up Control Tower from one console. On the Home page, select **Complete setup**. In the console, complete these groups of steps in any order: **Users and roles**, **Discover external AI assets**, **Mark AI assets as Managed**, **Value and cost configuration**, and **ServiceNow AI settings**. If Otto for Setup is installed, it can make some of these changes for you. If it isn't, **Complete setup** opens the existing console.


### What's changed

-   **[Gate policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-create-explicit-block-policy.md)**

    The Explicit Block policy type is renamed Gate. You create a Gate policy in Control Tower to define who is blocked and what they are blocked from using.

-   **[Support for regulated markets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-activating.md)**

    In regulated markets, some Control Tower features and data aren't available because the services they rely on aren't available in those markets. For more information, see the [Product Feature Parity for ServiceNow Sovereign Clouds \(aka Isolated Clouds/Regulated Clouds\) \[KBKB0743854\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB0743854) article in the Now Support Knowledge Center.

-   **[Platform administration for Control Tower admins](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-roles.md)**

    The sn\_ai\_governance.workspace\_admin role, the persona role for Control Tower admins, now covers platform administration, including discovery, Veza, and security connections, Multi-instance Management, enforcement point configuration, value controls, and user administration. This role also contains the sn\_ai\_governance.ai\_steward role. AI stewards keep their governance work, such as authoring policies, approving AI assets, working security findings, and setting up trace connections. To keep platform administration with someone who had it as an AI steward, add them to the Control Tower Admin group.

-   **[Agent map Veza intelligence enhancement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-use-map.md)**

    In the agent map, on the Access intelligence tab for an asset, you can navigate to Veza to view more risk-related information for the asset.

-   **[Data Privacy settings relocation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-data-privacy.md)**

    Configure Data Privacy settings in a new location in Control Tower. In Settings, Data Privacy moved from **Settings &gt; Rules &amp; Templates &gt; Security &gt; Runtime** to **Settings &gt; Data privacy**.

-   **[Configurable security event classification and insights](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configure-security-analyzer-agent.md)**

    Choose how security event severity and insights that appear in **Your top recommendations** and **Post-runtime** metrics are determined. Determine them with rule criteria you specify, or automatically with the Control Tower Security Analyzer AI agent.

-   **[Renamed Security Analyzer agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/plat-ai-aict-security-analyzer-agent-ai-agent.md)**

    The AICT Security Analyzer agent is renamed to Control Tower Security Analyzer agent.

-   **[AI asset security score settings enhancement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configure-score.md)**

    Configure the weight of System Prompt Leakage in the AI asset security score calculation.

-   **[Default security post-runtime metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configure-event-metrics.md)**

    See streamlined post-runtime metrics by default. When the page first appears, Sensitive information disclosure and Improper input and output handling OWASP categories are shown. To collect and show metrics for more categories, use **Add more categories** or **Configure settings**. Also, metrics now use the default LLM set for each skill that the metric uses. For example, for Agent goal deviation, the default LLM for the Vault Output Deviation Detection skill will be used. Previously, AWS Claude was the default LLM.

-   **[Asset record improvements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/reviewing-ai-asset-status.md)**

    The asset record is redesigned. Its header shows the actions that apply to the asset's current state, such as **Move to Managed** for an unmanaged asset. The **Overview** tab opens with an asset brief, which contains the asset's description and an asset journey that lists the steps to bring the asset under governance. A missing description can be generated with Otto. **Governance and Insights** and **Value &amp; engagement** cards with score and value tiles replace the governance radar chart, and the tab also includes the asset's relationship map, key details, and use and purpose. Proposed values for an asset's empty fields can be reviewed from the asset's record.

-   **[Inventory page improvements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-ai-asset-inventory.md)**

    The inventory list has new **Managed** and **Unmanaged** tabs, which replace the managed status filter. The list also offers two views, **AI Steward view** and **AI Executive view**, which show different columns. The AI Executive view includes a usage column that shows how many times each asset was invoked in the last 30 days. The **Refine results** filters match the columns in the list, advanced filters keep the conditions set in the simple filters, and each column can be filtered. The first column stays fixed when you scroll horizontally.

-   **[Restore defaults for card settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configure-widget.md)**

    To return a card to the settings that it ships with, open the card menu and select **Restore defaults**. The card menu replaces the Reset option in the card settings panel.

-   **[Value template creation flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mv-create-and-publish-a-value-template.md)**

    The first step in the flow includes a Scope section that defines the persona and AI system type. The indicator lists show indicators that begin with AIValue by default. When you set the AI system type in the first step, the Mapping step uses the same type.

-   **[Hashed user details on the Usage by user tab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/md-configure-user-identity-display.md)**

    After you upgrade, the **By user** tab shows hashed IDs by default, including on instances that previously showed user names. To keep showing user names, Control Tower administrators can set the property to **Show user details**.

-   **[AI asset owners can view the AI asset inventory](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-ai-asset-inventory.md)**

    After you upgrade AI Asset Management to version 6.4.3, the product owner role \[sn\_ai\_asset\_mgmt.ai\_asset\_owner\] contains the sn\_ai\_governance.aict\_inventory\_viewer role, which gives view access to AI asset inventory. If you have the product owner role, you can view the inventory without requesting extra access.

-   **[MCP servers in Arc after you upgrade](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-arc-create-mcp-server.md)**

    MCP servers are now available only to the users that a policy covers. If you added MCP servers before this release, they aren't available to users until you add each one to a policy that covers them. Users who had connected to one must connect again.


### What's deprecated or removed

-   **Pull Traceloop Guardrail Spans deprecated**

    The Flow Designer action Pull Traceloop Guardrail Spans is deprecated. In Flow Designer, the action appears inactive. It isn't deleted, so existing flows that reference it still find it.


## Brazil Patch 2

The Brazil Patch 2 release adds improvements for policy management, security, discovery, and client-based access controls for AI Gateway.

### What's new

-   **[ServiceNow Arc policy management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-managing-arc-policies.md)**

    Create policies and rules that control ServiceNow Arc usage.

-   **[AI Gateway client-based access policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-gw-controlling-client-access.md)**

    Create client access policies that grant each MCP \(Model Context Protocol\) client access to specific tools on an MCP server. When you turn on access management for the server, clients can use only the tools that their policies grant.


### What's changed

-   **[Security settings usability improvements and assist consumption consent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configuring.md)**

    Configure security settings using new sub-tabs in security settings: **Overview**, **Runtime**, **Post runtime**, and **Security insights**. The Overview, Runtime, and Post runtime sub-tabs correspond to the metrics they configure. Security insights shows the status of the AICT Security Analyzer agent and lets you enable it. In the Runtime sub-tab, the link to configure data patterns opens Anonymization policies in Data Privacy. In the Post runtime and Security insights sub-tabs, you're prompted to consent to assist consumption when enabling settings.

-   **[Agent containment list filter and rename](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-review-kill-switch-protocol-log.md)**

    Filter the list of contained or reinstated agents by a particular agent. The Contained agents list is renamed to Agent containment list.

-   **[Post runtime metrics configuration change and category rename](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configure-event-metrics.md)**

    Select **Configure** to go to Settings and update your configuration instead of a side panel. AICT correctness detection is renamed to Correctness detection.


### What's deprecated or removed

-   **[V1 AI asset onboarding playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-reference.md)**

    Starting with the Brazil Early Availability release, the V1 AI asset onboarding playbook no longer receives updates and isn't active for new customers. New customers use the V2 AI asset onboarding playbook. Existing customers who use or have customized the V1 playbook can continue to use it or migrate to the V2 playbook.

    For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support Knowledge Base.

-   **[Prompt injection settings removed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configure-event-metrics.md)**

    Adjust max skill calls and sample rate settings in [AI Guardian analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-guardian-analytics.md). The max skill calls and sample rate settings are removed from prompt injection under **ServiceNow AI systems** in Settings.


## Brazil Patch 1

The Brazil Patch 1 release adds improvements for policy management, improved monitoring visualizations, and more.

### What's new

-   **[Monitor agent activity chart improvements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-monitoring-overview.md)**

    Monitor agentic AI performance over time using new filter options in the Monitor agent activity chart. View the top five lowest performing metrics, top five highest performing metrics, or view performance for a specific metric in the chart.

-   **[Session details improvements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-session-details.md)**

    View a list of lowest scoring metrics and the LLM judge's reasoning in the Quality and Safety score cards on the Session details page.

-   **Connectors**

    Amazon Quick connector is a new connector which is part of discovering Systems, models, and prompts for creating AI connections.

-   **[Edit an Explicit Block policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-edit-explicit-block-policy.md)**

    Change who an Explicit Block policy blocks, what they're blocked from using, or its follow-up actions after the policy is published.

-   **[Block AI usage by department](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-create-explicit-block-policy.md)**

    Scope an Explicit Block policy to a department so everyone in that department is blocked from a specific AI agent, model, or domain.

-   **[Check whether the Security Analyzer agent is enabled](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/plat-ai-aict-security-analyzer-agent-ai-agent.md)**

    Check the status of the Security Analyzer agent which determines security event severity and insights for your top recommendations, data integrity incident detection, system prompt leakage, correctness detection, prompt injection, and agent goal deviation metrics. Available on the Security Insights tab in Settings &gt; Rules and templates &gt; Security.

-   **[Enterprise Architecture for AICT plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-ea-common-upgrade-considerations.md)**

    -   Associate AI systems with business applications whether you use Enterprise Architecture Workspace. The new Enterprise Architecture for AICT plugin stores these associations in its own data model and installs automatically as a dependency of AI Control Tower Core \(app-ai-governance\) application.
    -   Select business applications while creating an AI system in AI Control Tower. View AI adoption across your business application portfolio on the new **Business portfolio** tab in the AI Control Tower workspace homepage.
    For more information, see [Super Intelligence Control Tower integration with Enterprise Architecture](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-aict.md)&gt;.

-   **[Cost types and sub-vendor rates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mc-ai-cost-types-and-sub-vendor-rates.md)**

    Set a rate for a specific service from an integrated vendor, such as an agent platform. The sub-vendor rate takes precedence over the vendor rate. The vendor rate applies to any usage that doesn't have a sub-vendor rate.

-   **[Subscription-based costs for AI vendors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mc-subscription-based-cost-for-ai-vendors.md)**

    Record per-seat subscription costs for integrated and non-integrated vendors. Specify the number of licensed seats, the cost per seat, and the contract dates. Optionally, add a one-time setup fee and distribute it over a set number of months so that it's included in the estimated monthly cost.

-   **[AI Connector for Amazon](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3074844)**

    A new source system **Amazon Quick** has been added to the AI Connector for Amazon.

-   **[AI Connector for Anthropic](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3147725)**

    Configure the Anthropic AI connection to opt in to discovery with beta APIs.

    The October version of the connector supports MID Server.

-   **[AI Connector for Salesforce](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3074918)**

    Establish a sever-to-server integration without manual intervention with JWT connection.

-   **[AI Connector for OpenAI](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3147723)**

    Configure mTLS certificate-based authentication besides the API Key for better security.

    The October version of the connector supports X.509 certificate creation.

-   **[AI Connector for Microsoft - Copilot Lite](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3074871)**

    You can n w discover AI agents from Copilot Lite \(Builder Agent\) following a set of prerequisites on the Microsoft Entra admin center.

-   **[AI Connector for Google Enterprise - Agent Platform](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3074877)**

    Configure the Anthropic AI connection to opt in to discovery with beta APIs.

    The October version of the connector supports MID Server.


### What's changed

-   **[View input and output in trace details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-session-details.md)**

    Toggle between input and output when viewing trace details.

-   **[Usability improvements to Security Overview metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-reference.md)**

    See only actionable items in your top recommendations on the Security Overview tab. In addition, the recommendations rank AI agent insights by number of critical security events and show the agent name, critical event count, and top threat categories. The security events list now matches the list on the Post-runtime tab. The Access issues detailed view includes a description that explains each access issue in plain language—identifying the agent, the operation, the resource, and the denial count.

-   **[Domain separation and Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-domain-separation.md)**

    Review sensitive data metrics for ServiceNow AI systems in a domain-separated instance. Available on the Runtime tab in Security.

-   **[Configure Excessive Agency in Security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configure-event-metrics.md)**

    Control whether Excessive Agency is enabled in Post-runtime configuration in Security. This setting controls data for Access issues and Privileged AI agents metrics, as well as post-runtime metrics. The setting is off by default.

-   **[Post-runtime Security probabilistic metrics and AI agent disabled by default](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configure-event-metrics.md)**

    To reduce token consumption, screening for data integrity incident detection, system prompt leakage, correctness detection, prompt injection, and agent goal deviation is disabled by default. In addition, the Security Analyzer agent that determines security event severity and insights is disabled by default. The default sampling rate for all metrics is 1%. If you're upgrading, your Detection enabled setting for each metric isn’t affected. After upgrading, check your settings in **Settings** &gt; **Rules and templates** &gt; **Security** and adjust if needed.


### What's deprecated or removed

-   **[Now LLM Service deprecation notice](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/exploring-large-language-models.md)**

    Starting with the September 2026 release, Gemma 4 joins our growing portfolio of open-weight models available through Now LLM Service. The latest industry advancements are available alongside sovereignty-focused options. All models are hosted and governed by ServiceNow with the same infrastructure and data protections. Older models will remain available for existing published AI skills, agents, and agentic workflows, but will no longer be available for new development or configuration. For details, see the [KB3066214: ServiceNow Otto Model Upgrades](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3066214) article in the Now Support Knowledge Base.

-   **[Traceloop Warehouse HTTPS connection removed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configure-pi-sensitive-metrics.md)**

    The base system Traceloop Warehouse HTTPS connection \(sn\_ai\_security.Traceloop\_API alias\) is removed. If you're upgrading and use Traceloop-based external AI metrics, create a new HTTPS connection under that alias and re-create your credential with connection URL `https://api.traceloop.com`.

-   **[Data integrity incident detection categories removed from external AI setting](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configure-event-metrics.md)**

    All categories are removed. For example, Guardrail Circumvention Attempt and Untrusted Links and Downloads are unavailable in the external AI setting.


## Brazil Early Availability

The Brazil Early Availability release adds support for domain separation, policies, quality and safety metrics for specific assets, and more.

### What's new

-   **[Control AI asset usage through policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-landing.md)**

    Create AI asset usage policies that automatically respond to detected AI threats or block an AI agent, domain, or model outright.

-   **[Add an Azure AI Foundry connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configure-azure-foundry-security-connection.md)**

    Connect Azure AI Foundry to Control Tower so that policies and AI agent containment using kill switch protocol can reach and act on agents running on Azure AI Foundry.

-   **[Add metrics from the AI system record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-configure-ai-system-metrics.md)**

    Add evaluation metrics for a specific AI system without changing your organization's global metric configuration.

-   **[Add specific metrics for one or more external AI systems](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-configure-asset-metrics-external.md)**

    Add, remove, or adjust the sample rate of metrics for one or more external AI systems, without changing your organization's global metric configuration.

-   **[Add specific metrics for one or more ServiceNow AI systems](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-configure-asset-metrics-servicenow.md)**

    Add or remove metrics for one or more ServiceNow AI systems, without changing your organization's global metric configuration.

-   **[Exclude an AI system from a metric](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-exclude-ai-systems-external.md)**

    Exclude one or more AI systems from a specific metric, without changing that metric's configuration for every other system.

-   **[AI system performance metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-asset-monitor.md)**

    Monitor operational health at a glance, including average latency and token usage per session.

-   **[Latency and span counts for sessions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-evaluated-sessions-overview.md)**

    See each session's response time and span count in the evaluated sessions lists and on individual session detail pages.

-   **[Scoring bias indicator](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-monitoring-overview.md)**

    Learn when a composite score might be skewed. See how many evaluations back each metric, and identify when uneven evaluation coverage is influencing the score more than the configured weight suggests.

-   **[Trace data retention controls](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-configure-trace-retention.md)**

    Keep session, trace, and span data for up to 30 days for scoring, or discard it to reduce storage usage, with quality and safety scores staying available either way. Discarding also disables AI Skill Kit insights and hides the evaluated sessions views.

-   **[Custom date ranges for monitoring](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-monitoring-overview.md)**

    Analyze exactly the period you need by specifying an exact start and end date, up to 18 months apart.

-   **[Review AI security posture in design-time metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-reference.md)**

    Use AI security posture metrics to identify potential configuration issues in AI agents, tools, MCP servers, and system prompts that could lead to security risk.

-   **[Enriching asset data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/inventory-intelligence-agent.md)**

    AI Inventory Intelligence Agent automatically analyzes the AI asset inventory, identifies assets with incomplete metadata, and generates enrichment recommendations to improve data quality and governance readiness.

-   **[Configuring connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-connectors.md)**
    -   The Microsoft connector introduces the A365 agent platform to discover and import AI assets into ServiceNow AI Control Tower.
-   **[Client registration and AI Gateway setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/client-registration.md)**
    -   The MCP and CIMD registered clients can be edited to update their configuration from the AI Gateway Setup tab.
-   ****

    Manage AI assets through structured life cycle workflows using the updated playbooks. These playbooks automate governance tasks, route approvals, and track compliance requirements across onboarding, maintenance, and retirement phases. Use the **Review and switch** button to review the effect on your existing playbooks, flows, and subflows before switching to the new playbook.

-   **[Role based data visibility](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mv-data-visibility-by-ai-control-tower-role.md)**

    AI Control Tower now scopes value, engagement, and cost data based on the user’s role and assigned AI systems.

    AI stewards can view data for all AI systems in an instance. Product owners can view data only for the AI systems that they manage.

    Data scope is determined by the **Managed by** field on the AI system record.

    Product owners can review and adjust measurements for the AI systems that they manage. Cost configuration remains read-only because vendor-level changes can affect AI systems outside a product owner’s scope.


### What's changed

-   **[Domain separation and Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-domain-separation.md)**

    Use Control Tower on a domain-separated instance. In Security, detail pages for Privileged AI agents, Dormant AI agents, Access issues, Security events detected, Agent map, Post-runtime, and AI asset security score include a Domain column that shows the domain the AI asset belongs to, or shows `global` or is empty if domain separation isn't configured. Your top recommendations is replaced by a Security events detected section on the Security dashboard, and Sensitive data metrics aren't shown for ServiceNow AI systems.

-   **[Governing AI asset security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-ai-asset.md)**

    Agent status is renamed to Access posture on the Security tab for an AI asset. Also, Detection time is now the first column in the list of events.

-   **[Security design-time metrics reorganized into subtabs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-reference.md)**

    Design-time metrics are organized into three subtabs: AI security posture, AI vulnerabilities, and AI validation. If the AI Security Exposure Management plugin isn't installed, use the source dropdown to filter the metrics by source \(for example, Cisco or HiddenLayer\).

-   **[Governing AI asset security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-ai-asset.md)**

    On the Security tab for an AI asset, access issues and access posture metrics aren't shown for AI models because they're agent-level signals derived from agent identity and permissions. Therefore, they don't apply to AI models.

-   **[Contain AI agents manually using kill switch protocol](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-manage-ai-agents-using-kill-switch-protocol.md)**

    AI agent containment \(kill switch\) supports retrying a failed or partial containment operation from the asset record or the agent containment list. You can also deactivate any managed AI agent directly from its asset record, whether or not it has an associated security event. AI agent containment \(kill switch\) is now available directly from an AI asset's Overview tab, not just its Security tab, for security events of any severity.

-   **[Configuring security connections](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-security-connections.md)**

    The Security tab under **Settings** &gt; **Integrations** is renamed to Control Enforcement Points.

-   **[Add a Gemini Enterprise Agent Platform connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configure-gcp-vertex-ai-security-connection.md)**

    The GCP Vertex AI security connector is renamed to Gemini Enterprise Agent Platform.

-   **[Agent containment list](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-review-kill-switch-protocol-log.md)**

    The Kill Switch Protocol Log is renamed the Agent containment list, and the **View details** option on the containment banner is renamed **View containment options**. The list now includes Domain and Actions columns. Containment details now show how the containment was initiated \(Manual or Automated\) and identity and enforcement details. The list can be filtered using the All, In progress, or Contained options, which replace the previous Show all link.

-   **[Security dates and times shown in UTC](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-reference.md)**

    Date and time values in the Security tab — including the agent containment list, the Overview tab's Dormant AI agents and Privileged AI agents details, and the Post-runtime tab's security events — are now shown in Coordinated Universal Time \(UTC\) rather than your local timezone.

-   **[AI Gateway settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-gateway.md)**

    Starting in the September 2026 release, AI Gateway is available in AI Control Tower.

-   **[Configuring connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-connectors.md)**
    -   The GCP Vertex AI connector is renamed to Gemini Enterprise Agent Platform.
    -   The application AI Service Graph Connector for GCP is renamed to AI Service Graph Connector for Google.
    -   The Salesforce connector is renamed to AI Connector for Salesforce.
-   **[Veza connector authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-create-ai-connection-veza.md)**

    The Veza connector now authenticates using OAuth 2.0. Configure an OAuth profile and alias on the platform, then select it from **Settings** &gt; **Integrations** &gt; **Connectors**. Depending on which OAuth credential is active, tokens are either issued per user and tied to user identity, or shared at the system level, replacing API key authentication as the default method. The Veza tile appears in **Settings** &gt; **Integrations** &gt; **Control Enforcement Points**.

-   **[Create Asset Task action renamed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-use-events.md)**

    The **Create AI Task** action, available on AI asset security events, privileged AI agents, and dormant AI agents, is renamed to **Create Asset Task**.

-   **[AI security posture metrics added and renamed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-reference.md)**

    On the Design-time tab in Security, AI security posture subtab, three metrics were added under **AI assets with critical findings**: **MCP servers**, **Tools**, and **System prompts**.

    Several metrics on the same subtab were renamed for clarity:

    -   **Critical findings approaching remediation target** is renamed **Findings approaching remediation target**.
    -   **Critical findings with remediation overdue** is renamed **Findings with remediation overdue**.
    -   **Number of findings deferred** is renamed **Findings deferred**.
    -   **Findings by risk rating** is renamed **Posture findings by risk rating**.
    -   **Findings by OWASP LLM Top 10** is renamed **Critical findings by OWASP top ten**.
    -   **Findings by MITRE ATLAS techniques** is renamed **Critical findings by MITRE ATLAS technique**.
    The **Critical findings by platform**, **Critical findings by OWASP top ten**, and **Critical findings by MITRE ATLAS technique** metrics require the AI Security Exposure Management plugin, and are no longer available in the base system.

-   **[Updated default Sampling rate and Max skill calls](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configure-event-metrics.md)**

    In **Settings** &gt; **Rules and templates** &gt; **Security**, the default values for Sampling rate and Max skill calls have changed to help ensure efficient, predictable analysis. If you're upgrading, your Sampling rate and Max skill calls are updated to the new defaults. Your Detection enabled setting for each metric is not affected. After upgrading, check your Sampling rate and Max skill calls settings under **Settings** &gt; **Rules and templates** &gt; **Security** and adjust if needed.


### What's deprecated or removed

-   **[Now LLM Service deprecation notice](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/exploring-large-language-models.md)**

    Starting with the September 2026 release, Gemma 4 joins our growing portfolio of open-weight models available through Now LLM Service. The latest industry advancements are available alongside sovereignty-focused options. All models are hosted and governed by ServiceNow with the same infrastructure and data protections. Older models will remain available for existing published AI skills, agents, and agentic workflows, but will no longer be available for new development or configuration. For details, see the [KB3066214: ServiceNow Otto Model Upgrades](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3066214) article in the Now Support Knowledge Base.

-   **[Veza API key authentication deprecated](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-reference-system-properties.md)**

    The Veza connector now authenticates using OAuth 2.0 instead of an API key. The sn\_ai\_security.veza.api.key system property is deprecated.

-   **[Findings by severity metric removed from Security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-reference.md)**

    The **Findings by severity** metric is removed from the Security Design-time tab, AI security posture subtab.

-   **[V1 AI asset onboarding playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-reference.md)**

    The V1 AI asset onboarding playbook no longer receives updates and isn't active for new customers. New customers use the V2 AI asset onboarding playbook. Existing customers who use or customized the V1 playbook can continue to use it or migrate to the V2 playbook.

    For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support Knowledge Base.


### Plugin information

-   **New plugins**

    AI Policy Framework \(sn\_ai\_policy\_framework\): Mitigate AI exposure through policies.


