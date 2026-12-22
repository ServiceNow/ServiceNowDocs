---
title: Using smart assessments in Privacy Management
description: Send a screening assessment to find out whether an entity processes personal data, and send an impact assessment to evaluate how a processing activity handles that data. A responder completes the assessment and a privacy analyst reviews the responses.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/privacy-workspace/use-smart-assessments-prm.html
release: brazil
product: Privacy Workspace
classification: privacy-workspace
topic_type: concept
last_updated: "2026-11-22"
reading_time_minutes: 5
keywords: [smart assessment, privacy screening assessment, privacy impact assessment, privacy assessment]
breadcrumb: [Use, Privacy Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Using smart assessments in Privacy Management

Send a screening assessment to find out whether an entity processes personal data, and send an impact assessment to evaluate how a processing activity handles that data. A responder completes the assessment and a privacy analyst reviews the responses.

## Screening and impact assessments

Two assessment classifications are provided with Privacy Management, and each one answers a different question.

-   **Privacy Screening Assessment**

    A screening assessment establishes whether an entity processes personal data. You can send the privacy screening assessments in the following ways:

    -   From the entity record only when a processing activity is not available.
    -   From the entities related list in entity types.
    When you initiate privacy screening assessments for entities, processing activities are created based on the responses submitted by the entity owners.

    **Note:** The processing activity creation rules can be configured based on the screening assessment responses.

    After a processing activity is created, based on the assessment configurations, the following events occur:

    1.  The necessary information objects are mapped to the processing activity record. To understand more about information objects and their uses, see [Information objects](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/information-objects.md).
    2.  The necessary controls are mapped to the processing activity record.
    3.  Critical assessment responses such as the purpose of the processing activity, data subject type and so on are copied over to the processing activity record.
    **Note:** If you accidentally send an assessment and the assessment is not completed, you can cancel the assessment.

-   **Privacy Impact Assessment**

    When processing activity records are identified, to understand how a processing activity is processing personal information, privacy impact assessments \(PIA\) are sent. You can trigger PIAs from a single processing activity record. For more information, see [Send a privacy assessment from a processing activity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/send-privacy-asmt-from-pa.md). Alternatively, you can send privacy impact assessments to multiple processing activities, using the Entity type capability or from the processing activity list view. For more information on how to send an assessment to multiple entities, see [Send a privacy assessment to multiple entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/send-privacy-assessment.md).

    Templates for an impact assessment are available only from a processing activity, so a processing activity must exist before you can send one.


For an explanation of what each assessment collects and which template sections it uses, see [Smart assessments in Privacy Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/smart-assessments-in-privacy-management.md). For classic assessment setup, see [Classic assessments in Privacy Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/privacy-impact-assessments.md).

## How an assessment task progresses

A screening assessment and an impact assessment follow the same life cycle. The screening assessment produces the processing activity, and the impact assessment then evaluates it.

\[Omitted image "prm-asmt-task-lifecycle.png"\] Alt text: The lifecycle of a privacy assessment task

Each assessment moves through the following states.

1.  You send the assessment to a responder, which moves the privacy assessment task from Draft state to the Assigned state.
2.  The responder starts the assessment, which moves it to Work in progress.
3.  The responder submits the completed assessment, which moves it to Review.
4.  A privacy analyst reviews the responses, and then marks it as Closed complete. For more information, see [Respond to a privacy screening assessment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/respond-to-privacy-assmnt.md) and [Respond to privacy impact assessment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/respond-to-a-privacy-smart-assessment.md).

    **Note:** To close an assessment, you need write access to the processing activity or to the entity that the assessment was sent from, or you must be the reviewer on the assessment.


After marking an assessment as complete, automations create the processing activity, and maps information objects, control objectives, and risk statements to it. For more information, see [Add automations to a privacy assessment template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/add-automations-to-assessment-template.md).

Two behaviors apply across the whole lifecycle.

-   **Responder sections are fixed when you send the assessment**

    The sections that the responder sees are taken from the assessment template configuration record at the moment the privacy assessment is created. Changing the configuration record afterward does not change an assessment that is already in progress. Send a new assessment to apply the change.

-   **Information objects are replaced or added at closure**

    When you close an assessment whose template includes the Data element subsection, the information objects from the responses replace the ones already on the processing activity. When the template does not include that subsection, the information objects from the responses are added to the ones already on the processing activity. This difference matters when you send a second assessment for the same processing activity.


-   **[Initiating privacy assessments for entities and processing activities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/trigger-privacy-assessmt-on-entities.md)**  
To discover whether a business process or an application is processing personal data, you can use privacy screening assessments. To regularly assess how processing activities are processing personal data, you can use privacy assessments such as privacy impact assessment \(PIA\).
-   **[Respond to a privacy screening assessment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/respond-to-privacy-assmnt.md)**  
As an entity owner or a processing activity key stakeholder, respond to the privacy assessment that is initiated by the privacy lead.
-   **[Respond to privacy impact assessment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/respond-to-a-privacy-smart-assessment.md)**  
Respond to an impact assessment to help privacy teams understand the potential privacy risks and their mitigation measures.
-   **[Review a privacy assessment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/review-a-privacy-assessment.md)**  
Review a privacy assessment after the business user submits it. You can either close the assessment after a review or request a revision if you determine that the assessment requires more information.

**Parent Topic:**[Using Privacy Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/using-privacy-mgmt.md)

