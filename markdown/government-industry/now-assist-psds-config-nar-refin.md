---
title: Configure the Investigative case narrative refinement skill in ServiceNow Otto for Public Sector Digital Services \(PSDS\)
description: Activate and customize the Investigative case narrative refinement skill in the ServiceNow Otto for Public Sector Digital Services \(PSDS\) application so that investigators can use the generative AI skills in CSM Configurable Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/now-assist-psds-config-nar-refin.html
release: brazil
topic_type: task
last_updated: "2026-03-04"
reading_time_minutes: 1
breadcrumb: [Activate ServiceNow Otto skills, Configure, ServiceNow Otto for PSDS, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure the Investigative case narrative refinement skill in ServiceNow Otto for Public Sector Digital Services \(PSDS\)

Activate and customize the Investigative case narrative refinement skill in the ServiceNow Otto for Public Sector Digital Services \(PSDS\) application so that investigators can use the generative AI skills in CSM Configurable Workspace.

## About this task

The Investigative Case Management Case narrative refinement skill helps investigators refine a investigative case narrative or case summary for tone, length, and clarity. By activating and using this configuration, investigators can adjust the case summary or narrative with one of several options: Casual, Formal, Shorten, or Elaborate.

## Before you begin

Beginning with the December 2026 release, AI assets \(including generative AI skills, AI agents, agentic workflows, and AI specialists\) are turned off by default.

-   Confirm that the following applications and plugins are installed:

    -   ServiceNow Otto for Public Sector Digital Services \(PSDS\)
    -   Investigative Case Management
    **Note:** AI Admin Hub \(sn\_nowassist\_admin\) and ServiceNow Otto for Platform \(sn\_genai\_platform\) plugins must be installed.

-   Perform this task in your ServiceNow instance, ensuring the ServiceNow Otto for Public Sector Digital Services \(PSDS\) Application scope is selected.
-   Role required: admin

## Procedure

1.  Navigate to **All** &gt; **AI Admin Hub** &gt; **Experiences**.

2.  In the side panel workflow list, select **ServiceNow Otto Context Menu**, and select the Configurations related list.

3.  Select **ICM Case Narrative**.

4.  Select the more actions \(\[Omitted image "more-actions-na-psds.png"\] Alt text: more options icon\) icon for that record, and select **Activate** or **Deactivate**.

    **Note:** This configuration is Activated by Default.

    \[Omitted image "psds-cns-configure.png"\] Alt text: Case narrative refinement Al skill configuration list that displays the skill already activated.

5.  To edit the configurations of this skill, select **Edit Configurations**.

6.  In the workflow side panel, select Configure Experience.

    Here, you can change the default actions for the skill when the AI sparkle icon \(\[Omitted image "icon-ai-sparkle.png"\] Alt text: ai sparkle icon\) context menu is selected in the case narrative field. You can also add and configure tones as necessary for the case narrative output. Tones such as Casual, Formal, Shorten and Elaborate are selected by default.

7.  Select **Save and Continue** whenever prompted.

8.  Verify that the skill is activated and configured by going to an Investigative case narrative field and opening the ServiceNow Otto Context menu.

    \[Omitted image "psds-narrative-skill-activated.png"\] Alt text: Case narrative refinement Al skill is active.


