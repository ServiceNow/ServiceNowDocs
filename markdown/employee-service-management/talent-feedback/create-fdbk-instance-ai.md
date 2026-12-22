---
title: View survey instance
description: A survey instance represents one questionnaire assigned to one user. You view an instance to verify that survey instances were created, to check the state of a survey instance, or to reassign a survey instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/talent-feedback/create-fdbk-instance-ai.html
release: brazil
product: Talent Feedback
classification: talent-feedback
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Using Employee feedback collection AI agent, Using Talent Feedback, Talent Feedback, Growth Experiences, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# View survey instance

A survey instance represents one questionnaire assigned to one user. You view an instance to verify that survey instances were created, to check the state of a survey instance, or to reassign a survey instance.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **Survey** &gt; **Survey Instances**.

    The following sub-modules are available based on the state of the instances:

    -   **Ready to take**: Displays survey instances that are ready to be taken by the user. By default, these instances are sorted in ascending order by the **Number** field.
    -   **In progress**: Displays survey instances that are in progress. By default, these instances are sorted in ascending order by the **Number** field.
    -   **Completed**: Displays survey instances that are complete. By default, these instances are sorted in descending order by the **Taken on** field.
    -   **Cancelled**: Displays survey instances that are cancelled. By default, these instances are sorted in ascending order by the **Number** field.
    -   **All**: Displays survey instances in all states. By default, these instances are sorted in ascending order by the **Number** field.
2.  Open a survey instance from the required sub-module.

    By default, you can view the following fields in the [Survey Instance form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/survey-instance-form.md) for all sub-modules other than **Completed**.

    -   **Number**
    -   **Metric type**
    -   **Due date**
    -   **Taken on**
    -   **Assigned to**
    **Note:**

    -   When you open an instance in the **Completed** sub-module, you are redirected to the User's Response page.
    -   Each survey instance is stored as a record on the Assessment Instance \[asmt\_assessment\_instance\] table with a modified view for survey use.

