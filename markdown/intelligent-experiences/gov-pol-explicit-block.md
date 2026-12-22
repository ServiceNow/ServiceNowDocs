---
title: Gate policies
description: Block AI usage outright for specific people, departments, or AI agents, enforced automatically everywhere that access could happen.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/gov-pol-explicit-block.html
release: brazil
topic_type: concept
last_updated: "2026-11-20"
reading_time_minutes: 3
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, Policies, Explicit Block, Gate, access control]
breadcrumb: [Explore, Controlling AI asset usage, Govern AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Gate policies

Block AI usage outright for specific people, departments, or AI agents, enforced automatically everywhere that access could happen.

## Key benefits

-   Block a specific person or a department from using an AI agent, model, or domain, without writing a script for each platform.
-   Block an AI agent from using a specific tool.
-   Apply one rule consistently whether it covers a handful of contractors or thousands of employees, without reconfiguring it person by person.
-   Keep enforcing at every connected point even if one point is unavailable or doesn't apply, instead of the whole block depending on all of them.

## How Gate policies work

A Gate policy defines who's blocked and what they're blocked from. A user can be blocked from using an AI agent, model, or domain. A department can be blocked from using a model or domain. Blocks on an AI agent are enforced for ServiceNow Arc agents, and blocks on a model or domain are enforced on devices that have Agent Client Collector \(ACC\). An AI agent can be blocked from using specific tools. Once published, the policy stays in effect until you delete it; there's no pause or in-between state. Editing a Gate policy lifts the block that the previous version applied and enforces the edited policy.

Enforcement is attempted independently at each connected point, so if one point is unreachable or doesn't apply, the block still takes effect everywhere else it can.

Because a Gate policy covers users, departments, agents, models, domains, and tools under this same mechanism, the same policy type applies whether the goal is keeping a contractor off internally sensitive tools or keeping an entire department off a model that isn't approved for their work.

## Use cases

-   **Blocking access to ServiceNow Arc**

    Employees use ServiceNow Arc to ask instance-specific questions. The organization might need to block specific people from using it, for example while a security review is underway.

    A Gate policy scoped to a specific person and ServiceNow Arc ends that person's active session and prevents them from starting a new one.

-   **Blocking access to a specific model**

    Employees often reach AI models directly, outside of any agent or approved workflow, through a browser or a desktop app installed on their own machine. An organization might restrict this to internally hosted models only, or allow certain roles to use specific external models while keeping others off-limits.

    A Gate policy can target a specific model for a specific person: for example, blocking one employee's access to an external model while leaving everyone else's access untouched. Enforcement happens at the device level, so the block applies no matter which application or browser the employee uses to try to reach that model.

-   **Blocking a tool for an AI agent**

    Employees use AI agents that call tools, such as an MCP server that connects to an internal system. An organization might approve an agent for everyday work but decide that one of its tools shouldn't be available, for example a tool that connects to a system outside the agent's intended use. Blocking the whole agent would also take away everything else it does.

    A Gate policy scoped to that agent and that tool blocks the agent from calling the tool, and the block applies to everyone who uses the agent. Other agents can still use the tool, and the blocked agent can still use its other tools. For details, see [Managing NeMo Relay policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-managing-nemo-relay-policies.md).


