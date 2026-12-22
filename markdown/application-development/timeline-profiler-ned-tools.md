---
title: Timeline in the Next Experience Profiler
description: The timeline graphs the number of events that run over time, so you can find patterns, idle periods, and clusters of expensive frontend operations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/timeline-profiler-ned-tools.html
release: brazil
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 1
breadcrumb: [Profiler tab, Explore, Next Experience Developer Tools, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Timeline in the Next Experience Profiler

The timeline graphs the number of events that run over time, so you can find patterns, idle periods, and clusters of expensive frontend operations.

The timeline is a graphical representation of the number of events that run over time. Use it to find patterns, idle periods, and clusters of expensive frontend operations.

## Zoom into details

The timeline chart supports a two-step zoom for focusing on areas of interest.

In the first step, set the start and end times for the profile by dragging the boundaries of the time chart. Events outside the new range appear in gray. This change also updates the following:

-   The flamegraph, which shows the stack trace for the selected range only.
-   The summary pie chart, which shows the updated number of events.
-   The events table, which filters out events outside the selected range.

In the second step, zoom in on the timeline chart itself. Select **Zoom in** \(magnifying glass with a plus sign\) to expand the timeline and view more detailed information in the chart. To reset the zoom level, select **Zoom out** \(magnifying glass with a minus sign\).

## Filter the timeline

To focus on events for a specific component lifecycle, use the filter. Select the filter icon \(funnel\) at the right end of the timeline chart to open the filter dialog box.

In the filter, you can set the range by specifying its aspects, or you can select one of the available presets.

## Use presets

Presets provide predefined ranges that use consistent terminology. The following presets are available:

-   **Page load**

    The page is considered loaded when the `UXF_DIRECT_LOAD_COMPLETE` event fires. This definition can differ from the page complete event in Google Chrome.

-   **Navigation**

    Starts with the `USER_NAVIGATE` event and ends with the `UXF_USER_NAV_LOAD_COMPLETE` event.


If a profile doesn't include the events for a preset, the preset is disabled and marked as unavailable.

## Use custom settings

Custom settings let you define the start and end events of a range by combining the following values:

-   Component
-   Event
-   Location: the first or last occurrence of the event

