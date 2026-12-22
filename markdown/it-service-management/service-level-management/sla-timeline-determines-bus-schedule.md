---
title: Use SLA timeline to determine business schedule
description: The SLA timeline shows the business schedules and business percentage time related to a task SLA.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/service-level-management/sla-timeline-determines-bus-schedule.html
release: brazil
product: Service Level Management
classification: service-level-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [SLA timeline, Service Level Management reference, Service Level Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Use SLA timeline to determine business schedule

The SLA timeline shows the business schedules and business percentage time related to a task SLA.

\[Omitted image "sla-timeline-determines-business-schedule-1.png"\] Alt text: SLA Timeline

In the preceding example, the business percentage for the priority 2 incident is 0 seconds. The dark stripe in the SLA timeline determines the time when the SLA was out-of-schedule. The SLA time is not calculated during the out-of-schedule time. The business elapsed time is 0 since the total duration of this SLA is out of schedule.

For more detail on the out-of-schedule duration, hover over the dark stripe for a summary or select it. The Out of Schedule detail section shows when the out-of-schedule period started and ended, its current duration, and the total out-of-schedule duration for the entire SLA. Use this information to identify when the SLA accumulated time and when it did not.

\[Omitted image "sla-timeline-determines-business-schedule-2.png"\] Alt text: Out of schedule details

Using another example, you can understand in detail how business time in an SLA is calculated. In the following example, the total SLA defined duration for Task SLA-2 is 8 hours. The highlighted area shows that the SLA is out of schedule from 7:00 a.m. until 8:00 a.m. and starts accumulating time at 8:00 a.m. reaching 50% of its total duration at 12:00 p.m.. From 12:00 p.m. to 2:00 p.m. the SLA accumulates from 50 – 75% of its total duration and from 2:00 p.m. to 4:00 p.m. it accumulates from 75 – 100% of its total duration, ultimately breaching at 4:00 p.m..

Hover over any stage to view a summary of its details. Select a stage to view comprehensive details, including the stage start and stage end.

\[Omitted image "sla-timeline-determines-business-schedule-3.png"\] Alt text: Details of task stage

**Parent Topic:**[SLA timeline](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-level-management/c_SLATimeline.md)

