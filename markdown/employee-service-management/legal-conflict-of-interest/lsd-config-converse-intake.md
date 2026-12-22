---
title: Configure AI skill for conversational intake
description: Confirm required applications are installed and activate the Legal Risk Evaluator skill to enable legal users to submit a Conflict of Interest \(COI\) request using the conversational interface of ServiceNow Otto panel in Virtual Agent.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-conflict-of-interest/lsd-config-converse-intake.html
release: australia
product: Legal Conflict of Interest
classification: legal-conflict-of-interest
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 1
keywords: [Now Assist, ServiceNow Otto, generative AI]
breadcrumb: [Configure, Legal Conflict of Interest, Legal Service Delivery Practice Applications, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Configure AI skill for conversational intake

Confirm required applications are installed and activate the Legal Risk Evaluator skill to enable legal users to submit a Conflict of Interest \(COI\) request using the conversational interface of ServiceNow Otto panel in Virtual Agent.

## Before you begin

**Important:** Beginning with the December 2026 release, this generative AI skill is turned OFF by default.

-   Confirm you have installed and configured the following applications for the conversational intake for COI.
    -   ServiceNow Otto in Conversational Catalog Request \(sn\_now\_assist\_cr\)
    -   Catalog Conversational CoverageApp id \(sn\_catalog\_con\_cov\)
-   Confirm AI Search is enabled. For more information, see [Configuring AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/configuring-ais.md).
-   Confirm the ServiceNow Otto panel is turned on. For more information, see [Activate the ServiceNow Otto panel standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/activate-now-assist-panel.md).
-   Confirm ServiceNow Otto in Virtual Agent is configured. For more information, see [.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/conversational-interfaces/configure-now-assist-va.md)
-   To submit conflict of interest request using conversational intake from ServiceNow Otto in Virtual Agent, install and configure Legal Service Delivery - Prime that is a paid application.


Role required: admin

## Procedure

1.  Activate the **Legal Risk Evaluator** skill if it is inactive.

    1.  Navigate to **All** &gt; **Admin Center** &gt; **AI Admin Hub**.

    2.  Select the **AI Skills** tab.

    3.  Navigate to **Employee** &gt; **LSD**.

    4.  On the **Legal Risk Evaluator** skill tile, select **Activate skill**.


**Parent Topic:**[Configure Legal Conflict of Interest](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-conflict-of-interest/legal-coi-administration.md)

