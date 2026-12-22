---
title: Audit schedule form
description: The safety audit manager can use the audit schedule form to set up a recurring workplace safety audit.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/health-and-safety-risk-management/hs-audit-schedule-form.html
release: brazil
product: Health and Safety Risk Management
classification: health-and-safety-risk-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Reference, Health and Safety Risk Management, Health and Safety, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Audit schedule form

The safety audit manager can use the audit schedule form to set up a recurring workplace safety audit.

For information on setting up an audit schedule, see [Set up a safety audit schedule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-risk-management/hs-setup-safety-audit-schedule.md).

<table id="table_vmy_tg1_fdc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

System-generated unique number for the audit schedule.

</td></tr><tr><td>

Short description

</td><td>

Brief description about the audit schedule.

</td></tr><tr><td>

Assignment group

</td><td>

User group this audit is assigned to. Only members of this group can view and work on this audit.

</td></tr><tr><td>

Assigned to

</td><td>

User this audit is assigned to.

</td></tr><tr><td>

Location

</td><td>

Location that this safety audit applies to.

</td></tr><tr><td>

Regulatory Audit

</td><td>

Option to indicate whether this audit is a regulatory audit.

</td></tr><tr><td>

Assets

</td><td>

Assets that this audit is related to. For example, the audit needs to be conducted on these assets.**Note:** The assets field appears only when Expanded Model and Asset Classes \[sn\_ent\] application is installed. For more information, see [Additional features in Health and Safety](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/install-hs-incident-mgmt.md)

</td></tr><tr><td>

Risk matrix

</td><td>

Risk matrix used for risk assessments for this audit.

</td></tr><tr><td>

Audit scope

</td><td>

Detailed description about the scope of this audit.

</td></tr><tr><td>

Audit goals

</td><td>

Detailed description about the goals of this audit.

</td></tr></tbody>
</table><table id="table_cv5_521_gbc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Start date

</td><td>

Date when an audit record is first created for this schedule.

</td></tr><tr><td>

End date

</td><td>

Date when the last audit record is created for this schedule.

</td></tr><tr><td>

Frequency

</td><td>

Frequency between the start and end date at which the system generates an audit record such as daily, weekly, or monthly.

</td></tr><tr><td>

Months to generate

</td><td>

Months when the recurring audit records should be generated. When you enter a date range covering an entire year with a monthly frequency, you can select which particular months to generate audit records for—The audit doesn't have to happen every month.

This field appears only when **Frequency** is set as **Monthly**.

</td></tr><tr><td>

Weekly

</td><td>

Weekday when the recurring audit records should be generated. You can select which particular day of the week to generate audit records for—The audit doesn't have to happen every day in the week.

This field appears only when **Frequency** is set as **Weekly**.

</td></tr></tbody>
</table>**Parent Topic:**[Health and Safety Risk Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-risk-management/hs-risk-mgmt-reference.md)

