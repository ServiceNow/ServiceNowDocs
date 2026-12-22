---
title: Collect session logs for debugging
description: Debug client scripts and mobile scripts on your device to trace how they run and find issues faster.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/mobile/debug-session-logs.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 1
breadcrumb: [Using the mobile apps, Mobile Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Collect session logs for debugging

Debug client scripts and mobile scripts on your device to trace how they run and find issues faster.

## Before you begin

Role required: user

## About this task

Enable debugging on your mobile device and capture how scripts run at runtime, so you can see what each script does and where there may be issues. The same enablement steps apply to both of the following:

-   Debug client scripts in input forms: Traces client scripts that run when you interact with forms, such as when fields change or when a form loads.
-   Debug client scripts on your mobile device: Traces client scripts that run on the device itself, so you can check their behavior in the context where users run them.

**Note:** There are slight variations in the configuration for iOS and Android. These variations are indicated in the procedure.

## Procedure

1.  Log in to a ServiceNow mobile app.

2.  On the navigation bar:

    -   For Android, tap **Settings** &gt; **Client script logs**.
    -   For iOS, tap **Settings** &gt; **Client script logging**.
3.  Tap the **Enable** button, to manually enable logging for the session.

4.  Review the current session log within the **System logs** page.

5.  If required, clear the log, export it, or email the exported file to an administrator or support engineer.


