---
title: Details in the Next Experience Profiler
description: The profile details page shows the events, summary, metadata, and performance counters for a selected profile.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/details-profiler-ned-tools.html
release: brazil
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 2
breadcrumb: [Profiler tab, Explore, Next Experience Developer Tools, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Details in the Next Experience Profiler

The profile details page shows the events, summary, metadata, and performance counters for a selected profile.

The profile details page has three tabs that resemble the Performance tab in Chrome.

## Summary tab

The **Summary** tab shows the ratio of event types in a pie chart. The chart includes an interactive legend. Select an event type in the legend to hide or show it.

When you change the start or end boundaries of the timeline chart, the pie chart updates to match the new range.

## Events tab

The **Events** tab shows a table of all events in the selected range. Each row is an event, with the following columns:

-   **Event time**

    The time of the event.

-   **Event type**

    The type of the event

-   **Component tag**

    The HTML tag of the component that created the event.

-   **Component ID**

    The unique identifier of the component instance that created the event.

-   **Interaction ID**

    The unique identifier of the interaction the event belongs to.

-   **Details**

    More details about the event.


The main event types are `RENDER_START`, `RENDER_END`, `EFFECT_START`, `EFFECT_END`, `UPDATE_STATE`, `UPDATE_PROPERTIES`, and `DISPATCH`. The profiler captures these events by default. To capture all events, select the Settings button and select **Capture all events**.

You can sort every column except **Details**. Select the ellipsis icon to filter by event type, component tag, component ID, or interaction ID. When you change the start or end boundaries of the timeline chart, the table updates to show the new range.

## Event table views

You can view the events in two ways:

-   **All view**

    Shows all events as they were captured.

-   **Component aggregate view**

    Groups events by component tag and shows the count of each event type for that tag.


In the Component Aggregate view, the summary header shows the total count for each event type across all events. You can sort each column. The number next to a component tag in the first column is the number of instances of that component on the page, for example `now-icon (68)`.

## Event time and timestamp precision

The **Event Time** value is a timestamp from `performance.now()`, recorded when the UI framework marks the event. The method returns a high-resolution timestamp in milliseconds. For security reasons, the browser intentionally reduces the precision of this value to about one millisecond.

Because of this limit, timestamps, durations, and aggregated values aren't exact. When you assess the performance impact of one event or a series of events, the imprecision might not be significant. Keep this limit in mind when you analyze performance profiles.

To increase the precision of the timestamps to about one microsecond, turn on cross-origin isolation for the page. Cross-origin isolation sets the COOP and COEP HTTP headers, and isolates the browsing context so that the browser can provide the higher precision.

## Profile metadata tab

The **Profile Metadata** tab shows additional data for the selected profile. This data typically includes the file name, capture date and time, Google Chrome version, Next Experience UI Framework version, and the URL of the captured page.

## Performance counters tab

When you select **Capture all performance counters**, the **Performance Counters** tab lists the counters captured during the recording. The tab includes the following counter types:

-   API methods timing histogram
-   Page DOM element counters

