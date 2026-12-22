---
title: Run the Workday data import job
description: Run the scheduled integration job that runs that pulls data for the activated reports based on the frequency specified in the job.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/environmental-social-governance/run-workday-data-import-job.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Integrating Operational Sustainability Management \(formerly ESG\) with Workday, Integrating Operational Sustainability Management \(formerly ESG\) with other applications, Operational Sustainability Management]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Run the Workday data import job

Run the scheduled integration job that runs that pulls data for the activated reports based on the frequency specified in the job.

## Before you begin

At least one [Workday report](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/activate-the-workday-reports.md) must be activated.

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Scheduled Jobs**.

2.  In the **Search** field, enter `Workday`.

3.  From the filtered search results, select and open the **Workday data import** scheduled job.

4.  Select **Execute Now**.


