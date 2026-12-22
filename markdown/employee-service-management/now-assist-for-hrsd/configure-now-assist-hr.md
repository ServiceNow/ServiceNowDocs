---
title: Configure ServiceNow Otto for HR Service Delivery \(HRSD\)
description: Set up ServiceNow Otto for HRSD by installing plugins, assigning roles, preparing your data, and configuring skills, guardrails, and AI agents so employees can get faster, more accurate HR support.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/now-assist-for-hrsd/configure-now-assist-hr.html
release: australia
product: Now Assist for HRSD
classification: now-assist-for-hrsd
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [ServiceNow Otto for HR Service Delivery \(HRSD\), HR Service Delivery, Employee Service Management]
---

# Configure ServiceNow Otto for HR Service Delivery \(HRSD\)

Set up ServiceNow Otto for HRSD by installing plugins, assigning roles, preparing your data, and configuring skills, guardrails, and AI agents so employees can get faster, more accurate HR support.

## Configuration overview

1.  

    Install the plugins that provide AI capabilities for HR Service Delivery.

2.  Assign roles to admins and users

    Give the right users the roles they need to access and manage Otto features.

3.  \(Optional\) [Configure the HRSD MCP Server Console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/configure-hrsd-mcp-server.md)

    Set up the HRSD MCP server so external AI clients, like Claude, can connect to HRSD tools.

4.  

    Verify that your HR data, such as knowledge articles and cases, is complete and ready before you deploy AI Agents.

5.  [Configure ServiceNow Otto for HRSD skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/customize-nahr-skill.md)

    Turn on the skills your organization needs and adjust their settings.

6.  

    Set up offensiveness detection, prompt injection detection, and sensitive topic filters.

7.  Set up the AI agents and the Galileo plugin:
    -   [Configure HCM AI agents from the HR Service Delivery AI Agent Collection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/configure-hcm-agents.md)
    -   [Configure HR AI voice agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/configure-voice-agents.md)
    -   [Configure ServiceNow Otto for HRSD – Galileo Inside](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/configuring-galileo-inside.md)

-   **[Skill inputs and triggers for ServiceNow Otto for HRSD](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/now-assist-hrsd-skill-inputs.md)**  
Get a quick overview of the skill inputs and triggers for ServiceNow Otto for HR Service Delivery \(HRSD\). By configuring the inputs or triggers for a skill, you can determine how and when a skill is used.
-   **[RCA approvals for ServiceNow Otto for HR Service Delivery \(HRSD\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/run-rca-now-assist-hrsd.md)**  
After you install ServiceNow Otto for HR Service Delivery \(HRSD\), you might encounter Restricted Caller Access \(RCA\) approval messages requesting for an update in the access request.
-   **[Restrict ServiceNow Otto capabilities for employee relations cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/restrict-now-assist-skills-er-cases.md)**  
Restrict the ServiceNow Otto capabilities for your employee relations cases and define the availability.
-   **[Configure ServiceNow Otto for HRSD skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/customize-nahr-skill.md)**  
Learn which AI skills are auto-activated and which require you to activate and configure. Alternatively, you can duplicate a generative AI skill to experiment with skill settings and configure the skill to fit your business needs.
-   **[Configure attachment summary](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/configue-attachment-summary.md)**  
Customize the case summarization skill in ServiceNow Otto for HRSD to include summaries of case attachments.
-   **[Configure resolution notes generation for ServiceNow Otto for HRSD](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/resolution-notes-nacm-config.md)**  
Configure the resolution notes generation skill to create concise summaries of case resolutions and enable agents to use the ServiceNow Otto context menu to elaborate or shorten the notes.
-   **[Configure sensitive topic filters for HR Service Delivery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/config-na-sd-filters.md)**  
Configure sensitive topic filters to manage how ServiceNow Otto responds to sensitive content in conversational experiences.
-   **[Configure Gen AI Virtual Agent for HRSD](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/use-genai-ec.md)**  
Enable your requesters to have a streamlined, conversational experience that is based on generative AI as they submit a catalog item request in Virtual Agent. By offering this generative AI experience, your organization can increase self-service and reduce operating costs.
-   **[Configure the ServiceNow Otto for HRSD Virtual Agent topics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/config-va-topics.md)**  
Complete the configuration steps to enable your employees place requests to the Human Capital Management \(HCM\) system using the ServiceNow Otto for HRSD Virtual Agent topics in Employee Center.
-   **[Configure HCM AI agents from the HR Service Delivery AI Agent Collection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/configure-hcm-agents.md)**  
Enable your employees to place requests to the Human Capital Management \(HCM\) system using the ServiceNow Otto for HR Service Delivery \(HRSD\) agent collection.
-   **[Configure HR AI voice agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/configure-voice-agents.md)**  
Enable employees to complete tasks, resolve issues, and access information through a conversational experience.
-   **[Configure ServiceNow Otto for HRSD – Galileo Inside](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/configuring-galileo-inside.md)**  
Enable users to access functionality and benefits of the ServiceNow Otto for HRSD – Galileo Inside \[sn\_hr\_na\_galileo\] plugin by completing a short installation and configuration process.
-   **[Configure Activity Response Generation for HR Case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/now-assist-hrsd-activity.md)**  
Set up the activity response generation skill in the AI Admin Hub console to enable automated responses in comments and work notes of an HR case.
-   **[Configuring the Now Assist Context Menu for HR Service Delivery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/customize-now-context-hrsd.md)**  
Customize a Now Assist skill so that agents can use the generative AI skills in HR Agent Workspace and Core UI.

**Parent Topic:**[ServiceNow Otto for HR Service Delivery \(HRSD\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/now-assist-for-hrsd/now-assist-hrsd.md)

