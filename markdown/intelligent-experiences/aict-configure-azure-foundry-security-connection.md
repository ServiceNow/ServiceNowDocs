---
title: Add an Azure AI Foundry connection
description: Connect Azure AI Foundry to Super Intelligence Control Tower so that policies and AI agent containment using kill switch protocol can reach and act on agents running on Azure AI Foundry.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-configure-azure-foundry-security-connection.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configuring security connections, Configuring integrations, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Add an Azure AI Foundry connection

Connect Azure AI Foundry to Super Intelligence Control Tower so that policies and AI agent containment using kill switch protocol can reach and act on agents running on Azure AI Foundry.

## Before you begin

Confirm the following:

-   You have an Azure AI Foundry agent already discovered in Control Tower inventory.
-   You have an Azure AD app registration \(service principal\) with the Foundry User role on each Azure AI Foundry project whose agents you want to contain.

Role required: sn\_ai\_governance.workspace\_admin

## About this task

Adding this connection has two parts: first you create a connection and credential alias that stores your Azure credentials, then you attach that alias to the security connector in Control Tower.

## Procedure

1.  Navigate to **Connection &amp; Credential Aliases** \(`sys_alias.list`\).

2.  Select **New**, set **Type** to **Credential**, and select **Submit**.

3.  In the resulting alias record, create a credential and fill in the fields.

    Set the scope in the credential's OAuth Entity Profile to `https://ai.azure.com/.default`.

4.  Select **Submit**.

    The Connection &amp; Credential Alias record now has this credential attached.

5.  Navigate to **Super Intelligence Control Tower** &gt; **Settings** &gt; **Integrations** &gt; **Control Enforcement Points**.

6.  On the **Available connectors** sub-tab, select **Azure AI Foundry**.

7.  Fill in the fields.

    |Field|Description|
    |-----|-----------|
    |**Name**|Unique, descriptive name for this connection.|
    |**Connection Alias**|The Connection &amp; Credential Alias record you created in the previous steps.|
    |**Active**|Select this option.|

8.  Select **Submit**.


## Result

The connector appears on the **Established connections** sub-tab. Control Tower can now use this connection to enforce policies and apply AI agent containment using kill switch protocol to agents running on the connected Azure AI Foundry service.

**Parent Topic:**[Configuring security connections](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-security-connections.md)

