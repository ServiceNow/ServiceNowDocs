---
title: Core API
description: The Core API provides the createCustomElement function, which defines a custom element for Next Experience UI Framework.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/core-next-experience-ui-framework.html
release: brazil
topic_type: reference
last_updated: "2026-09-22"
reading_time_minutes: 2
keywords: [Core API, createCustomElement, custom element configuration, properties, actionHandlers]
breadcrumb: [API reference, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Core API

The Core API provides the `createCustomElement` function, which defines a custom element for Next Experience UI Framework.

The Core API is the most-used API in Next Experience UI Framework. Use `createCustomElement` to define a custom element, including its properties, actions, action handlers, view, and behaviors.

## createCustomElement

`createCustomElement(elementName, config)` defines a custom element. Kind: global function.

|Parameter|Type|Description|
|---------|----|-----------|
|`elementName`|`string`|The tag name of the custom element.|
|`config`|`Object`|The custom element configuration.|
|`config.setInitialState` \(optional\)|`function`|Function that returns the initial state for a component.|
|`config.properties` \(optional\)|`Object`|The properties used by a custom element.|
|`config.properties.<name>.default` \(optional\)|`*`|The default value of the property.|
|`config.properties.<name>.computed` \(optional\)|`function`|A function that computes the property value.|
|`config.properties.<name>.reflect` \(optional\)|`boolean`|Reflect a property change to the corresponding attribute. Defaults to `false`, but for a limited, finite subset of keys that overlap with HTML attribute keys, this value is `true` and cannot be set to `false`.|
|`config.properties.<name>.unstableParse` \(optional\)|`boolean`|Deprecated — use type schemas instead. Parses attribute values when the corresponding property is set. Defaults to `false`.|
|`config.properties.<name>.unstablePreserveEmptyStr` \(optional\)|`boolean`|Deprecated — use type schemas instead. Preserves an empty string when the attribute or property is present, instead of converting the value to a boolean.|
|`config.properties.<name>.readOnly` \(optional\)|`boolean`|The property cannot be set externally. Defaults to `false`.|
|`config.properties.<name>.schema` \(optional\)|`boolean`|Schema that validates the value passed to the property during development. Defaults to `null`.|
|`config.properties.<name>.selectable` \(optional\)|`boolean`|A selectable property can be selected, or pointed to, by another component and mapped to its local property.|
|`config.properties.<name>.shouldRenderWhenSet` \(optional\)|`boolean`|A property value change triggers a component render. Defaults to `true`.|
|`config.actions` \(optional\)|`Object`|The actions the custom element dispatches.|
|`config.actions.<type>.schema` \(optional\)|`boolean`|Schema that validates whether the payload of the action dispatched from this element is correct.|
|`config.actionHandlers` \(optional\)|`Object`|Handlers to run when the action type is dispatched.|
|`config.actionHandlers.<type>` \(optional\)|`function`|The action handler, as an effect function or a config object.|
|`config.view` \(optional\)|`function`|A function that renders the transformed component state and properties to virtual DOM.|
|`config.transformState` \(optional\)|`function`|A function that runs before a component's state is passed to the view.|
|`config.behaviors` \(optional\)|`Array`|Behaviors applied to the custom element.|
|`config.shadowRootOptions` \(optional\)|`Object`|Options applied to the shadow root of a custom element.|
|`config.shadowRootOptions.mode` \(optional\)|`String`|Mode of the shadow root. Allowed values are `open` and `closed`. When `closed`, access is denied to `shadowRoot` from the element. Defaults to `open`.|

Example:

```
import {createCustomElement} from '@servicenow/ui-core';

createCustomElement('sn-hello-world', {
  properties: {
    name: {
      default: 'Fred'
    }
  },
  transformState: ({properties}) => properties,
  view: ({name}) => <p>Hello {name}!</p>
});
```

