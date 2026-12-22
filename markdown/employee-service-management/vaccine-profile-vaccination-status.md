---
title: Viewing vaccine profile records
description: Vaccine profiles contain vaccination information for vaccine admins to review, such as a user's vaccination date, whether users are exempt from receiving a vaccine, or the results of their most recent COVID-19 tests.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/vaccine-profile-vaccination-status.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Vaccination Status, Safe Workplace, Health and Safety, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Viewing vaccine profile records

Vaccine profiles contain vaccination information for vaccine admins to review, such as a user's vaccination date, whether users are exempt from receiving a vaccine, or the results of their most recent COVID-19 tests.

## Vaccine profile records

You can access vaccine profile records and view a user's booster dose due date by navigating to **All** &gt; **Vaccination Status** &gt; **Vaccine profiles**. Then you can create a record or select an existing record to review.

**Note:** You must have the Vaccine profile reader role or Vaccination Status admin role to view vaccine profile records.

In addition to the fields on the profile records, you can review additional details about a user, such as the dates for different manufacturers and doses and the status of a user's exemption request.

<table id="table_ntt_sxy_sqb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

COVID-19 vaccine completed

</td><td>

Indicates whether a user is considered fully vaccinated. This status depends on a number of factors such as the type of vaccine, how your organization configures various system properties, and whether a booster is due.

</td></tr><tr><td>

User

</td><td>

Name of the user.

</td></tr><tr><td>

Vaccine exemption approved by

</td><td>

Name of the scoped administrator or manager who approved an exemption from requiring a COVID-19 vaccine for the user.

</td></tr><tr><td>

Vaccine exemption expiration date

</td><td>

Date that the vaccine exemption expires as set by the scoped administrator or manager.

</td></tr><tr><td>

Most recent COVID test date

</td><td>

Date that a COVID-19 test was most recently reported for the user.

</td></tr><tr><td>

Most recent COVID test result

</td><td>

The user's most recently reported COVID-19 test result.

</td></tr><tr><td>

Most recent COVID test result verified

</td><td>

Indicates that the most recently reported COVID-19 test result was verified by a scoped manager or administrator.

 For more information, see [Confirm COVID-19 test results for a user](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-testing/confirm-health-test-result.md).

</td></tr><tr><td>

Vaccine Review Outcome

</td><td>

The outcome of a user's most recently reported COVID-19 vaccine. This field is updated when the vaccine was reviewed by a Vaccination Status admin, manager, or validator service. The review outcome depends on your organization's review process and system configuration. If it was reviewed, it is either approved or rejected.

**Note:** A validator service can only approve reviews or leave them in the same status as if they had not been reviewed. If the vaccine response could not be validated and approved, the response must be manually reviewed.

 For more information, see [Confirm the reported vaccination status for a user](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/confirm-vaccine-response.md).

</td></tr></tbody>
</table>**Parent Topic:**[Vaccination Status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/vaccination-status.md)

