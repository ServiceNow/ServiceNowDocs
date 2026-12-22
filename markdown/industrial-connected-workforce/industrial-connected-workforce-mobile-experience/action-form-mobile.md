---
title: Action form
description: The following table describes the field values for the Action form in Industrial Connected Workforce Mobile Experience.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/industrial-connected-workforce/industrial-connected-workforce-mobile-experience/action-form-mobile.html
release: australia
product: Industrial Connected Workforce Mobile Experience
classification: industrial-connected-workforce-mobile-experience
topic_type: reference
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Reference, Industrial Connected Workforce Mobile Experience, Industrial Connected Workforce]
category: translation-type:source
---

# Action form

The following table describes the field values for the Action form in Industrial Connected Workforce Mobile Experience.

<table id="table_tyj_cdc_1gc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Short description

</td><td>

Brief description of the action.

</td></tr><tr><td>

Description

</td><td>

Description of the action and its purpose.

</td></tr><tr><td>

Functional location

</td><td>

Industrial facility work area where the action is completed. The location is defined using the ISA-95 standard. Automatically filled based on the logged-in user's worker profile.

</td></tr><tr><td>

Equipment

</td><td>

Machine to which the action relates. This field is automatically filled if equipment is specified in the standard.

</td></tr><tr><td>

Add attachment

</td><td>

Attachment for the form, such as a file or image.

</td></tr><tr><td>

Impact

</td><td>

Measure of effect the action has on an industrial process. Can be one of the following:-   1 - Safety
-   2 - Quality
-   3 - Reliability
-   4 - Operations
-   5 - Other

</td></tr><tr><td>

Urgency

</td><td>

Measure of how long the action can be delayed until there's a significant impact on an industrial process. Can be one of the following:-   1 - Critical
-   2 - Important
-   3 - Routine
-   4 - Not urgent

</td></tr><tr><td>

Priority

</td><td>

Priority that is set automatically based on impact and urgency. Can be one of the following:-   1 - Direct
-   2 - This shift
-   3 - Today
-   4 - Within 7 days
-   5 - Within 30 days

</td></tr><tr><td>

Opened by

</td><td>

User opening the action.

</td></tr><tr><td>

Assignment group

</td><td>

Team or department responsible for completing the task.

</td></tr><tr><td>

Assigned to

</td><td>

User that the action should be assigned to.

</td></tr><tr><td>

Additional assignee list

</td><td>

List of users to be notified or contributing to the task, but not as the primary assignee. Available options vary depending on the selected functional location or assignment group.

</td></tr><tr><td>

Origin

</td><td>

Task from which the action originates.

</td></tr><tr><td>

Parent

</td><td>

Task from which the action is being created. This field is automatically filled with the number of the parent task.

</td></tr><tr><td>

Due date

</td><td>

Date by which the task should be executed. If you don't set the due date, it’s calculated based on priority when you save the form.

</td></tr><tr><td>

Escalate to

</td><td>

User that the action should be escalated to.

</td></tr></tbody>
</table>## Action header

When an action has a **LOTO\(TO\) Level** or **Line Status** value, the value appears in the header of the action record. If a field is empty, it doesn't appear in the header.

**Parent Topic:**[Industrial Connected Workforce Mobile Experience reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/industrial-connected-workforce/industrial-connected-workforce-mobile-experience/industrial-connected-workforce-mobile-experience-reference.md)

