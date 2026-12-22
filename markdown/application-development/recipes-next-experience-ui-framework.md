---
title: Recipes for Next Experience UI Framework
description: Learn about recipes for Next Experience UI Framework.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/recipes-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-11-18"
reading_time_minutes: 1
breadcrumb: [Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Recipes for Next Experience UI Framework

Learn about recipes for Next Experience UI Framework.

-   **Translations**

    Mark string literals for translation at build time with the t\(str\) method from the library-translate package, and enable translation-key prefixes for debugging.

-   **Interceptor pipeline**

    Use the interceptors array on an action handler to run additional effects before or after an action's main effect, creating a pipeline of effects.

-   **Shared behaviors**

    Decouple functionality that more than one component needs, such as drag-and-drop, into shared behaviors that any component can add through configuration.

-   **User markup**

    Use the slot feature to create simple or named slots in your component. Users can replace slots with their own markup and style it from either side of the shadow boundary.

-   **Action modifiers**

    Use action modifiers to regulate how frequently an action's effect handler runs when the action is dispatched at a high rate.

-   **HTTP requests**

    Use the createHttpEffect effect to make an HTTP request from a custom component and handle the response without managing the request internals.


