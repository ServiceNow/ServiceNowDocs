---
title: Compare view in the Next Experience Profiler
description: The compare view highlights the differences between two profiles, so you can check whether a change performs against a baseline profile.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/compare-view-profiler-ned-tools.html
release: brazil
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 2
breadcrumb: [Profiler tab, Explore, Next Experience Developer Tools, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Compare view in the Next Experience Profiler

The compare view highlights the differences between two profiles, so you can check whether a change performs against a baseline profile.

The compare view shows the differences between two profiles. The first profile is the baseline, which is the profile you compare against. The baseline is usually a profile from the last release, or a profile captured before you implement a new feature. The second profile is the target, which is the more recent profile. Use the comparison to confirm that the target performs against the baseline.

## Compare two profiles

To start a comparison, select **Compare** in the action header. A profile selection dialog box opens. Select both profiles from the list of previously recorded profiles, or import profiles stored on your computer.

After you select both profiles, the **Compare** button becomes available. Select it to display the comparison.

## Comparison view layout

The comparison view has two panels. The metadata panel on the left shows the stored metadata for each profile, so you can quickly identify similarities and differences in the profile environments. The comparison panel on the right shows the metrics.

## Comparison metrics

The comparison panel shows an overview of the metrics. The overview includes the overall difference and the difference for five selected events: `RENDER_END`, `EFFECT_START`, `UPDATE_STATE`, `UPDATE_PROPERTIES`, and `DISPATCH`.

The table below the metrics shows detailed information for all tag names. Each cell shows the difference for one component and one event, calculated as follows:

```
baseline - target
```

A positive number means performance degraded. A negative number means performance improved.

## View row details

Select a row to expand it and show the absolute counts for that component and its events.

To expand all rows, select **Expand Rows** in the top right corner of the table. Each row then shows the count for each profile that makes up the number in the comparison summary. The numbers on the left are the baseline counts for the event type and component. The numbers on the right are the target counts.

## Show only differences

To hide every metric that's the same in both profiles, select **Non Zero**. The table then hides all rows that show no difference in counts, so you can focus on the differences.

## Comparison filter

To focus on events for a specific component lifecycle, use the filter. Select the filter icon \(funnel\) at the right end of the metrics section to open the filter dialog box.

In the filter, you can set the range by specifying its aspects, or you can select one of the available presets.

## Use presets

Presets provide predefined ranges that use consistent terminology. The following presets are available:

-   **Page load**

    The page is considered loaded when the `UXF_DIRECT_LOAD_COMPLETE` event fires. This definition can differ from the page complete event in Google Chrome.

-   **Navigation**

    Starts with the `USER_NAVIGATE` event and ends with the `UXF_USER_NAV_LOAD_COMPLETE` event.


-   **Page load**: The page is considered loaded when the `UXF_DIRECT_LOAD_COMPLETE` event fires. This definition can differ from the page complete event in Chrome.
-   **Navigation**: Starts with the `USER_NAVIGATE` event and ends with the `UXF_USER_NAV_LOAD_COMPLETE` event.

If a profile doesn't include the events for a preset, the preset is disabled and marked as unavailable.

## Use custom settings

Custom settings let you define the start and end events of a range by combining the following values:

-   Component
-   Event
-   Location: the first or last occurrence of the event

