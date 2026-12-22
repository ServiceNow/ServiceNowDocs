---
title: Troubleshoot AI agents
description: Use this troubleshooting guide to resolve issues with AI agents' roles, testing procedures, silent failure diagnosis and reference resources.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/troubleshoot-aia-new.html
release: brazil
topic_type: reference
last_updated: "2026-11-05"
reading_time_minutes: 7
breadcrumb: [Reference, AI Agent Studio, AI agents and agentic workflows, Enable AI Experiences]
---

# Troubleshoot AI agents

Use this troubleshooting guide to resolve issues with AI agents' roles, testing procedures, silent failure diagnosis and reference resources.

## Required role assignments

Role assignments control access to AI Agent Studio and determine what tables and tools an agent or an agentic workflow can access.

Each agent comes with predefined user and data roles by default that can be modified by the customer. It is important to understand the difference between these roles, as an AI agent may not function correctly if it lacks the appropriate user or data role assigned. For more information about the default AI agent roles, see the [ServiceNow AI agents library](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-agent-landing-page.md).

**Note:** If the customer alters the default user or data roles, it may lead to issues with the agent's functionality and execution.

Some of the individual ServiceNow AI Platform AI agent roles include:

|AI agent|Role or Condition|
|--------|-----------------|
|Issue readiness|sn\_uxc\_gen\_ai.platform\_ai\_issue\_readiness|
|Request status|LoggedIn=true^ORAllowUnauthRolelessAcl=true|
|Domain separation|domain\_admin|
|Access analyzer agent|access\_analyzer\_admin OR user\_admin|

To identify the roles currently assigned to:

-   AI agents: Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic solutions**.
-   Select an AI agent, and navigate to the **Access rules** section.

    For more information, see [Define access rules for an AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/define-sec-aia-new.md).

-   Agentic workflows: Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic solutions** &gt; **.**
-   Select an agentic workflow, and navigate to the **Access rules** section.

    For more information, see [Define access rules for an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/define-sec-aw-new.md).


## Diagnose AI agents' failures

-   **Test agents and workflows**

    Test all your AI agents and agentic workflows to make sure they have the correct access. When an AI agent role does not have required resource access, verify that the agent is assigned the correct role. Verify the role has resource access records for all required tables and confirm that role filtering does not override the resource access.

    Supporting tables for diagnosing AI agent's failures:

    -   generative AI Log \[sys\_generative\_ai\_log\] table: The primary resource for diagnosing AI agent failures is the generative AI Log \[sys\_generative\_ai\_log\] table. The table logs agentic execution details, errors, and state transitions that help diagnose role-related failures, permission and workflow issues.
    -   generative AI Configurations \[sys\_generative\_ai\_config\] table: Contains configuration records for AI agents; useful for validating that agent setups are correct before testing failures.
    -   AI Agent memory \[sn\_aia\_memory\] table: Contains the agent memory state and helps test memory-related failures or edge cases.
    -   AI Agent \[sn\_aia\_agent\] table: Verify agent definitions during failure scenarios.
    -   If a UI action button for an agentic workflow does not appear on forms in the Core UI or workspace, verify that the system property**com.glide.agentic\_processes\_view.enabled** is set to **true**. For more information, see [Enable the in-product experience for agentic AI processes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/enable-inproduct-aia.md) for instructions.
    **Important:** Silent failures that return no values may indicate an underlying access error. You might have access to the agentic workflow, but the AI agent within the workflow may lack necessary permissions. Always test all underlying AI agents individually, not just the workflow, to catch permission gaps that your own access level might mask.

    To manually test the access requirements of an agentic AI asset, see [Test access to an AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/test-access-ai-asset.md).

-   **Review logs**

    Use these columns in the generative AI Log \[sys\_generative\_ai\_log\] table to identify root causes of AI agent and agentic workflow failures. The table records all generative AI activity within your ServiceNow instance, including AI agent invocations, model responses, performance metrics, and errors.

    Common issues include:

    -   Permission and ACL failures
    -   Model endpoint unavailability
    -   Token limit exhaustion
    -   Skill or action failures
    -   Performance degradation
    |Column name|Troubleshooting use|
    |-----------|-------------------|
    |user\_role|Shows what role the agent has; compare to what's required|
    |error\_message|Shows whether the error is a permission problem or a wording mismatch in the request|
    |permission\_denied|Boolean flag to quickly filter permission failures|
    |table\_name|Target table the agent was accessing when it failed|
    |operation\_type|Type of operation attempted: `read`, `write`, `execute`, `query`|
    |action|Shows exactly which step failed, for example "update\_incident," "create\_change," or "query\_table"|
    |execution\_log|Full context; shows agent's reasoning before failure|
    |acl\_rule|References the specific ACL that denied access|

-   **Handling access errors**

    If AI Agent Studio shows `Security constraints prevent access to requested page` after an update or upgrade, check your ServiceNow Otto application versions.

    -   Go to **All** &gt; **System Definition** &gt; **Plugins** and select **Sync now**.
    -   Update the ServiceNow Otto applications to one compatible ServiceNow Otto suite version, including AI Admin Hub and ServiceNow Otto AI Agents.
    -   If the error continues, repair the ServiceNow Otto AI Agents application.

## ACL errors

If you see any error messages pertaining to ACLs that contain `Access denied`, `security constraint`, or `No ACL configured` when you run an AI agent or agentic workflow, check for the following:

-   **Confirm the user has a role from the Define user access setting**

    The user access setting for the agent or workflow lists the roles that can execute it. A user must have at least one of these roles.

    For more information, see [Define access rules for an AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/define-sec-aia-new.md) and [Define access rules for an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/define-sec-aw-new.md).

-   **Confirm the user meets the ACL criteria for every agent and tool in the workflow.**

    The ACL criteria applies to agents and tools that the run does not use. The user must adhere to the ACLs of every downstream AI agent and tool assigned to the workflow.

    For more information about configuring the ACLs, see [Configure access controls across AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-aias-acls.md).

-   **Check the roles of the run-as user**

    The agent accesses data based on the roles of the run-as identity. Audit rules and ACLs for data tables apply to this identity. If an audit rule or ACL prevents the run-as user from accessing the data, you must either grant the required role or change the rule.

-   **Check the required roles on the instance where the error occurs**

    Verify that the required roles exist in the target instance.


**Note:** The `No ACL (Access Control List) configured` error message appears when an agent has no ACL set. Assign the required role in the agent's **Define user access** section of the AI agent guided setup or contact your administrator.

For the full access-control model, see [Implement access control in AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/implement-aias-security-new.md).

## Additional resources

Use the following documentation resources for more information:

-   Granular admin roles: [Configuring user access and data permissions for agentic workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/cmpro-conf-users-agentic-wf.md)
-   Access control: [Implement access control in AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/implement-aias-security-new.md).
-   Access Analyzer: [Test access to an AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/test-access-ai-asset.md).
-   Manually testing user access to an agentic AI asset: [Manually test an agentic AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/test-ai-asset-new.md).
-   Agent library: [ServiceNow AI agents library](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-agent-landing-page.md).
-   Knowledge base: [AI agent advanced scenarios and runtime issues playbook](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3042061).
-   [AI Agents FAQ and Troubleshooting](https://www.servicenow.com/community/servicenow-otto-articles/ai-agents-faq-and-troubleshooting/ta-p/3200454).
-   [Access control security enhancements for AI agents and Skill Kit](https://www.servicenow.com/community/servicenow-otto-articles/latest-access-control-security-enhancements-for-ai-agents-and/ta-p/3374036).
-   [Common solutions for ServiceNow AI Agent, MCP Server, and AI Agent Fabric](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2076278).
-   [Accessing AI Agent Studio after upgrading the ServiceNow Otto AI Agents plugin](https://www.servicenow.com/community/servicenow-otto-for-creator/access-denied-to-ai-agent-studio-after-upgrading-sn-aia-plugin/td-p/3453111).

