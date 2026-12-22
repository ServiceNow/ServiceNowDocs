---
title: Policy components in ServiceNow Arc
description: A ServiceNow Arc policy is made up of components, each controlling a different part of what the agent can do.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/policy-components-cowork.html
release: australia
topic_type: concept
last_updated: "2026-09-29"
reading_time_minutes: 3
keywords: [policy components, tool gates, approval patterns, network rules, sandbox rules, file type rules, connector scopes, capabilities]
breadcrumb: [Policy management and governance in ServiceNow Arc, Explore, ServiceNow Arc, Enable AI experiences]
---

# Policy components in ServiceNow Arc

A ServiceNow Arc policy is made up of components, each controlling a different part of what the agent can do.

Each component is a separate record that you link to a policy from its tab on the policy record.

## Default policy components

Every instance includes the **Default Policy**. It's active, applies to all users, and has values for every component.

|Component|Tab|Table|What it controls|
|---------|---|-----|----------------|
|Tool gates|**Policy Tool Gates**|sn\_app\_cowork\_tool\_gate|Sets each tool to **Allow**, **Deny**, **HITL**, or **Auto**.Tool gates cover built in tools, enterprise actions, and the tools of MCP servers linked to the policy.|
|Approval patterns|**Policy Patterns**|sn\_app\_cowork\_approval\_pattern|Defines which commands require a human decision, and whether the decision can be saved \(soft gate\) or must be made every time \(hard gate\).|
|Network rules|**Policy Network Rules**|sn\_app\_cowork\_network\_rule|Lists the hosts and ports the sandbox can reach. Anything not on the allow list is unreachable.|
|Sandbox rules|**Policy Sandbox Rules**|sn\_app\_cowork\_sandbox\_rule|Sets the sandbox filesystem boundary and network permissions for individual binaries. Rules can restrict access further but can't loosen the built in protection of credential paths and system directories.|
|Skills|**Skills**|sn\_app\_cowork\_skill|Publishes skills to the users the policy covers, either installed automatically or available to install. For more information, see [Publish a skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/publish-skill-arc.md).|
|MCP servers and connectors|**MCPs-Connectors**|sn\_app\_cowork\_connector, sn\_app\_cowork\_m2m\_policy\_connector|Links MCP servers and connectors to the policy, so its tool gates apply to their tools. For more information, see [Add an MCP server for Arc users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/add-mcp-server-arc.md).|
|File type rules|**Policy File Type Rules**|sn\_app\_cowork\_file\_type\_rule|Sets read, write, or deny access for each file extension.|
|Connector scopes|**Policy Connector Scopes**|sn\_app\_cowork\_connector\_scope|Turns OAuth scopes on or off for each connector. Only Microsoft 365 is supported. By default, read scopes are on and send and write scopes are off. To require user approval before the action runs, select **Approval gate** on the linked scope. New write scopes require approval by default.|
|Capabilities|**Capability Overrides**|sn\_app\_cowork\_capability, sn\_app\_cowork\_capability\_override|Feature switches and numeric limits, such as subagents, auto approval, the feedback URL, and MCP override. Overrides change a capability's value for the users a policy covers.|

For how each tool gate setting handles an action, see [Action approval flow in ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/action-approval-flow-cowork.md).

## Capabilities you can override

These capabilities appear by name in the Arc Capabilities list. To change one for the users a policy covers, add an override on the policy's **Capability Overrides** tab.

-   **`multi_instance`**

    Lets users add secondary ServiceNow instances. It's off by default. Turning it off doesn't remove secondary instances that users already added. For more information, see [Allow Arc users to add secondary instances](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/allow-secondary-instances-arc.md).

-   **`browser_feature`**

    Turns Web Automation on or off. It's on by default. For more information, see [Control Web Automation access for Arc users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/browser-network-access-arc.md).

-   **`browser_network`**

    Sets what Web Automation can open when no network rule names the site. It's deny by default.

-   **`agent_runtime_network`**

    Sets the same for the sandbox. It's deny by default.

-   **`onboarding_conversational`**

    Turns conversational onboarding on or off. It's on by default. Turning it off brings back the classic setup screens and hides the **Personalization** settings. This capability needs the latest Arc app on your instance.


**Parent Topic:**[Policy management and governance in ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/policy-management-cowork.md)

