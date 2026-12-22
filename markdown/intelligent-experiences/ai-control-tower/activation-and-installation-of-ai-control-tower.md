---
title: Activation and installation of Super Intelligence Control Tower
description: The following section provides an order of installing the applications and their dependent plug-ins.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/ai-control-tower/activation-and-installation-of-ai-control-tower.html
release: brazil
product: AI Control Tower
classification: ai-control-tower
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [Now Assist, generative AI, installation, activation, plugins, Control Tower]
breadcrumb: [Configuring \(legacy\), Super Intelligence Control Tower \(legacy\), Establishing AI governance, Enable AI Experiences]
---

# Activation and installation of Super Intelligence Control Tower

The following section provides an order of installing the applications and their dependent plug-ins.

## Installation overview

Installing **Control Tower \(sn\_aict\)**, the dependent plug-ins are installed in the following order:

1.  Super Intelligence Control Tower Core- This combines AI assets and controls in a central hub, ensuring comprehensive governance and management.
2.  AI Asset management- The ability to collect information, track changes and manage lifecycle of AI artifacts like AI systems, models, datasets, prompts etc.
3.  AI Risk and Compliance management- It is a comprehensive framework that facilitates end-to-end lifecycle management of AI risks. It supports activities such as risk classification of AI assets, mapping to regulatory authority documents, continuous monitoring, and policy compliance to ensure responsible and accountable AI usage.
4.  AI Case management- This module enables tracking, triaging, and resolution of incidents or inquiries related to AI systems. It provides a structured case handling mechanism for AI stewards, compliance officers, and stakeholders to manage AI-related exceptions, investigations, and operational events efficiently.
5.  AI Risk and Compliance integration with Control Tower- It establishes a seamless connection between AI Risk and Compliance and the Control Tower workspace. This integration ensures unified visibility into AI governance activities, allowing users to monitor risk postures, compliance statuses, and case workflows directly within the Control Tower interface for a centralized oversight experience.
6.  AI Risk and Compliance content \(optional\)- Provides customers to ensure compliance with the applicable laws, regulations, directives and/ or standards and that any content provided in the product is accurate and up to date. Customer acknowledges that the content provided with the product is for ease of use and it is Customer’s responsibility to replace the content with the applicable laws, regulations, directives and/ or standards at its own discretion.
7.  Control Tower- Provides a single, consolidated view of all enterprise AI assets and their relationships, empowering organizations with enhanced integration, governance, and operational efficiency.

<table id="table_r1n_cvq_wfc"><thead><tr><th>

Application

</th><th>

Dependent plug-in

</th></tr></thead><tbody><tr><td>

Super Intelligence Control Tower Core

</td><td>

Data Foundation Model \(sn\_cmdb\_foundation:1.1.0\)

</td></tr><tr><td>

AI Risk and Compliance management

</td><td>

-   Super Intelligence Control Tower Core \(sn\_ai\_governance:4.0.2\)
-   GRC Feature roles \(sn\_grc\_ftr\_role:21.0.1\)
-   GRC: Common workspace elements \(sn\_grc\_workspace:21.0.4\)
-   GRC: Policy and Compliance management \(sn\_compliance:21.0.2\)
-   Post assessment actions for Smart assessments \(sn\_smart\_imp\_auto:20.1.0\)
-   GRC: Risk management \(sn\_risk:21.0.2\)
-   Regulatory agency library \(sn\_reg\_body\_mgmt:21.0.0\)
-   Smart assessment core \(sn\_smart\_asmt:21.0.1\)
-   Smart assessment connected \(sn\_smart\_asmt\_conn:21.0.1\)
-   Smart assessment designer \(sn\_smart\_asmt\_desg:21.0.3\)

</td></tr><tr><td>

AI Risk and Compliance integration with Control Tower

</td><td>

-   AI Case Management \(sn\_ai\_case\_mgmt:21.0.1\)
-   AI Risk and Compliance management \(sn\_grc\_ai\_gov:21.0.1\)
-   GRC: Advanced Risk \(sn\_risk\_advanced:21.0.2\)

</td></tr><tr><td>

Control Tower

</td><td>

-   AI Asset Management \(sn\_ai\_asset\_mgmt: 2.0.0\)
-   Super Intelligence Control Tower Core \(sn\_ai\_governance:4.0.2\)
-   AI Risk and Compliance integration with Control Tower \(sn\_grc\_ai\_irm\_intg:21.0.1\)
-   Engagement dashboard for Control Tower \(sn\_ai\_engagement:2.1.6\)
-   Value dashboard for Control Tower \(sn\_ai\_value:2.1.6\)
-   AI Discovery \(sn\_ai\_disc:1.0.4\)

</td></tr><tr><td>

Control Tower for Now Assist 1.01

</td><td>

Gen AI Controller \(sn\_generative.ai 11.0.9\)

</td></tr></tbody>
</table>When the dependent plug-ins are active, you can look for Control Tower application in the ServiceNow store, and download the application when available.

For more information about downloading any application from ServiceNow store, see [Download any application from ServiceNow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/download-app-first-time.md)

