---
title: Associate AI systems with demands
description: Add and manage AI system associations directly from the AI Associations tab in Demand Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/demand-management/associate-ai-systems-with-demands.html
release: brazil
product: Demand Management
classification: demand-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Use, Demand Management, Project Portfolio Management, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Associate AI systems with demands

Add and manage AI system associations directly from the **AI Associations** tab in Demand Management.

## Before you begin

-   The Control Tower Core plugin must be installed.
-   Role required:
    -   To associate AI systems: it\_demand\_user, it\_demand\_manager
    -   To create AI systems: sn\_ai\_governance\_ai\_steward

## About this task

You can select the impacted AI systems for the demand.

If the required AI systems aren’t available, you can create AI systems using the **Create AI System** related link directly within the demand workflow. This link is available if the Control Tower plug-in is installed and the investment type of the demand is set to artificial intelligence. You’re navigated to the Control Tower to create the AI system. The created AI system is then available for selection in the **Impacted AI Systems** list on the demand form.

## Procedure

1.  Access the demand form in one of the following ways.

    -   Navigate to **All** &gt; **Demand** &gt; **Demands** &gt; **Create New**.
    -   Navigate to **All** &gt; **Demand** &gt; **Demands** &gt; **All** and select a demand.
2.  Navigate to the **AI Associations** section of the demand form and fill in the fields.\[Omitted image "ai-associations-classic-dmn.png"\] Alt text: AI Associations tab in a demand form.

    |Field|Description|
    |-----|-----------|
    |Product|Product or system that the demand relates to.|
    |Impacted AI systems|Impacted AI systems associated with the demand. You can select existing AI systems from the list or remove systems that are no longer relevant.|

3.  Save the demand by selecting **Save**.

4.  Select the **Create AI System** related link to create an AI system in the Control Tower.

    **Note:** This related link is available for users with the sn\_ai\_governance\_ai\_steward role.

    For more information on creating AI systems, see [Create AI system assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-ai-system-assets.md).


**Parent Topic:**[Use Demand Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/demand-management/r_UsingDemandManagement.md)

**Related topics**  


[Assess demands]()

[Create a demand]()

[Identify similar records using AI]()

[Summarize demands with the demand summarization skill]()

[View demands]()

[Add details to demands]()

[RIDACs records for a demand]()

[Reset a demand to Draft state]()

[Delete demands]()

[Move and resize a demand]()

[Train the similarity solution for Demand Management to find similar demands]()

[PPM PIWB template - Find similar demands]()

[Work with demands in Employee Slate]()

