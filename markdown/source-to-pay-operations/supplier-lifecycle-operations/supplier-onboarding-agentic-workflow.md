---
title: AI driven supplier onboarding using ServiceNow Otto for SLO
description: Use the AI driven supplier onboarding playbook to automate onboarding tasks such as supplier registration, information validation, and task list generation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/supplier-onboarding-agentic-workflow.html
release: brazil
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [Now Assist, generative AI, AI Agents, agentic AI, SLO AI Agent, SLO agentic AI, supplier onboarding playbook, AI driven supplier onboarding, supplier data steward, supplier document strategy generator]
breadcrumb: [Use, ServiceNow Otto for SLO, Supplier Lifecycle Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# AI driven supplier onboarding using ServiceNow Otto for SLO

Use the AI driven supplier onboarding playbook to automate onboarding tasks such as supplier registration, information validation, and task list generation.

## Accessing the AI driven supplier onboarding playbook

To access the AI driven supplier onboarding playbook:

1.  In the decision builder, open the Supplier case playbook.
    1.  Change the existing playbook case type from **Onboard new supplier** to **AI driven supplier onboarding**.
    2.  Select **Save**.
2.  Set the default model for the One Extend capabilities.
    1.  Navigate to **Sys\_One\_Extend\_Capability**.
    2.  Open the Generic Prompt record.
        1.  Go to the OneExtend Definition Configs related list.
        2.  In the default column, ensure that at least one model is marked to **True**.
    3.  Open the Summarize record.
        1.  Go to the OneExtend Definition Configs related list.
        2.  In the default column, ensure that at least one model is marked to **True**.

## Available AI agents in AI driven supplier onboarding

The following table lists the agents that are used in the workflow.

**Note:** In the Define availability screen for the AI agent, make sure that the **Status** toggle is enabled to activate the AI agent.

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

<table id="table_i1m_r21_cfc"><thead><tr><th>

AI agent

</th><th>

AI agent role

</th></tr></thead><tbody><tr><td>

Supplier data steward AI agent

</td><td>

-   Verifies that the supplier data is accurate, compliant, and continuously maintained across systems. During onboarding, this agent also checks for duplicate supplier records.

**Note:** Duplicate supplier onboarding requests can be resolved from the ServiceNow Otto panel by updating the legal name or the email domain of the primary contact's email address.

-   Handles supplier onboarding by creating an invitation case for the supplier contact and assigning the necessary supplier tasks. Additionally, it verifies that the supplier case status is updated appropriately in the system.
-   Uses Web search results to generate a supplier scorecard highlighting key strengths, positive indicators, and potential risk signals.
-   If Craft is configured, the workflow uses the Craft integration to generate a comprehensive, normalized supplier scorecard and risk assessment. It provides a structured evaluation of the supplier’s overall profile and associated risk factors.

</td></tr><tr><td>

Supplier data validator AI agent

</td><td>

Takes a supplier case number and initiates the supplier banking task validation process, which compares the bank account proof against the banking details provided by the supplier contact.

</td></tr><tr><td>

Supplier approval AI agent

</td><td>

On approval, confirms supplier activation, activates supplier record and updates supplier company information, sends welcome email to the supplier, notifies the requester on onboarding status, and updates the case status to Closed complete.

 On rejection, provides a reason for rejection, sends an email to the supplier, notifies the requester and supplier about onboarding status, and updates the case to Closed rejected.

</td></tr><tr><td>

Supplier document strategy generator agent

</td><td>

-   Generates customized onboarding tasks that meet the supplier's compliance and regulatory documentation requirements. Tasks are customized based on the following factors:

    -   The region in which the supplier is based.
    -   The industry in which the supplier operates.
-   Identifies these tasks by searching all published Knowledge Base \(KB\) articles and extracting the tasks from the articles relevant to the supplier's region and industry.

</td></tr></tbody>
</table>**Note:** In the approval stage, supplier managers can also approve or reject supplier onboarding using the **Yes** and **No** buttons.

## Activities in the AI driven supplier onboarding playbook

<table id="table_x5f_nlw_h3c"><thead><tr><th>

Activity

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Onboarding on Hold: Agent Activation Needed

</td><td>

This activity is triggered during the registration stage when one or more AI agents that the playbook requires are inactive. The activity card lists the inactive agents, and the playbook moves to the next step only after all the onboarding agents are active.After your system administrator activates the agents, select **Revalidate status**. The playbook restarts and checks the agent status again. If all the agents are active, onboarding continues to the next activity.

**Note:** To select **Revalidate status**, you must have write access to the supplier case.

For information about activating the agents, see [Activate AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/activate-ai-agents.md).

</td></tr><tr><td>

AI suggested similar suppliers

</td><td>

This activity is triggered when an onboarding request originates from a sourcing request. When a shopper selects an external supplier to fulfill a purchase request, an onboarding request is created automatically to onboard the external supplier.The AI suggested similar suppliers activity analyzes the sourcing request and displays suggestions for similar suppliers, eliminating the need to onboard a new supplier. You can select either of the following options to proceed:

-   Cancel the current onboarding request by selecting the reject button.
-   Continue with the current onboarding request by selecting the continue button.

</td></tr><tr><td>

AI driven primary data validation

</td><td>

-   This activity is triggered during the registration stage to validate banking details submitted by the supplier contact. It cross-references the banking details against the information in the attached proof and highlights any discrepancies.
-   If Relish is integrated, the supplier's banking information is further validated and synchronized with Relish.

-   Supplier contacts can auto-populate the bank name, account holder name, and account number fields by selecting the **Extract values from the attachment to auto-populate form fields** check box.

 **Note:** In case of discrepancies, supplier managers can reopen the banking information task. Supplier contacts can then update the required information.

</td></tr></tbody>
</table>The AI agent decision log displays the AI agents that are working to resolve the case, and you can watch their interactions, decisions, and thought processes as they happen in real time.

**Related topics**  


[Activate AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/activate-ai-agents.md)

[Supplier document strategy generator AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/supplier-document-strategy-generator-ai-agent.md)

