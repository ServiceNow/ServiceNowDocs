---
title: Incident service and category prediction and the L1 IT Service Desk AI Specialist
description: The incident service and category prediction capability is used by the L1 IT Service Desk AI Specialist to effectively triage, categorize and resolve incidents.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/inc-prediction-l1-sd-ai-spec.html
release: brazil
topic_type: concept
last_updated: "2026-09-29"
reading_time_minutes: 1
breadcrumb: [Reference, L1 IT Service Desk AI Specialist, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Incident service and category prediction and the L1 IT Service Desk AI Specialist

The incident service and category prediction capability is used by the L1 IT Service Desk AI Specialist to effectively triage, categorize and resolve incidents.

Based on the incident details such as description and short description of an incident record, the capability enables to predict the following incident fields which helps to effectively triage and resolve incidents:

-   Category
-   Subcategory
-   Service
-   Service Offering
-   Configuration Item

The capability also predicts custom choice and reference fields that your organization added to the Incident table. Select these fields in the **Fields to predict** setting. For more information, see [Skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/config-tasks-l1-sd-ai-spec-sow.md).

The incident service and category prediction capability supports the following providers:

-   Now LLM Service
-   AWS Claude
-   Google Gemini
-   Azure OpenAI

## Customize field prediction

Admins can add their own rules to field prediction by implementing the `IncidentL1AISFieldPredictionProvider` extension point in a script include and registering it with an extension instance. A provider can do the following:

-   Narrow the allowed values: Limit the values for a custom choice field, for category and subcategory, and for service, service offering, and configuration item. A provider can also give a custom reference field a list of candidate values. The L1 IT Service Desk AI Specialist doesn't write values outside the allowed values.
-   Add instructions: Add instructions to the prediction prompts for both built-in and custom fields, up to 4,000 characters in total. Instructions can't add values outside the allowed values.
-   Claim a field: Predict a custom field itself. The L1 IT Service Desk AI Specialist still validates the value.

Providers run in extension instance order, and only for incidents where the provider's `handles()` method returns true. If a provider returns an error, the L1 IT Service Desk AI Specialist logs the error, skips that provider, and continues the prediction.

To switch off all providers, create the `sn_itsm_l1_ais.field_prediction_hooks.enabled` system property with the value `false`.

