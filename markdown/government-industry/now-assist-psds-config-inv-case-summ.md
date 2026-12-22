---
title: Configure the Investigative case summarization skill in ServiceNow Otto for Public Sector Digital Services \(PSDS\)
description: Activate and customize the Investigative case summarization skill in the ServiceNow Otto for Public Sector Digital Services \(PSDS\) application so that investigators can use the generative AI skills in CSM Configurable Workspace and in Public Sector Digital Services Core UI.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/now-assist-psds-config-inv-case-summ.html
release: brazil
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Activate ServiceNow Otto skills, Configure, ServiceNow Otto for PSDS, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure the Investigative case summarization skill in ServiceNow Otto for Public Sector Digital Services \(PSDS\)

Activate and customize the Investigative case summarization skill in the ServiceNow Otto for Public Sector Digital Services \(PSDS\) application so that investigators can use the generative AI skills in CSM Configurable Workspace and in Public Sector Digital Services Core UI.

## Before you begin

Beginning with the December 2026 release, AI assets \(including generative AI skills, AI agents, agentic workflows, and AI specialists\) are turned off by default.

-   Confirm that the following applications and plugins are installed:

    -   ServiceNow Otto for Public Sector Digital Services \(PSDS\)
    -   Investigative Case Management
    **Note:** AI Admin Hub and ServiceNow Otto® for Platform \(sn\_genai\_platform\) plugins must be installed.

-   Perform this task in your ServiceNow instance, ensuring the ServiceNow Otto for Public Sector Digital Services \(PSDS\) Application scope is selected.
-   Role required: admin

## Procedure

1.  Navigate to **All** &gt; **AI Admin Hub** &gt; **AI Skills**.

2.  In the workflow list, select **Customer** &gt; **PSDS**.

3.  On the card for the Investigative case summarization Al skill, select **Activate Skill**.

    \[Omitted image "psds-nowassist-ics-activate.png"\] Alt text: Investigative case summarization Al skill card that displays the skill to be activated.

4.  In the General details section, select **Save and continue**.

5.  In the View input section, select **Save and continue**.

6.  In the Customize prompt section, select **Save and continue**.

7.  Define how the skill is available to your users.

8.  Configure user access on the pop-up modal to specify who can utilize this skill.

    Access control lists \(ACLs\) are implemented to identify the users permitted to access this skill, and are generated automatically.

9.  Toggle the Display property to **On** in the In-product card and ServiceNow Otto panel to configure where to display the case summarization.

    This is what allows the case summarization card to show in the Investigative Case Management workspace page.

10. Review your choices and select **Activate** to complete the skill customization.

11. Verify that the skill is activated on the Investigative case summarization skill card.

    \[Omitted image "psds-doc-screening-skill-activated.png"\] Alt text: Investigative case summary Al skill is active.


