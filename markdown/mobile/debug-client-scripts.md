---
title: Debug client scripts in input forms
description: Use on-device System Logs to diagnose client script execution in mobile input forms.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/mobile/debug-client-scripts.html
release: brazil
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 1
breadcrumb: [Configure client scripts on input form screens, Input form screen, Mobile screen types, Mobile screens, Mobile app components, Building mobile apps, Mobile Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Debug client scripts in input forms

Use on-device System Logs to diagnose client script execution in mobile input forms.

Collect, review, and export diagnostic messages from client scripts in input forms. Add explicit logging calls to trace execution or inspect runtime values.

## Before you begin

Make sure that the mobile debugging configuration is available to the user. Logging controls appear only when the following requirements are met.

-   System property: glide.sg.client\_script.debugging.enabled must be enabled.
-   Required role of mobile\_client\_script\_debugger must be enabled.

**Note:** The collection of a session logs is performed by the user on their mobile device. For user instructions in generating these logs, [Collect session logs for debugging](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/mobile/debug-session-logs.md).

## Write log entries from a client script

Call m\_form.log\(message\) in the client script to write a diagnostic message to the session log.

```
m_form.log("Input Form client script started");
```

For example, log the value returned by a script include call before using that value to update the input form:

```
var employeeId = m_form.getValue("employee_id");
var caller = new MobileScriptIncludeCaller("UserUtilsTest", "getBusinessTitle");
caller.addParam("employeeId", employeeId);
caller.call(function(response) {
    m_form.log("Employee " + employeeId + " business title is: " + response);
    m_form.setValue("business_title", response);
});

```

## Logging behavior

A diagnostic entry is created only when the script explicitly calls the logging method and provides a message. The framework does not automatically generate informational entries for each execution. The method does not differentiate informational, warning, or error levels.

Client scripts and mobile scripts use the same session log. An exported session log contains entries from both script types when present.

