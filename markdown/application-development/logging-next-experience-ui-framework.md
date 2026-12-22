---
title: Enabling logs
description: Configure which log types the Next Experience UI Framework emits, either globally or for an individual component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/logging-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-16"
reading_time_minutes: 1
keywords: [logging, loggingLevels, nowLoggingLevels, log levels]
breadcrumb: [Explore, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Enabling logs

Configure which log types the Next Experience UI Framework emits, either globally or for an individual component.

The framework lets you configure logs to be enabled either globally or for specific components.

## Global configuration

`loggingLevels` is a boolean or array configuration option for logging.

-   If you set the configuration to `true`, the framework emits all logs.
-   If you set the configuration to `false`, the framework emits no logs.
-   If you set the configuration to an array, the framework emits only the log types listed in the array.

The list of valid log types is:

-   `info`
-   `warn`
-   `debug`
-   `trace`
-   `error`

Use the following syntax to set the configuration:

```
window.nowUiFramework.setConfigItem('loggingLevels', true);

// OR

window.nowUiFramework.setConfigItem('loggingLevels', ['warn', 'error']);
```

By default, the framework enables all logs in `development` mode and disables all logs in `production` mode.

## Component configuration

`nowLoggingLevels` is a boolean or array configuration option for logging on a specific component. If you set this value, it takes priority over the global `loggingLevels` value.

-   If you set the configuration to `true`, the framework emits all logs.
-   If you set the configuration to `false`, the framework emits no logs.
-   If you set the configuration to an array, the framework emits only the log types listed in the array.

The list of valid log types is:

-   `info`
-   `warn`
-   `debug`
-   `trace`
-   `error`

You can set the value for `nowLoggingLevels` in the component definition, or pass it as a property in the component markup, as shown in the following examples.

```
import {createCustomElement, logTypes} from '@servicenow/ui-core';

createCustomElement('sn-comp-log'){
    ...
    properties: {
        ...
        nowLoggingLevels: {
            default:[logTypes.INFO]
        }
    }
    ...
}

// OR

createCustomElement('sn-comp-log'){
    ...
    properties: {
        ...
        nowLoggingLevels: {
            default: true
        }
    }
    ...
}
```

```
import {logTypes} from '@servicenow/ui-core';

<sn-component-markup-log nowLoggingLevels={[logTypes.WARN, logTypes.ERROR]}></sn-component-markup-log>

//OR

<sn-component-markup-log nowLoggingLevels={true}></sn-component-markup-log>
```

## Log content

If a log relates to a component, the log message contains `component-name` and `component-id` information. The message also includes `origin`, which specifies the source of the log, such as a framework method or an action.

Logs are designed to emit only once per type. If a recurring error or warning occurs from a component or the framework, the framework emits it only once per page load.

## Observe for logs

You can observe logs emitted by the framework by registering with `window.nowUiFrameworkLogs.observe`:

```
removeObserverFn = window.nowUiFrameworkLogs.observe(observerFn);
```

