---
title: Next Experience UI Framework component properties
description: Properties are the mechanism for passing data into a UI Framework on Next Experience component. Property values can be primitives, or, when using JSX, complex data structures such as objects and arrays.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/properties-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-16"
reading_time_minutes: 5
keywords: [properties, property configuration, schema, computed properties, shouldRenderWhenSet]
breadcrumb: [Explore, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Next Experience UI Framework component properties

Properties are the mechanism for passing data into a UI Framework on Next Experience component. Property values can be primitives, or, when using JSX, complex data structures such as objects and arrays.

## Properties versus attributes

Components are encapsulated: the custom element is the boundary, so any data required to configure the component needs to be passed to the component. It is important to understand the difference between properties and attributes, especially in the contexts in which components operate, HTML and JSX. JSX allows for the passing of primitives or complex data structures, such as objects, to properties. HTML allows only for the passing of a string via attributes, which are mapped to instance properties by UI Framework on Next Experience. However, there are configuration options for parsing HTML attribute values as they are mapped to properties.

Most components run in UI Builder. UI Builder sends an initial HTML body to the browser containing a component tree that represents a page.

JSX is currently the only context besides HTML, but other view and rendering technologies might exist in the future.

## Defining properties

Properties are defined in the custom element configuration and are passed into the `view` via the `state` argument.

```
import {createCustomElement} from '@servicenow/ui-core';
import snabbdom from '@servicenow/ui-renderer-snabbdom';

const view = state => {
    const {properties} = state;
    return <h1>Hello {properties.name}</h1>;
};

createCustomElement('my-element', {
    renderer: {type: snabbdom},
    view,
    properties: {
        name: {default: 'Fred'}
    }
});
```

## Configuration options

You can configure property definitions with options to handle common use cases.

`default`

Type: Any.

A default value can be defined for a property.

```
// If the name property is not passed
// then the property value will default to "Fred".
properties: {
    name: {default: 'Fred'}
}
```

`schema`

Type: Object.

A [JSON Schema](https://json-schema.org/) describing the type of the property. In development, Next Experience UI Framework type checks the property value against this schema and logs a warning if the types do not match.

`required`

Type: Boolean.

Defaults to `false`. Setting this option to `true` makes the property required, meaning it must be set to a value. If a required property is not set, a warning is logged in development.

`dependencies`

Type: string\[\].

If certain properties depend on other properties existing, you can define dependencies between two properties. For example, if the property `users` must be set when the property `userIndex` is set, you can define the relationship as follows.

```
createCustomElement('sn-example', {
    properties: {
        userIndex: {
            schema: {type: 'integer'},
            dependencies: ['users']
        },
        users: {
            schema: {
                type: 'array',
                items: userSchema
            }
        }
    }
});
```

Internally, all the different property schemas are grouped together into one schema of type `object`, and each dependency declaration is merged into that schema.

`reflect`

Type: Boolean.

When a property is set, the value can be reflected to the corresponding HTML attribute, which is useful for cases like accessibility. `reflect` is `false` by default, but for a limited, finite subset of keys that overlap with HTML attribute keys, it is `true` and cannot be set to `false`.

```
properties: {
    name: {
        default: 'Fred',
        reflect: true
    }
}
```

**Note:** Reflection is costly because it updates the DOM every time the component's state changes. Use reflection only if the corresponding attribute needs to be updated for accessibility purposes.

`computed`

Type: Function.

A property value can be computed based on the current state of a component.

**Note:** State values returned from `setInitialState` are not available in the `computed()` arguments, because computed properties are resolved first in order to be available to `setInitialState`.

```
properties: {
    fullName: {
        computed({properties: {fname, lname}}) {
            return `${fname} ${lname}`;
        }
    }
}
```

Computed properties are evaluated at render time and are not persisted to the component's state.

`unstableParse`

Type: Boolean.

Deprecated; use type schema instead. You can configure a property to have its value parsed when it is passed in via an attribute. This is useful when a component relies on a primitive, such as a number, or a complex data structure, such as an array.

```
properties: {
    users: {
        unstableParse: true
    }
}
```

`unstablePreserveEmptyStr`

Type: Boolean.

Deprecated; use type schema instead. Preserves an empty string when the attribute or property is present, instead of converting the value to a boolean. This is useful for a `value` property.

```
properties: {
    value: {
        unstablePreserveEmptyStr: true
    }
}
```

`selectable`

Type: Boolean.

A property value can be made selectable by setting the `selectable` option. A component can select, or point to, a selectable property and map its value to a local property.

**Note:** `@` is a reserved keyword used by selectable properties.

```
properties: {
    name: {
        default: 'Joe',
        selectable: true
    }
}
```

`shouldRenderWhenSet`

Type: Boolean.

Controls whether a change to the property value triggers a component render. The default value is `true`.

```
properties: {
    name: {
        default: 'Joe',
        shouldRenderWhenSet: false
    }
}
```

`resolveRef`

Type: Boolean.

When the property value is `ref` for a property with the `resolveRef` config option set, the property value is automatically mapped to `ref.current` by UI Framework on Next Experience.

**Note:** The component re-renders automatically when `ref.current` changes.

```
properties: {
    targetRef: {
        default: null,
        resolveRef: true
    }
}
```

`deepCompare`

Type: Boolean.

By default, property values are compared using strict/referential `===` equality when deciding whether the component should re-render. This option enables an alternative approach using a deep/structural `isEqual` check. This avoids extraneous re-rendering for cases where new references to equivalent objects or arrays are passed as properties.

```
properties: {
    name: {
        default: {first: 'Fred', last: 'Luddy'},
        deepCompare: true
    }
}
```

## Updating properties

Aside from passing new properties in via JSX or attributes via HTML, a component can update properties internally by calling the `updateProperties` helper from a view or an effect.

```
import {createCustomElement} from '@servicenow/ui-core';
import snabbdom from '@servicenow/ui-renderer-snabbdom';

const view = ({properties: {name}}, {updateProperties}) => (
    <button on-click={e => updateProperties({name: 'Slartibartfast'})}>Hello {name}!</button>
);

createCustomElement('my-element', {
    renderer: {type: snabbdom},
    view,
    properties: {
        name: {default: 'Fred'}
    }
});
```

Avoid setting properties internally as opposed to having them passed down externally. This functionality primarily exists for unmanaged primitive components and to support complex ARIA use cases.

