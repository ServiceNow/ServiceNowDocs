---
title: Assign skills after completing an assessment
description: Automatically assign skills to trainees for specific skill levels based on the course items they have completed. For example, if a trainee completes the course items for learning Japanese at an expert level, then the skill level 'expert' can be assigned to the trainee.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/coaching/cf-assign-skills-assessment.html
release: brazil
product: Coaching
classification: coaching
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Assess a trainee, Coaching your trainee, Training agents using Coaching with Learning, Coaching, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Assign skills after completing an assessment

Automatically assign skills to trainees for specific skill levels based on the course items they have completed. For example, if a trainee completes the course items for learning Japanese at an expert level, then the skill level 'expert' can be assigned to the trainee.

## Before you begin

Role required: sn\_coaching.coach and sn\_coaching.admin

## About this task

You can associate skills with coaching opportunities, coaching assessments, or course items. When a trainee completes a coaching assessment, you can automatically assign the skill the trainee has acquired during that coaching opportunity.

The coaching assessments generated from coaching opportunities award the skills to the trainee after the assessment is complete. If the assessment is configured to include assigned course items, the skills associated with course items are also added to the assessments.

## Procedure

1.  Associate skills with coaching assessment or opportunities.

<table id="choicetable_nyk_yw3_shb"><thead><tr><th align="left" id="d190991e61">

To

</th><th align="left" id="d190991e64">

Do this

</th></tr></thead><tbody><tr><td id="d190991e70">

**Associate skills with coaching opportunities**

</td><td>

1.  Navigate to **Coaching** &gt; **Coaching Opportunities**.
2.  Select the record for which you want to associate a skill and skill level.
3.  In the **Skills Awarded on Assessment Completion** related list, select **New**.
4.  In the **Skill** field, select the lookup icon and select the skill to associate with this opportunity.
5.  In the **Skill level** field, select the lookup icon and select the skill level for this opportunity.


</td></tr><tr><td id="d190991e118">

**Associate skills with coaching assessments**

</td><td>

1.  Navigate to **Coaching** &gt; **Coaching Assessments**
2.  Select the record for which you want to associate a skill and skill level.
3.  In the **Skills Awarded by Assessment** related list, select **New**.
4.  In the **Skill** field, select the lookup icon and select the skill to associate with this assessment.
5.  In the **Skill level** field, select the lookup icon and select the skill level for this assessment.
When the assessment is complete, the skill is automatically added for the trainee.

</td></tr><tr><td id="d190991e165">

**Associate skills with course items**

</td><td>

1.  Navigate to **Coaching** &gt; **Course Items**
2.  Select the record for which you want to associate a skill and skill level.
3.  In the **Skills Awarded on Assessment Completion** related list, select **New**.
4.  In the **Skill** field, select the lookup icon and select the skill to associate with this training.
5.  In the **Skill level** field, select the lookup icon and select the skill level for this course item.


</td></tr></tbody>
</table>2.  Select **Submit**.

    You can navigate to the **All Awarded Skills** related list in a **Coaching Assessments** record for a trainee to view all skills to be awarded for that trainee. The **Source** field displays whether the award came from an opportunity, assessment, or training.


**Parent Topic:**[Assess a trainee](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/coaching/cf-assess-trainee.md)

