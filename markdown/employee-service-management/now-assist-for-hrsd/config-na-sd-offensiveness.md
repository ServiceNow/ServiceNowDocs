---
title: Configure offensiveness detection for HR Service Delivery
description: Configure offensiveness detection for the ServiceNow Otto for HR Service Delivery \(HRSD\) application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/now-assist-for-hrsd/config-na-sd-offensiveness.html
release: brazil
product: Now Assist for HRSD
classification: now-assist-for-hrsd
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure AI guardrails, Configure, ServiceNow Otto for HR Service Delivery \(HRSD\), HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Configure offensiveness detection for HR Service Delivery

Configure offensiveness detection for the ServiceNow Otto for HR Service Delivery \(HRSD\) application.

## Before you begin

Role required:sn\_hr\_core.admin or sn\_hr\_gen\_ai.admin

## About this task

AI Guardian monitors AI inputs and outputs to detect offensive or harmful content. To learn more, see [AI Guardian](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-guardian.md).

## Procedure

1.  Navigate to **All** &gt; **AI Admin Hub** &gt; **Settings**.

2.  In the side panel, select the **Now Assist Guardian** &gt; **Offensiveness** tab.

3.  Go to the **Available for you** tab.

4.  Locate the Offensiveness for HRSD workflow and select **Activate**.

5.  Select an action:

    -   Select **Log only** to record the events when offensive content is detected. The content is still shown to the user.
    -   Select **Block and log** to record the event and prevent the content from being shown to the user. The user sees a standard error message instead.
6.  Select the severity level.

    Choose from Low, Medium, or High.

7.  Select **Save and activate**.


