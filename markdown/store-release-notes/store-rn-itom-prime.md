---
title: ITOM - Prime release notes
description: Version history for the ServiceNow ITOM - Prime application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-itom-prime.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 9
breadcrumb: [ServiceNow Store - IT Operations Management version history release notes, ServiceNow Store version history release notes]
---

# ITOM - Prime release notes

Version history for the ServiceNow® ITOM - Prime application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 1.2.8 - December 2026**
    -   New:
        -   AI Specialist onboarding now allows the use of Observability tools for extending investigations and retrieving data, like impact and RC, from 3rd party sources.
        -   AI Specialist onboarding now notifies admins and managers when required AI skills and agents are turned off. It lists the missing skills and agents and explains how to ask a system administrator to activate them. Actions stay disabled until the skills and agents are activate.
    -   Changed: All AI skills and agents are now turned off by default for new installations.
    -   Fixed:
        -   Fixed the "Closed by AI" alert count \(last 24 hours\) on the AI Specialist card
        -   Alert insights in the Preview panel and Alert Overview now display consistently for Event Management users and team operators
        -   AI Agents for HLA:
            -   Fixed an issue where the AI parser could fail while processing streamed logs in certain attached log formats.
            -   Fixed an issue where the AI parser processed log data slowly for certain log formats.
-   **Version 1.2.6 - November 2026**

    New: AIOps AI Specialist - AIOps Specialist is an AI Worker that takes over the first line of alert operations in ServiceNow Event Management. It triages incoming alerts, investigates probable cause using your CMDB, topology, and operational context, and closes noise so your operators can focus on the incidents that need a human.

-   **Version 1.2.5 - October 2026**
    -   ITOM - Prime provides the following capabilities:
        -   AIOps AI Specialist - controlled availability
        -   AI agents for AIOps - Automate alert triage, impact analysis, and root cause investigation with an AI-driven agentic workflow that transforms manual operator processes, typically 30+ clicks and 15+ minutes, into a streamlined, autonomous flow. The workflow processes incoming IT alerts end-to-end, correlating observability data, analyzing affected services, and identifying probable root causes before an operator touches the alert. Consolidated insights are surfaced through the Express List interface, giving operators immediate visibility into what happened, what's affected, and recommended next steps, enabling faster resolution while keeping humans in control of final decisions.
        -   AI agents for Observability -Helps IT operators assess business andapplication service impact, formulate probablecause theories, and prioritize investigations byanalyzing data from ServiceNow and seamlesslycollaborating with third-party AI agents fromleading APM and observability vendors, including New Relic, Dynatrace, and Kentik.Using natural language, IT operators can understand the blast radius of an alert, pinpoint affected services, assess business impact, formulate probable cause theories, and help track down the right teams to drive towards problem resolution.
        -   AIOps Learning Enhanced Automation Playbooks - Leverages AI-driven insights to mine historical incident data, dynamically prioritize tasks, and generate actionable resolution playbooks. By automating workflows and enhancing knowledge sharing, AIOps Learning Enhanced Automation Playbooks empowers teams to address issues proactively and efficiently. It reduces mean time to resolution \(MTTR\), increases automation coverage, streamlines processes like certificate renewals, and improves team productivity. This ultimately leads to measurable cost savings and operational excellence.
        -   AI agents for HLA- Automate the most complex and time-consuming steps in setting up and operating HLA — mapping business context, classifying log fields, and investigating alerts. Powered by Now Assist, these agents bring AI-driven recommendations directly into HLA workflows, reducing the expertise required to configure the system and helping operators respond to alerts faster and more confidently.
        -   AI agents for SLO - Automates the creation of service level objectives \(SLOs\) based on operational data for services and configuration items \(CIs\), helping teams adopt SLOs faster and improve service reliability.
-   **Version 1.2.2 - September 2026**
    -   ITOM - Prime provides the following capabilities:
        -   AIOps AI Specialist - controlled availability
        -   AI agents for AIOps - Automate alert triage, impact analysis, and root cause investigation with an AI-driven agentic workflow that transforms manual operator processes, typically 30+ clicks and 15+ minutes, into a streamlined, autonomous flow. The workflow processes incoming IT alerts end-to-end, correlating observability data, analyzing affected services, and identifying probable root causes before an operator touches the alert. Consolidated insights are surfaced through the Express List interface, giving operators immediate visibility into what happened, what's affected, and recommended next steps, enabling faster resolution while keeping humans in control of final decisions.
        -   AI agents for Observability -Helps IT operators assess business andapplication service impact, formulate probablecause theories, and prioritize investigations byanalyzing data from ServiceNow and seamlesslycollaborating with third-party AI agents fromleading APM and observability vendors, including New Relic, Dynatrace, and Kentik.Using natural language, IT operators can understand the blast radius of an alert, pinpoint affected services, assess business impact, formulate probable cause theories, and help track down the right teams to drive towards problem resolution.
        -   AIOps Learning Enhanced Automation Playbooks - Leverages AI-driven insights to mine historical incident data, dynamically prioritize tasks, and generate actionable resolution playbooks. By automating workflows and enhancing knowledge sharing, AIOps Learning Enhanced Automation Playbooks empowers teams to address issues proactively and efficiently. It reduces mean time to resolution \(MTTR\), increases automation coverage, streamlines processes like certificate renewals, and improves team productivity. This ultimately leads to measurable cost savings and operational excellence.
        -   AI agents for HLA- Automate the most complex and time-consuming steps in setting up and operating HLA — mapping business context, classifying log fields, and investigating alerts. Powered by Now Assist, these agents bring AI-driven recommendations directly into HLA workflows, reducing the expertise required to configure the system and helping operators respond to alerts faster and more confidently.
        -   AI agents for SLO - Automates the creation of service level objectives \(SLOs\) based on operational data for services and configuration items \(CIs\), helping teams adopt SLOs faster and improve service reliability.
-   **Version 1.2.1 - August 2026**
    -   AIOps AI Specialist - controlled availability
    -   AI agents for AIOps - Automate alert triage, impact analysis, and root cause investigation with an AI-driven agentic workflow that transforms manual operator processes, typically 30+ clicks and 15+ minutes, into a streamlined, autonomous flow. The workflow processes incoming IT alerts end-to-end, correlating observability data, analyzing affected services, and identifying probable root causes before an operator touches the alert. Consolidated insights are surfaced through the Express List interface, giving operators immediate visibility into what happened, what's affected, and recommended next steps, enabling faster resolution while keeping humans in control of final decisions.
    -   AI agents for Observability -Helps IT operators assess business andapplication service impact, formulate probablecause theories, and prioritize investigations byanalyzing data from ServiceNow and seamlesslycollaborating with third-party AI agents fromleading APM and observability vendors, including New Relic, Dynatrace, and Kentik.Using natural language, IT operators can understand the blast radius of an alert, pinpoint affected services, assess business impact, formulate probable cause theories, and help track down the right teams to drive towards problem resolution.
    -   AIOps Learning Enhanced Automation Playbooks - Leverages AI-driven insights to mine historical incident data, dynamically prioritize tasks, and generate actionable resolution playbooks. By automating workflows and enhancing knowledge sharing, AIOps Learning Enhanced Automation Playbooks empowers teams to address issues proactively and efficiently. It reduces mean time to resolution \(MTTR\), increases automation coverage, streamlines processes like certificate renewals, and improves team productivity. This ultimately leads to measurable cost savings and operational excellence.
    -   AI agents for HLA- Automate the most complex and time-consuming steps in setting up and operating HLA — mapping business context, classifying log fields, and investigating alerts. Powered by Now Assist, these agents bring AI-driven recommendations directly into HLA workflows, reducing the expertise required to configure the system and helping operators respond to alerts faster and more confidently.
    -   AI agents for SLO - Automates the creation of service level objectives \(SLOs\) based on operational data for services and configuration items \(CIs\), helping teams adopt SLOs faster and improve service reliability.
-   **Version 1.1.0 - July 2026**
    -   ITOM - Prime provides the following capabilities:
        -   AI agents for AIOps - Automate alert triage, impact analysis, and root cause investigation with an AI-driven agentic workflow that transforms manual operator processes, typically 30+ clicks and 15+ minutes, into a streamlined, autonomous flow. The workflow processes incoming IT alerts end-to-end, correlating observability data, analyzing affected services, and identifying probable root causes before an operator touches the alert. Consolidated insights are surfaced through the Express List interface, giving operators immediate visibility into what happened, what's affected, and recommended next steps, enabling faster resolution while keeping humans in control of final decisions.
        -   AI agents for Observability - Helps IT operators assess business and application service impact, formulate probable cause theories, and prioritize investigations by analyzing data from ServiceNow and seamlessly collaborating with third-party AI agents from leading APM and observability vendors, including New Relic, Dynatrace, and Kentik. Using natural language, IT operators can understand the blast radius of an alert, pinpoint affected services, assess business impact, formulate probable cause theories, and help track down the right teams to drive towards problem resolution.
        -   AIOps Learning Enhanced Automation Playbooks - Leverages AI-driven insights to mine historical incident data, dynamically prioritize tasks, and generate actionable resolution playbooks. By automating workflows and enhancing knowledge sharing, AIOps Learning Enhanced Automation Playbooks empowers teams to address issues proactively and efficiently. It reduces mean time to resolution \(MTTR\), increases automation coverage, streamlines processes like certificate renewals, and improves team productivity. This ultimately leads to measurable cost savings and operational excellence.
        -   AI agents for HLA - Automate the most complex and time-consuming steps in setting up and operating HLA — mapping business context, classifying log fields, and investigating alerts. Powered by Now Assist, these agents bring AI-driven recommendations directly into HLA workflows, reducing the expertise required to configure the system and helping operators respond to alerts faster and more confidently.
        -   AI agents for SLO - Automates the creation of service level objectives \(SLOs\) based on operational data for services and configuration items \(CIs\), helping teams adopt SLOs faster and improve service reliability.
-   **Version 1.0.6 - June 2026**

    See the Now Assist for Platform and AIOps Experience release notes.

-   **Version 1.0.4 - May 2026**

    New: Introducing the ITOM MCP Server, available through the MCP Server console. The ITOM MCP Server enables seamless integration with your ServiceNow instance, allowing you to connect to and manage alerts efficiently. This capability extends to leveraging any third-party AI tool such as Claude, ChatGPT, and others, to retrieve information, perform analysis, investigate, and access additional skills to streamline your workflow.

-   **Version 1.0.3 - April 2026**
    -   ITOM - Prime is the most comprehensive, AI-native IT Operations Management offering, designed to help enterprises move from reactive operations to autonomous, service-aware, and resilient IT. It combines full ITOM visibility, advanced observability, and end-to-end AIOps with built-in generative AI and agentic workflows to proactively prevent outages, accelerate remediation, and continuously improve service reliability.
    -   ITOM - Prime includes everything in ITOM - Advanced and adds full-spectrum AIOps and Service Observability, enabling organizations to automatically discover and map infrastructure and services, correlate events and metrics at scale, and apply AI-driven insights to reduce alert noise, pinpoint root causes, and assess business impact in real time.
    -   With Now Assist for ITOM, Predictive Intelligence, and multiple AI agents embedded across Discovery, Service Mapping, Event Management, and observability, ITOM - Prime empowers IT teams to operate with speed, precision, and confidence—shifting from manual firefighting to self-healing, outcome-driven operations.

**Parent Topic:**[ServiceNow Store - IT Operations Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-itom.md)

