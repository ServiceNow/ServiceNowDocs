---
title: Create recall corrective actions using ServiceNow Otto for MCO
description: Create recall corrective actions AI agent extracts the information available in the repair documents. The AI agent identifies and collects all relevant data contained within the repair documents and generates the corrective action and the corresponding charges.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/manufacturing/execute-recall-campaigns.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Create a campaign, Recall management, MCO workspace, Use, Manufacturing Commercial Operations]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create recall corrective actions using ServiceNow Otto for MCO

Create recall corrective actions AI agent extracts the information available in the repair documents. The AI agent identifies and collects all relevant data contained within the repair documents and generates the corrective action and the corresponding charges.

## Before you begin

Role required: sn\_rcl\_claim\_mgmt.recall\_manager

## Procedure

1.  Navigate to ******Workspaces** &gt; **CRM Workspace** &gt; **Lists** &gt; **Recall Management**.

2.  Create a recall campaign record.

3.  Select the ServiceNow Otto icon \[Omitted image "icon-ai-sparkle.png"\] Alt text: to launch the ServiceNow Otto panel.

4.  Submit a request to initiate a corrective action.

    The orchestrator activates the Create Recall Corrective Actions AI Agent, prompting you to proceed with the creation of the corrective action.

5.  The agent prompts the user to upload the repair documents required for generating the corrective actions.

6.  The agent reviews the uploaded documents.

    **Note:** If information is missing, the agent displays an error message and provides clear instructions for resolution.

    This process is repeated until all the required information is provided.

7.  The agent generates the corrective action and associated charges.

    All the corrective actions are generated along with the different charges \(labor, part, miscellaneous, and external services\).


**Parent Topic:**[Create a campaign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/manufacturing/mco-rc-my-campaigns.md)

**Related topics**  


[Create a campaign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/manufacturing/mco-rc-my-campaigns.md)

[Activate an agentic workflow template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/activate-aia-use-case.md)

[Duplicate an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/clone-aia-usecase.md)

[Modify an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/modify-aia-use-case.md)

