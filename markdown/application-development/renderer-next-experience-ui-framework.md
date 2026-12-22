---
title: Next Experience UI Framework renderer
description: Specify a renderer for a Next Experience UI Framework component to control how its view renders when component state changes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/renderer-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 1
keywords: [renderer, view, transformState]
breadcrumb: [Advanced, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Next Experience UI Framework renderer

Specify a renderer for a Next Experience UI Framework component to control how its view renders when component state changes.

UI Framework components can specify the `renderer` to use for rendering the `view`. If you do not provide a renderer, the framework uses the default renderer.

## Options

-   **`type` \(required\)**

    Type: UI Framework on Next Experience Renderer `{onStateChange: Function, onDisconnect: Function}`

    The renderer type used to render when state changes for a component. The recommended renderer is the default export from `@servicenow/renderer-snabbdom`.

-   **`view` \(optional\)**

    Type: Function.

    The view function to render when the component state changes.

-   **`transformState` \(optional\)**

    Type: Function.

    A transform function that shapes component state data before passing it to the view as an argument.


## Example

```
import {createCustomElement} from '@servicenow/ui-core';
import snabbdom from '@servicenow/ui-renderer-snabbdom';

createCustomElement('my-tag', {
	renderer: {type: snabbdom},
	view: () => <div>Hello World</div>
});
```

In most cases, use the default renderer.

