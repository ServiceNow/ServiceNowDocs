---
title: Using latest assessment template for conducting BIAs
description: Beginning with the Yokohama release, you can use the latest assessment template for conducting a Business Impact Analysis \(BIA\). The BIA template is now integrated with the Smart Assessment Engine, enabling you to use the Smart Assessment along with the legacy assessment.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/using-smart-asmt-template.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 9
breadcrumb: [Structured workflows for BIAs, Manage, Business Continuity Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Using latest assessment template for conducting BIAs

Beginning with the Yokohama release, you can use the latest assessment template for conducting a Business Impact Analysis \(BIA\). The BIA template is now integrated with the Smart Assessment Engine, enabling you to use the Smart Assessment along with the legacy assessment.

## Integrating BIA with the Smart Assessment Engine

Integrating business impact analysis \(BIA\) with the Smart Assessment Engine allows you to configure impact analysis assessments with various question types. You can set up multiple impact assessment templates for a single BIA. You can calculate metrics such as Recovery Time Objective \(RTO\), Recovery Point Objective \(RPO\), Recovery Tier \(RT\), and Maximum tolerable period of disruption \(MTPD\) based on user responses.

A BIA created with the Smart Assessment template includes Smart Assessment instances in the assessment section. The assessment template introduced with the Smart Assessment Engine allows you to create various question types. You can automate responses from existing data sources. BCM users can complete the assessment. Upon submission, the automation set up by BCM administrators updates impact analysis data based on the defined configuration. This data includes recovery time objective \(RTO\), recovery point objective \(RPO\), recovery tier, or maximum tolerable downtime.

## Synchronizing collaborators linked to SAE records in BIA

Starting with BCM core version 12.x.x, when you create a business impact analysis \(BIA\) that uses the Smart Assessment Engine, the BIA owner and contributors are automatically synchronized with the linked Smart Assessment instance.

-   The BIA owner is set as the **Assigned to** user on the Smart Assessment. If you change the BIA owner, the **Assigned to** user on the assessment is updated accordingly.
-   Contributors that you add to the BIA are added to the Smart Assessment contributor list. A contributor who holds an appropriate BIA role can open and complete the assessment.
-   If you remove a contributor from the BIA, that contributor is also removed from the Smart Assessment.

**Note:** Synchronization of the contributor list requires the Smart Assessment Collaboration \(sn\_smart\_collab\) plugin. If the plugin isn't installed, contributors aren't synchronized and can't open the assessment.

When a BIA is owned by a group only and has no individual owner, the Smart Assessment is assigned to the manager of the owner group. If the group has no manager, the assessment is assigned to the first member of the group. If the group has no members, the Smart Assessment isn't created.

## Components used for the integration

For BIA integration with the Smart Assessment Engine, these BCM components are used:

-   BCM core
-   BIA
-   Smart Assessment Engine

## Workflow for integrating BIA with the Smart Assessment Engine

The ServiceNow® Smart Assessment Engine \(SAE\) application helps you to reduce the manual burden and costs of your assessment processes through automation.

You can create the assessment templates and add instructions, questions, and reference information by using the template designer in the Smart Assessment Engine application.

The Smart Assessment Engine uses the rule engine, where the rules are based on user responses. You can fill one assessment template \(only one assessment for RTO, RPO, and RT\) or multiple assessment templates \(one for each RTO, RPO, and RT\).

The workflow for integrating BIA with the Smart Assessment Engine is shown in the illustration.

\[Omitted image "bia-sae-workflow.png"\] Alt text: Workflow diagram for BIA Smart Assessment Engine integration showing decision tree.

## Configuring BIA templates

You can configure the BIA template with the legacy or Smart Assessment. The legacy assessment shows only drop-down questions. The Smart Assessment enables multiple question types and configures RTO, RPO, and recovery tier calculations based on the responses to the questionnaire. For more information, see [Setup for a business impact analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/bcm-admin-tasks.md).

## Managing life cycle of Smart Assessment templates in BIAs

BIAs that use Smart Assessment templates inherit the template life cycle controls provided by the Smart Assessment Engine. As BIA requirements evolve, BCM administrators can update an existing published impact assessment template using one of these approaches:

-   **Versioning**

    Versioning allows template managers to make additions or modifications to an existing published template. Changes affect only future assessments.

    Version history: Every published version is maintained for traceability. Each version is time-stamped and user-attributed.

    When a new version is published, it completes the following actions:

    -   The previous published version moves to the retired state.
    -   In-progress assessments are cancelled or retained as open, based on the **Assessment handling on version retirement** configuration on the template category.
    -   Completed and cancelled assessments are unaffected.
    -   Future assessments are triggered from the new version of the template.
    Impact on Copy Response and reporting: When a new version is published, responses are copied from the previous version and reporting is unaffected if no structural changes were made to questions. Structural changes include modifications to question type, label, choice labels, or multi-select settings, moving questions across sections, or changing reference tables on reference questions.

    Impact on Post Assessment Actions: When a new version is published, a copy of the existing Post Assessment Actions is created in Draft state. It must be reviewed and published before the new version becomes fully operational. Post Assessment Actions execute based on the template version from which the assessment was triggered. Assessments from earlier versions continue to follow the Post Assessment Actions of those versions.

-   **Quick edit**

    Quick edit allows template managers to make minor, non-contextual corrections to published template questions—such as fixing typos, correcting grammar, or improving clarity—without creating a new version. Changes take effect immediately across past, in-progress, and future assessments, with no impact to question meaning, scoring, or logic.

    Every quick edit is logged at the template level, time-stamped, and user-attributed, making all changes fully traceable for audit and governance purposes. Template managers are accountable for ensuring that quick edits preserve the original context and intent of the question. Quick edit is optional and can be enabled or disabled at the template category level.

    For more information, see [Quick edit for published templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/smart-assessment-engine/quick-edit-for-published-templates.md).

-   **When to use quick edit vs. versioning**

    Use quick edit when the meaning or context of a question does not change — that is, when the edit has no impact on how a respondent would answer. Use versioning when the change affects the meaning or context of a question in a way that could change the answer.

    |Aspect|Quick edit|New version|
    |------|----------|-----------|
    |Purpose|Correction|Functional change|
    |Context impact|No|Yes|
    |New version created|No|Yes|
    |Impacts existing assessments|Yes|No|


## Roles and responsibilities

The roles and responsibilities for the Smart Assessment template are listed in the table.

<table id="table_cd2_5cd_ydc"><thead><tr><th>

Roles

</th><th>

Responsibilities

</th><th>

Contains roles

</th></tr></thead><tbody><tr><td>

Administrator \[admin\]

</td><td>

System administrator role that can set up the flow to update the BIA record based on the rules inside the Smart Assessment template.

</td><td>

 

</td></tr><tr><td>

BCM administrator \[sn\_bcm.admin\]

</td><td>

BCM administrator role that can perform these tasks:-   Read and write the Smart Assessment template.
-   Configure the BIA template.
-   Configure rules inside the Smart Assessment template.

</td><td>

-   \[sn\_smart\_asmt.template\_manager\]: Provides access to create a Smart Assessment template.
-   \[sn\_smart\_imp\_auto.automation\_creator\]: Contains the Smart Assessment impact automation creator role.

</td></tr><tr><td>

BCM core\_viewer \[sn\_bcm.core\_viewer\]

</td><td>

BCM core viewer role that can read the Smart Assessment template.

</td><td>

-   \[sn\_smart\_asmt.assessment\_reader\]: Contains a Smart Assessment reader role to give read access to Smart Assessment instance.
-   \[sn\_smart\_imp\_auto.automation\_reader\]: Contains a Smart Assessment impact automation reader role.
-   \[sn\_smart\_asmt.template\_reader\]: Contains a Smart Assessment template reader role.

</td></tr><tr><td>

BCM Program Manager \[sn\_bcm.program\_manager\]

</td><td>

BCM Program Manager

</td><td>

-   \[sn\_smart\_asmt.actor\]: Contains the Smart Assessment actor role to provide update access to the Smart Assessment instance.
-   \[sn\_smart\_asmt.reassign\]: Contains the Smart Assessment reassign role.

</td></tr><tr><td>

BCM Contributor \[sn\_bcm.contributor\]

</td><td>

BCM Contributor

</td><td>

-   \[sn\_smart\_asmt.actor\]: Contains a Smart Assessment actor role to give update access to Smart Assessment instance.
-   \[sn\_smart\_asmt.reassign\]: Contains the Smart Assessment reassign role.

</td></tr><tr><td>

BCM Planner \[sn\_bcm.planner\]

</td><td>

BCM Planner

</td><td>

-   \[sn\_smart\_asmt.actor\]: Contains a Smart Assessment actor role to give update access to Smart Assessment instance.
-   \[sn\_smart\_asmt.reassign\]: Contains the Smart Assessment reassign role.

</td></tr></tbody>
</table>**Note:** Smart Assessment template category: The category for the BIA is created for the Smart Assessment Engine. The BCM core\_viewer \[sn\_bcm.core\_viewer\] role is assigned in the Smart Assessment template category for the BIA.

<table id="table_zg3_ldd_ydc"><thead><tr><th>

Roles

</th><th>

Responsibilities

</th></tr></thead><tbody><tr><td>

BIA viewer \[sn\_bia.viewer\]

</td><td>

BIA viewer role that can read the assessment.

</td></tr><tr><td>

BIA contributor \[sn\_bia.contributor\]

</td><td>

BIA contributor role that can perform the tasks:-   Can read the assessment \(if you are in the contributor list of the BIA\).
-   Can take the assessment \(if you are in the contributor list of the BIA and the BIA is in the **Draft**, **In review**, and **Returned** state\).

</td></tr><tr><td>

BIA planner \[sn\_bia.planner\]

</td><td>

BIA planner role that can perform the tasks:-   Can read the assessment \(if you are the owner of the BIA\).
-   Can take the assessment \(if you are the owner of the BIA and the BIA is in the **Draft**, **In review**, and **Returned** state\).

</td></tr><tr><td>

BIA manager \[sn\_bia.manager\]

</td><td>

BIA manager role that can perform the tasks:-   Can read the assessment.
-   Can respond to the assessment when the BIA is in the **Draft**, **In review**, or **Returned** state.

</td></tr></tbody>
</table>## UI actions

The UI actions used for performing the Smart Assessment are listed in the table.

|Roles|Responsibilities|
|-----|----------------|
|**Open assessment**|Action to open the assessment. The BIA viewer, BIA contributor, BIA planner, and BIA manager can read the impact analysis and they can also view the **Open assessment** UI action. This UI action redirects you to the Smart Assessment page in read-only mode.|
|**Edit assessment**|Action to edit the assessment. The BIA planner, BIA contributor, and BIA manager can write the impact analysis and they can also view the **Edit assessment** UI action. This UI action redirects you to the Smart Assessment page in edit mode.|

## UI page with the Smart Assessment component for an assessment instance

The UI page containing only the Smart Assessment component is created in the BCM core application and it can be accessed by the BCM Workspace users. This page allows users to open the Smart Assessment in read-only or edit mode.

## User experience

-   BCM administrators can configure the Smart Assessment template from the Business Continuity Workspace.
-   You can view the Smart Assessment instance card in the assessment list from the **Assessments** tab in the BIA, if the BIA template is configured to use the Smart Assessment template.
-   For the Smart Assessment instance card, you can either view both **Edit assessment** and **Open assessment**, or only the **Open assessment** button based on your role.
-   The **Open assessment** action opens the Smart Assessment page for you to read the responses.
-   The **Edit assessment** action opens the Smart Assessment page for you to edit the responses.

**Parent Topic:**[Structured workflows for BIAs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/bia-tasks-performed-by-bia-owner.md)

