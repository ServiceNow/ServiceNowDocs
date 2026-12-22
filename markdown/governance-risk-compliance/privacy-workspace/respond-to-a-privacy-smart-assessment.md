---
title: Respond to privacy impact assessment
description: Respond to an impact assessment to help privacy teams understand the potential privacy risks and their mitigation measures.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/privacy-workspace/respond-to-a-privacy-smart-assessment.html
release: brazil
product: Privacy Workspace
classification: privacy-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Use smart assessments, Use, Privacy Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Respond to privacy impact assessment

Respond to an impact assessment to help privacy teams understand the potential privacy risks and their mitigation measures.

## Before you begin

Role required: sn\_privacy.assessment\_responder, sn\_privacy.business\_user

## About this task

A screening assessment is the first assessment that is sent to any responder to determine if the privacy teams need to be aware of any application that processes personal data. If there is personal data involved, then an impact assessment is sent to the key stakeholders. While the screening assessment only has the **Questionnaire** section, the impact assessment has two sections: **Personal data** and **Questionnaire**. Under the Personal data section, you find the following sections:

-   **Data elements**: This section displays the information object categories and each information object that belongs to that category. Based on the template configuration, you can view either all information object categories or only the selected ones.
-   **Data subjects types**: In this section, you add the data subjects types whose personal data is involved in the processing activity.
-   **Hierarchy**: In this section, you specify the source and the destination of data. By adding new relationships to a hierarchy, you define how data flows across related entities and their corresponding locations.
-   **Legal basis**: In this section, you document the lawful basis for processing each data element, the operations that your processing activity performs on it, and the nodes that the data moves between.

Because the assessments use the Smart Assessment Engine, the responders can see the detailed description of each question and the guidance that helps the responder in answering the questions.

## Procedure

1.  Navigate to **All** &gt; **Self-Service** &gt; **Employee Center**.

2.  On the Employee Center home page, select **GRC tasks**.

3.  Navigate to **Tasks** &gt; **My pending tasks** &gt; **Privacy assessments**.

4.  Select the privacy impact assessment you want to take.

    The assessment opens in the Assessment Workspace.

5.  To take the assessment, select **Start**.

6.  To reassign the assessment, select **Reassign**.

    You can only reassign the assessment to a user who has the privilege to respond to an assessment and is a key stakeholder. For more information, see [Add key stakeholders to a processing activity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/add-stakeholders-to-a-pa.md).

7.  On the **Personal data** section, provide the responses for the following sections.

    1.  In the **Data elements** section, select all applicable data elements, then select **Next**.

    2.  In the **Data subject types** section, add impacted data subject types.

        Only the data subjects you add here are available for selection while creating a new hierarchy relationship. For steps, see [Add data subject type to privacy impact assessment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/add-data-subject-type-to-pia.md).

    3.  In the **Hierarchy** section, create new relationships.

        For detailed description of the relationship forms, see [Hierarchy relationship forms in Privacy Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/new-relationship-forms.md).

    4.  In the **Legal basis** section, document the lawful basis for processing each data element.

        It lists one row for each data element that you selected in the **Data elements** section. For detailed description of the legal basis fields, see [Legal basis fields in Privacy Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/legal-basis-asmt.md).

8.  Select **Move to questionnaire**, and fill in your responses.

9.  Select **Submit**.

10. In the Submit dialog box, mark your confirmation, and select **Submit**.

11. To view your responses after submission, on the assessment page, select **View**.


## Result

After an assessment is submitted, the privacy team receives a notification about the assessment submission. The team can then choose to either act on it or reject it based on their analysis. To understand analyst actions on a privacy assessment, see [Review a privacy assessment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/review-a-privacy-assessment.md).

-   **[Add data subject type to privacy impact assessment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/add-data-subject-type-to-pia.md)**  
Add data subject types to privacy impact assessment from the Employee Center.
-   **[Hierarchy relationship forms in Privacy Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/new-relationship-forms.md)**  
When you create a new hierarchy relationship in Privacy Management, you first define how a node is related to another, and then provide details for each related node.
-   **[Legal basis fields in Privacy Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/legal-basis-asmt.md)**  
Complete the entires for each data element in the Legal basis section of a privacy impact assessment. Mark the lawful basis for processing a data element, the operations performed on it, and the nodes that it moves between.

**Parent Topic:**[Using smart assessments in Privacy Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/use-smart-assessments-prm.md)

