---
title: Create an MCP server for an Arc policy
description: Make the tools on an MCP server available to ServiceNow Arc for the users a policy covers.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/gov-pol-arc-create-mcp-server.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 3
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, mcp server, mcp connector, client credentials, authorization code, arc policies]
breadcrumb: [Working with Arc policy rules, Managing Arc policies, Controlling AI asset usage, Govern AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Create an MCP server for an Arc policy

Make the tools on an MCP server available to ServiceNow Arc for the users a policy covers.

## Before you begin

Role required: sn\_ai\_governance.ai\_steward and sn\_app\_arc.admin

Obtain the MCP server's URL and the client ID that Arc uses to sign in to it. If the server uses the client credentials grant type, you also need its client secret and token URL from your identity provider.

## About this task

An MCP server is available only to the users that a policy covers, after you add the server to that policy. The default Arc policy includes no MCP servers, so none are available until you add one to a policy. Built-in connectors, such as Microsoft 365 and GitHub, aren't affected.

Each MCP server you create here is a new record, added to the current policy. With the client credentials grant type, the client secret is delivered to the Arc application of every user the policy covers.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Govern** &gt; **Policies** &gt; **Arc policies**.

2.  Select the policy you want to update.

3.  Select **More**.

4.  Select **MCPs &amp; Connectors**.

5.  Select **Create mcps &amp; connectors**.

    If the policy already has MCP servers, select **+ Add rule** instead.

6.  On the form, fill in the fields.

<table id="table_mcp_server_fields"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

**Connector ID**

</td><td>

Unique identifier for the server, such as `internal_jira`.

</td></tr><tr><td>

**Display Label**

</td><td>

Name shown for the server in admin lists, such as `Internal Jira`.

</td></tr><tr><td>

**Description**

</td><td>

What the server is for.

</td></tr><tr><td>

**Connector Type**

</td><td>

Select **MCP Server**. The default, **Connector**, is for the built-in integrations that ship with Arc.

</td></tr><tr><td>

**Active**

</td><td>

Option to make the server available. Selected by default. An inactive server doesn't appear in lists where admins select a connector, but policies that already include it keep it.

</td></tr><tr><td>

**MCP Server URL**

</td><td>

Endpoint that Arc connects to, such as `https://mcp.example.com/mcp`.

</td></tr><tr><td>

**Client ID**

</td><td>

Client ID from your identity provider. Required for both grant types.

</td></tr><tr><td>

**OAuth provider**

</td><td>

OAuth provider record for the server, if your instance has one.

</td></tr><tr><td>

**Grant Type**

</td><td>

How Arc signs in to the server.

 -   **__Authorization Code \(PKCE\)__**

Each user signs in through a browser. Use it when each user should act under their own account on the server.

-   **__Client Credentials__**

Arc connects directly, with no browser sign-in. Requires **Client Secret** and **Token URL**.

</td></tr><tr><td>

**Scopes**

</td><td>

OAuth scopes, separated by spaces. Needed for **Client Credentials**, because most identity providers reject a token request without scopes. For **Authorization Code \(PKCE\)**, leave it empty unless you need to override the scopes that Arc discovers from the server.

</td></tr><tr><td>

**Client Secret**

</td><td>

Client secret from your identity provider. Required for **Client Credentials**. Leave it empty for **Authorization Code \(PKCE\)**.

</td></tr><tr><td>

**Token URL**

</td><td>

Token endpoint of your identity provider. Required for **Client Credentials**. Leave it empty for **Authorization Code \(PKCE\)**.

</td></tr><tr><td>

**Authorization URL**

</td><td>

Optional, and used only with **Client Credentials**. Most servers don't need it.

</td></tr><tr><td>

**Domain**

</td><td>

Domain that owns the record. Keep the default unless your instance uses domain separation.

</td></tr></tbody>
</table>7.  Select **Create**.


## Result

The server appears on the policy's **MCPs &amp; Connectors** tab, and becomes available to the users the policy covers at their next policy sync.

## Example: Connect an internal MCP server with client credentials

Your platform team runs an MCP server for your internal Jira instance, and your identity provider has issued Arc a client ID and secret for it. On a policy whose user criteria cover the engineering group, create an MCP server with the following values:

-   **Connector ID**: `internal_jira`
-   **Display Label**: `Internal Jira`
-   **Connector Type**: **MCP Server**
-   **MCP Server URL**: `https://jira-mcp.example.com/mcp`
-   **Client ID**: the client ID from your identity provider
-   **Grant Type**: **Client Credentials**
-   **Scopes**: the scopes your identity provider requires, such as `jira.read jira.write`
-   **Client Secret**: the client secret from your identity provider
-   **Token URL**: `https://login.example.com/oauth2/token`

Leave **Authorization URL** empty. At their next policy sync, engineers can use the server's tools without signing in. The server isn't available to users that other policies cover.

## What to do next

Removing an MCP server from a policy doesn't delete it, and you can't delete it from Control Tower. To stop all use of a server, clear **Active** on it. If you add a server back to the policy later, users must connect to it again. For details, see [Remove a rule from an Arc policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-remove-arc-policy-rule.md).

