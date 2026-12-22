---
title: Chronological alert data in an alert group
description: Visualize the chronological sequence of events within an alert group in Express List using the Timeline view. This feature provides a comprehensive overview of when the alerts occurred, their severity changes, and other pertinent data for efficient triage and Mean Time to Resolution \(MTTR\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/event-management/el-timeline-view-concept.html
release: brazil
product: Event Management
classification: event-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Working with alert groups in Express List, Express List, Use, Event Management, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Chronological alert data in an alert group

Visualize the chronological sequence of events within an alert group in Express List using the Timeline view. This feature provides a comprehensive overview of when the alerts occurred, their severity changes, and other pertinent data for efficient triage and Mean Time to Resolution \(MTTR\).

In Timeline view, each alert is represented by a bar, enabling you to quickly discern the order of occurrence, severity transitions, and closure status. The timeline begins with the creation of the first alert and extends to the present moment.

\[Omitted image "el-timeline-view.png"\] Alt text: Sample timeline view in Express List.

Standard severity colors are used in the bars, with gray segments indicating periods before alert creation or after its closure. Hovering over a severity bar reveals a tooltip with key alert details.

|Color|Severity|
|-----|--------|
|\[Omitted image "el-timeline-red.png"\] Alt text: Red used to represent Critical severity in the alert severity bar.|Critical|
|\[Omitted image "el-timeline-orange.png"\] Alt text: Orange used to represent Major severity in the alert severity bar.|Major|
|\[Omitted image "el-timeline-yellow.png"\] Alt text: Yellow used to represent Minor severity in the alert severity bar.|Minor|
|\[Omitted image "el-timeline-blue.png"\] Alt text: Blue used to represent Warning severity in the alert severity bar.|Warning|
|\[Omitted image "el-timeline-green.png"\] Alt text: Green used to represent OK in the alert severity bar.|OK|

The title of the Timeline view for an alert group summarizes the group's description, number, state, severity, and grouping type, derived from the primary alert. Detailed information including alert number, state, severity, a brief description, and associated Configuration Item \(CI\) or node, when available, is displayed for each alert within the group.

-   **[View a timeline of the alerts in an alert group](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-management/el-timeline-view.md)**  
Gain insight into the sequence of events relating to an issue by viewing chronological information of the alerts in an alert group in Express List.

**Parent Topic:**[Working with alert groups in Express List](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-management/working-with-alert-groups.md)

**Related topics**  


[View a timeline of the alerts in an alert group](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-management/el-timeline-view.md)

