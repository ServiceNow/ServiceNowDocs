---
title: Timer connector methods
description: Learn about the Timer connector methods and event.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/timer-connector-methods.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Timer, Connectors, Automation components, RPA Desktop Design Studio, Robotic Process Automation \(RPA\) Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Timer connector methods

Learn about the Timer connector methods and event.

## Start method

The Start method enables you to set a time in milliseconds.

-   **Input**

    Interval


|Parameter name|Port type|Data type|Description|Mandatory?|
|--------------|---------|---------|-----------|----------|
|Interval|Data In|Integer|Timer interval in milliseconds.|Yes|

## Stop method

Stops the timer.

## OnTimeTick event

The event starts when the Start method starts.

|Parameter name|Port type|Data type|Description|Mandatory?|
|--------------|---------|---------|-----------|----------|
|SignalTime|Data Out|Integer|The system date and time when the trigger starts operating.|Yes|
|ElapsedTime|Data Out|Integer|Total time in the timer elapsed.|Yes|

**Parent Topic:**[Timer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/timer.md)

