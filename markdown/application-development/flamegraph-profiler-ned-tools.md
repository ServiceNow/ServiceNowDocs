---
title: Flamegraph in the Next Experience Profiler
description: The flamegraph shows the call hierarchy and execution flow of the functions and scripts that render a web page, so you can find performance bottlenecks.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/flamegraph-profiler-ned-tools.html
release: brazil
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 1
breadcrumb: [Profiler tab, Explore, Next Experience Developer Tools, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Flamegraph in the Next Experience Profiler

The flamegraph shows the call hierarchy and execution flow of the functions and scripts that render a web page, so you can find performance bottlenecks.

## Reading the flamegraph

The width of each function's block shows how much CPU time the function uses. Wider blocks consume more CPU time. Compare block widths to find the parts of the code to optimize first.

The depth of each flame shows the component's stack trace. Use depth to see how each component contributes to the cumulative performance impact.

All durations in the flamegraph are cumulative. The absence of a flame at a point in the graph means that time was spent in that component.

## Zoom in on the flamegraph

To zoom in, select one of the bars. The selected bar becomes the root element, and its flames appear in more detail. You can zoom in several times to drill down to the section of data you need.

## Reset the zoom

To return the flamegraph to its original state, select **Reset Zoom**.

