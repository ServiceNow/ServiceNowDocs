---
title: Configure task settings
description: Select tasks that CRM Case Management AI Specialist are capable of, and configure how they make decisions, act, and interact with your workflow.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/now-assist-for-csm/configure-task-settings-for-crm-case-management-ai-specialist.html
release: brazil
product: Now Assist for CSM
classification: now-assist-for-csm
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 3
keywords: [CRM Case Management AI Specialist, task settings, agentic AI]
breadcrumb: [Configure, CRM Case Management AI Specialist, ServiceNow Otto for CSM, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure task settings

Select tasks that CRM Case Management AI Specialist are capable of, and configure how they make decisions, act, and interact with your workflow.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic Solutions.**

2.  In the **AI specialists** tab, select **CRM Case Management AI Specialist**.

3.  Select **View**.

    The **CRM Case Management AI Specialist** set up page displays the following sections:

    -   **Profile**
    -   **Tasks**
    -   **Test**
    -   **Performance**
    -   **Activity**
    -   **Management**
4.  Select **Tasks** to review or configure the following tasks.

    **Classify and assess**: Configure how **CRM Case Management AI Specialist** reads, classifies, and categorizes incoming cases.

    |Setting|Configured value|Description|
    |-------|----------------|-----------|
    |Table|`sn_customerservice_case`|Target table in which the AI Specialist operates, and resolution workflows run. It can be the interaction or the case table.|
    |Maximum number of interactions before escalation|Configurable|Number of back-and-forth interactions the AI Specialist can have before it escalates the case.|
    |Worker field mapping|Configurable|Maps the AI Specialist's fields to the corresponding record fields so that both stay in sync.|
    |Worker state mapping|Configurable|Maps the AI Specialist's states to the corresponding record states. When the AI Specialist changes state, the record state updates automatically.|
    |Enable sentiment detection|Enabled|Has the AI Specialist analyze customer sentiment on incoming cases.|
    |Fields for intent and sentiment|short description, description, contact, and account|Case table fields the AI Specialist reads to detect intent, sentiment, and language. Available only when sentiment detection is turned on.|
    |Enable prediction|Enabled|Lets the AI Specialist predict and populate case fields automatically.|
    |Fields to predict|category, subcategory|Fields the AI Specialist fills in on the case when they are empty. Available only when prediction is turned on.|
    |Enable duplicate detection|Enabled|Has the AI Specialist check for duplicate cases, then close and link them when a match is found.|
    |Use attachment content|Enabled|Lets the AI Specialist review the content of attached files as part of case assessment.|

    **Investigate and resolve**: Configure how the AI Specialist investigates to find relevant solutions and resolve the issue.

    |Setting|Description|
    |-------|-----------|
    |Knowledge sources|Select a search profile to define how the AI Specialist retrieves knowledge articles for investigation and resolution.|
    |Execution mode|Select **Autopilot** or **Copilot**. Autopilot mode grants the AI Specialist the ability to mark a case as resolved after resolution steps are sent. Copilot mode requires a person to accept its resolution proposal.|
    |Post work notes|Post the activity note directly to the record's work notes field and saving the draft activity entry.|

    **Note:** The knowledge sources you select here feed the research agent directly. Review the structure and the audience of those articles before going live — the AI Specialist looks for articles written for customers rather than for internal use.

    **Execute and update**: Configure the key fields that the AI Specialist identifies and acts on across case, customer contact, and account records.

    **Escalate and reroute:** Configure how the AI Specialist directs unresolved cases to the right team or agent for timely resolution.

    |Setting|Description|
    |-------|-----------|
    |Fallback assignment|Select how cases are reassigned when rerouting occurs. You can select an assignment group or a user, or remove the AI Specialist from the case and let your normal routing rules take over.|

    **Response formatting**: Configure the details on how the AI specialist communicates to keep requesters informed through communication channels.

    |Setting|Description|
    |-------|-----------|
    |Follow up|Define how the AI specialist asks clarifying questions to get additional context.|
    |Propose a solution|Define how the AI specialist suggests next steps to resolve the issue.|
    |Reassign to human|Define how the AI specialist communicates that a case is getting reassigned.|
    |Duplicate detected|Define how the AI specialist communicates that a similar case is already open.|

5.  Select **Save and continue** to save your changes.

    Select **Add task card** to customize and include more tasks for the AI Specialist.

    **Warning:** If you navigate to a new page or close the browser without selecting **Save and continue**, your changes are lost. Changing tabs in the guided setup does not lose your changes.


## Result

The AI Specialist tasks are updated with the context it uses when accomplishing tasks.

