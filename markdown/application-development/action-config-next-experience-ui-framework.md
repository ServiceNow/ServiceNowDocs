---
title: Next Experience UI Framework action configuration
description: Actions can be configured when registering a custom element by defining an actions config object.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/action-config-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-16"
reading_time_minutes: 1
keywords: [action configuration, actions config, schema, action payload]
breadcrumb: [Explore, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Next Experience UI Framework action configuration

Actions can be configured when registering a custom element by defining an `actions` config object.

**Note:** Updates are coming. Watch this space for changes to the action configuration APIs.

`createCustomElement` options accept an `actions` object that defines the configuration for each action for that element.

```
import {createCustomElement} from '@servicenow/ui-core';
import snabbdom from '@servicenow/ui-renderer-snabbdom';

createCustomElement('sn-component', {
    renderer: {type: snabbdom},
    view,
    actions: {
        ACTION_NAME: {
            // Define config properties here
        }
    }
});
```

## Configurations

`schema`

A [JSON Schema](https://json-schema.org/) describing the type of the action payload. In development, Next Experience UI Framework type checks the action payload against this schema and logs a warning if the types don't match.

