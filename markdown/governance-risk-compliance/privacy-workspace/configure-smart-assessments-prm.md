---
title: Configuring smart assessments for Privacy Management
description: Configuring smart assessments involves two records. First, you publish a smart assessment template that holds the questionnaire and the automations. Then, you create an assessment template configuration that controls how the assessment appears to privacy users.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/privacy-workspace/configure-smart-assessments-prm.html
release: brazil
product: Privacy Workspace
classification: privacy-workspace
topic_type: concept
last_updated: "2026-11-22"
reading_time_minutes: 3
keywords: [smart assessment, assessment template configuration, Smart Assessment Engine, privacy assessment]
breadcrumb: [Configure, Privacy Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Configuring smart assessments for Privacy Management

Configuring smart assessments involves two records. First, you publish a smart assessment template that holds the questionnaire and the automations. Then, you create an assessment template configuration that controls how the assessment appears to privacy users.

## Smart assessment template

Create the smart assessment template in the Assessment Workspace. The template holds the questionnaire, the response options, and the automation rules that create and update the processing activity from the responses.

A template can be used to send a privacy assessment when all of these conditions are met.

-   The template **Purpose** field is set to **Privacy category**.
-   The template is published.
-   The template is not retired.
-   The template assessment targets are one of these pairs:
    -   **Entity** and **Privacy assessment**, for a screening assessment.
    -   **Privacy assessment** and **Processing activity**, for any other kind of privacy assessment.

The assessment targets determine where the assessment can be sent from. A template that targets an entity is sent from an entity, and a template that targets a processing activity is sent from a processing activity.

**Note:** Only screening assessment should be done from entities. Other assessments must be done from a processing activity.

## Assessment template configuration

Create the assessment template configuration in the Privacy Workspace. The configuration controls how a published smart assessment template appears to privacy users.

-   Identifies the template as either a screening assessment or an impact assessment.
-   Holds the description that responders read when they open the assessment.
-   Sets which sections the assessment contains.

You can create a configuration only for a published template that no active configuration record already points to.

## Order of configuration

Configure smart assessments in this order.

1.  Verify that the `sn_privacy.enable_smart_assessment` property is set to `true`. The property is active by default when you install the Privacy Management plugin.
2.  Create and publish a smart assessment template in the Assessment Workspace. For more information, see [Create a privacy assessment template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/create-a-smart-assessment-template.md).
3.  Create an assessment template configuration for that template in the Privacy Workspace. For more information, see [Configure smart assessment templates for screening assessments](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/configure-a-smart-assessment-template.md).
4.  Add automations to the template so that responses automatically create the processing activity and map information objects, controls, and risks to it. For more information, see [Add automations to a privacy assessment template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/add-automations-to-assessment-template.md).

-   **[Migrate from classic assessments to a smart assessments](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/migrate-classic-privacy-asmt-template.md)**  
Convert a classic Privacy Management assessment metric type into a Smart Assessment Engine \(SAE\) template.
-   **[Create a privacy assessment template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/create-a-smart-assessment-template.md)**  
Create a smart assessment template to hold the questionnaire that responders complete. Publish the template so that you can use it for privacy screening or impact assessments.
-   **[Update a privacy assessment template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/create-new-smart-asmt-version.md)**  
Publish a new version of a smart assessment template to revise its questionnaire, response options, or automations. Each version maintains a change history of templates used in privacy screening, impact, and breach assessments.
-   **[Add automations to a privacy assessment template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/add-automations-to-assessment-template.md)**  
Add automations to a privacy assessment template so that responses automatically create a processing activity and map information objects, controls, and risks to it.
-   **[Configure smart assessment templates for screening assessments](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/configure-a-smart-assessment-template.md)**  
Create an assessment template configuration to define how a published screening template is classified and presented to responders. Privacy analysts can send screening assessments only after this configuration exists.
-   **[Configure smart assessment templates for impact assessments](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/configure-smart-assessment-template-for-impact-assessment.md)**  
Create an assessment template configuration to define how a published impact template is classified and presented to responders. Privacy analysts can send impact assessments only after this configuration exists.

**Parent Topic:**[Configuring Privacy Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/configure-privacy-mgmt.md)

