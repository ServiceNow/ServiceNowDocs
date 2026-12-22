---
title: Manually map a location to a campus \(Workplace Core\)
description: Use Workplace Core as an alternative to the Safe Workplace Dashboard to manually map a location to a campus so that it appears on your Safe Workplace Dashboard.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/safe-workplace-dashboard/configure-safe-workplace-dashboard.html
release: brazil
product: Safe Workplace Dashboard
classification: safe-workplace-dashboard
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Create a campus to appear on the Safe Workplace Dashboard, Safe Workplace Dashboard, Safe Workplace, Health and Safety, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Manually map a location to a campus \(Workplace Core\)

Use Workplace Core as an alternative to the Safe Workplace Dashboard to manually map a location to a campus so that it appears on your Safe Workplace Dashboard.

## Before you begin

Role required: sn\_wsd\_core.workplace\_manager

## About this task

## Procedure

1.  Navigate to **All** &gt; **Workplace Core** &gt; **Space Administration** &gt; **Campuses** &gt; ****, and click **New**.

2.  Follow the steps in [Configuring the form layout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/configure-form-layout.md) to add the **Parent**, **Latitude**, and **Longitude** fields to the Campus form.

3.  In the list of campuses, open a record and complete the following steps.

    1.  Select a parent location for the campus.

        Do not select a site, campus, or other building that you set up in Workplace Core. Select a location from preexisting records.

    2.  Click the preview icon \(\[Omitted image "icon-preview.png"\] Alt text: Preview icon\) next to the parent location.

    3.  Copy the latitude and longitude values from the preview window and paste them into the corresponding Campus form fields.

        \[Omitted image "swm-campus-copy-lat-long.png"\] Alt text: With a parent location selected, open the location preview and copy the latitude and longitude values to the campus record.

    4.  Click **Update**.

4.  Continue updating campus records until they all have a parent location and the corresponding latitude and longitude values.


**Parent Topic:**[Create a campus to appear on the Safe Workplace Dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/safe-workplace-dashboard/configrng-safe-workplce-dshbrd.md)

