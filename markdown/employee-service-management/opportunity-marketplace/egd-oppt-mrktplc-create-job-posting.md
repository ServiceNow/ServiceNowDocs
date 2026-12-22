---
title: Manage job postings in Opportunity Marketplace
description: Job postings must be created and managed directly in the Job Posting \[sn\_ta\_hiring\_core\_job\_posting\] table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/opportunity-marketplace/egd-oppt-mrktplc-create-job-posting.html
release: brazil
product: Opportunity Marketplace
classification: opportunity-marketplace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Use Opportunity Marketplace, Opportunity Marketplace, Hiring Experiences, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Manage job postings in Opportunity Marketplace

Job postings must be created and managed directly in the Job Posting \[sn\_ta\_hiring\_core\_job\_posting\] table.

## Before you begin

Role required:

-   sn\_ta\_hiring\_core.admin
-   sn\_ta\_hiring\_core.recruiter
-   admin

## About this task

The Job Posting \[sn\_ta\_hiring\_core\_job\_posting\] is contained in the Hiring Core application. The Job Posting table stores and tracks hiring information that you create or received from third party talent acquisition platforms for your hiring requirements.

You must create job postings from the Job Posting \[sn\_ta\_hiring\_core\_job\_posting\] table. You must have one of the roles listed in Role required.

## Procedure

1.  Navigate to **All**.

2.  In the **Filter** field, enter `sn_ta_hiring_core_job_posting.list`.

3.  Select **New**.

4.  Fill in the **Job Posting New record** form.

    The **Number** field is automatically filled with the next job posting number. Here’s a list of some of the important fields needed for job postings. This list of important fields isn’t exhaustive. There are many other fields available. Use the fields that meet your requirements for a job posting.

<table id="table_r4x_p5b_cdc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

**Job board**

</td><td>

An online platform or website where companies post job openings and job seekers can search for and apply to these positions. Job boards can be internal or external sites.

</td></tr><tr><td>

**Title**

</td><td>

The title of the job that applicants see in the internal job posting.

</td></tr><tr><td>

**Scheduled start date**

</td><td>

The date the job starts.

</td></tr><tr><td>

**Country**

</td><td>

The country location where the job is available.

</td></tr><tr><td>

**Location flexibility**

</td><td>

The available types of roles for working, for example-   Flexible work environment: An open environment to meet individual needs.
-   Hybrid work environment: An environment where you can work in more than one location such as in office or from home.
-   In-office work environment: An environment where you must be in the office for the entire work time.


</td></tr><tr><td>

**Posted by**

</td><td>

The person who posted the internal job in OPM

</td></tr><tr><td>

**Job requisition**

</td><td>

The job requisition number used by OPM for tracking. Job requisitions can have multiple associated job postings.**Note:** Job requisitions aren’t required for posting a job.

</td></tr><tr><td>

**State**

</td><td>

An indication of where the job posting is in the process of managing job postings.

</td></tr><tr><td>

**Job qualifications**

</td><td>

A list of qualifications that applicants see for the job posting. These qualifications are searchable by applicants.

</td></tr><tr><td>

**Posting date**

</td><td>

The date that the job posting is published so that it’s visible to applicants.

</td></tr><tr><td>

**Posting description**

</td><td>

A short description of the job that can be searched so that applicants can find jobs that meet their requirements.

</td></tr><tr><td>

**Preferred skills**

</td><td>

A list of skills that are preferred but not required. This field is an applicant searchable field.

</td></tr><tr><td>

**Required skills**

</td><td>

The minimum skills that are needed for this job. This field is applicant searchable.

</td></tr><tr><td>

**Travel requirement**

</td><td>

An estimate of the amount of time travel required for this job.

</td></tr></tbody>
</table>
**Parent Topic:**[Use Opportunity Marketplace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/opportunity-marketplace/egd-oppt-mrktplc-using.md)

