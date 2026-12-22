---
title: Debugging scripts running on mobile devices
description: Debugging scripts lets you trace and inspect how scripts run on a device, which helps you find and fix issues quickly.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/mobile/debugging-scripts-mobile-devices.html
release: brazil
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 1
breadcrumb: [Configuring the Mobile Platform, Mobile Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Debugging scripts running on mobile devices

Debugging scripts lets you trace and inspect how scripts run on a device, which helps you find and fix issues quickly.

Debugging scripts helps you understand how scripts behave at runtime. Scripts that run on a user's device can be debugged in two scenarios. Client scripts, which run on input forms and mobile scripts, which are a scripting capability in offline. Both run on the device, so the setup for debugging them is common to both. For more information, see [Debug client scripts in input forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/mobile/debug-client-scripts.md) and [Debugging scripts running on mobile devices](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/mobile/debugging-scripts-mobile-devices.md).

-   **Enable debugging on the device**

    As an administrator, you enable the feature, write the scripts you want to debug, and set up the registry actions to capture. Users then opt in to debug from their settings.

-   **Viewing debugging results**

    When a script runs on the user's device, a log of the run is written to the system logs at runtime. For example, this can capture the start of incident validations. The user downloads this file to their device to review the results of the debugging.

    For user instructions, see [Collect session logs for debugging](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/mobile/debug-session-logs.md).


