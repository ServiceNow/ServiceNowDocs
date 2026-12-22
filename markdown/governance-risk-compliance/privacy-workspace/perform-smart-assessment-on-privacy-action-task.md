---
title: Perform smart assessment on privacy action task
description: Use the Tasks page on the Employee Center for a consolidated view of all your privacy tasks, including all assessments.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/privacy-workspace/perform-smart-assessment-on-privacy-action-task.html
release: brazil
product: Privacy Workspace
classification: privacy-workspace
topic_type: task
last_updated: "2026-12-03"
reading_time_minutes: 1
keywords: [smart assessment, privacy action task, assessment responder]
breadcrumb: [Use, Privacy Case Management, Privacy Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Perform smart assessment on privacy action task

Use the **Tasks** page on the Employee Center for a consolidated view of all your privacy tasks, including all assessments.

## Before you begin

-   The **sn\_grc\_case\_mgmt.enable\_smart\_assessments** system property must be enabled.
-   The assessment template must be published.

Role required: sn\_privacy\_case.privacy\_case\_business\_user

## About this task

When a privacy case action task moves from **Draft** to **Assigned** state, an assessment is initiated. When you perform smart assessment that is of type **Assessment**, the smart assessment appears on the unified tasks page, in Privacy Case Management. The tasks that appear in the Employee Center are unique to the logged in user and therefore can complete all assigned tasks. If you're not the rightful responder of the assessment, you can reassign the assessment to the correct responder.

## Procedure

1.  Navigate to **All** &gt; **Employee Center** &gt; **GRC Tasks** &gt; **My to-dos** &gt; **Open** &gt; **My pending tasks** &gt; **Action tasks**.

2.  Select the action task you want to assess.

3.  Select **Start**.

4.  Respond to the questionnaire.

    You can view detailed guidance for each question on the right hand side of the screen. The guidance helps you in responding to the questions.

5.  Select **Submit**.

6.  On the success dialog box, select **OK**.

7.  After you submit the assessment, to view the assessment, select **View**.


## Result

After the assessment is submitted, the state of the assessment gets updated to **Review** and the status of the assessment is set to **Completed**. A privacy case analyst reviews the assessment and updates the state of the assessment to **Close Complete**.

**Parent Topic:**[Using Privacy Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/using-pcm.md)

