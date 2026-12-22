---
title: Debug scripts on your mobile device
description: Use on-device system logs to diagnose mobile script execution. Collect, review, and export diagnostic messages from mobile scripts.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/mobile/mobile-scripts-debug.html
release: brazil
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 1
breadcrumb: [Scripting logic for mobile scripts, Mobile scripting in offline, Offline mode, Before implementation, Configuration detail, Configuring the Mobile Platform, Mobile Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Debug scripts on your mobile device

Use on-device system logs to diagnose mobile script execution. Collect, review, and export diagnostic messages from mobile scripts.

## Before you begin

Make sure that the mobile debugging configuration is available to the user. Logging controls appear only when the following requirements are met.

-   System property: glide.sg.client\_script.debugging.enabled must be enabled.
-   Required role of mobile\_client\_script\_debugger must be enabled.

**Note:** The collection of a session logs is performed by the user on their mobile device. For user instructions in generating these logs, [Collect session logs for debugging](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/mobile/debug-session-logs.md).

## Write log entries from a mobile script

Call mgs.info\(message\) within a mobile script to add a diagnostic entry to the mobile System Logs.

```
mgs.info("Starting incident validation");
```

You can include runtime values in the message to help diagnose script behavior.

```
var incidentNumber = current.number.getDisplayValue();
mgs.info("Validating incident: " + incidentNumber);

```

## Information included in mobile script entries

Each mobile script entry contains:

-   A timestamp
-   A UUID that can be used to track a chain of method calls
-   The message supplied by the administrator
-   An indication that the entry originated from a mobile script

## Logging behavior

A diagnostic entry is created only when the script explicitly calls the logging method and provides a message. The framework does not automatically generate informational entries for each execution. The method does not differentiate informational, warning, or error levels.

Client scripts and mobile scripts use the same session log. An exported session log contains entries from both script types when present.

**Parent Topic:**[Scripting logic for mobile scripts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/mobile/invoking-mobile-scripts.md)

