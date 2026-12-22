---
title: Display an activity stream for bot processes and robots in RPA Hub
description: Configure the system property to display an activity stream for bot processes and robots in RPA Hub.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/display-activity-stream-sys-property-rpahub.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, RPA Hub, Robotic Process Automation \(RPA\) Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Display an activity stream for bot processes and robots in RPA Hub

Configure the system property to display an activity stream for bot processes and robots in RPA Hub.

## Before you begin

You must do this task in the classic environment.

Role required: admin

## Procedure

1.  In the **All menu** filter, enter `sys_properties.list`.

2.  In the **Name** column, search for the **glide.activity.rule.exclude.document\_tables** system property.

3.  In the **Value** field, add the table names `-cmdb_ci_rpa_process` and `-cmdb_ci_rpa_robot` separated by a comma.

    Adding prefix \(-\) to the table name includes the documents of the table in the activity stream.

    \[Omitted image "activity-stream-sys-property-rpahub.png"\] Alt text: The glide.activity.rule.exclude.document\_tables system property screen displaying the new values for the Value field.

4.  Select **Update**.


