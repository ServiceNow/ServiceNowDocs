---
title: Next Experience Profiler tab
description: The Next Experience Profiler tab records and analyzes the events that occur while an application runs, so you can find performance bottlenecks.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/profiler-tab-ned-tools.html
release: brazil
topic_type: concept
last_updated: "2026-12-09"
reading_time_minutes: 2
breadcrumb: [Explore, Next Experience Developer Tools, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Next Experience Profiler tab

The Next Experience Profiler tab records and analyzes the events that occur while an application runs, so you can find performance bottlenecks.

The Next Experience Profiler tab helps you analyze and improve application performance by collecting a list of events during a recording period, such as loading a page. The events contain information about code execution that can help you find potential performance bottlenecks.

## Views

The Next Experience Profiler tab has three views:

-   **Home page**

    Appears when no profile is loaded. The page resembles the Performance tab in Google Chrome and is the starting point for profiling.

-   **Profile detail**

    Shows detailed information about the selected profile, including the events collected during the recording. Use this view to analyze and optimize performance.

-   **Comparison view**

    Compares two profiles and highlights the differences in the number of events between them. Use this view to see how changes affect performance.


## Home page

The home page is the entry point for profiling. It includes the following options:

-   **Record \(record icon\)**

    Starts a new profile recording. The profiler can record multiple profiles at the same time.

-   **Reload and record \(reload icon\)**

    Reloads the current page and records a profile.

-   **Clear \(trash icon\)**

    Removes all captured profiles.

-   **Load profile \(upload icon\)**

    Loads an existing JSON profile so you can view and analyze it.

-   **Export \(export icon\)**

    Downloads the selected profile in JSON format.

-   **Compare**

    Starts compare mode, where you select two profiles to compare.


## Detail view

When at least one profile is recorded or loaded, the profile detail view shows details about the selected profile. The view has three sections, stacked vertically.

-   **Timeline**

    The timeline graphs the number of events that run over time, so you can find patterns, idle periods, and clusters of expensive frontend operations.

-   **Flamegraph**

    The flamegraph shows the call hierarchy and execution flow of the functions and scripts that render a web page, so you can find performance bottlenecks.

-   **Details**

    The profile details page shows the events, summary, metadata, and performance counters for a selected profile.


## Settings

To open the settings, select the gear icon at the end of the header. The settings remain in effect after you close and reopen the browser. You can change the following settings:

-   **Capture all performance counters**

    Collects performance data from all available sources.

-   **Stop recording after page load**

    When selected, recording finishes automatically after a navigation or page load, and the profile appears on the page.

-   **Enable usage tracking**

    Lets ServiceNow collect product usage data to improve the user experience. This process doesn't collect personal information. To turn off usage tracking, clear this setting. This setting is linked to the usage tracking setting in the Next Experience Inspector settings, so changing one changes the other.


