---
title: Type schema
description: Typecheck your Next Experience UI Framework components at runtime using JSON Schema validation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/type-schema-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-16"
reading_time_minutes: 1
keywords: [type schema, JSON Schema, schema validation, required properties, property dependencies]
breadcrumb: [Explore, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Type schema

Typecheck your Next Experience UI Framework components at runtime using JSON Schema validation.

Next Experience UI Framework supports typechecking your components at runtime using schema validation. If validation fails, the framework outputs a warning to the console. Validation runs only in development mode.

The schema API that the framework accepts adheres to the [JSON Schema specification](https://json-schema.org). Review the JSON Schema documentation for how to define schemas:

-   [JSON Schema documentation](https://json-schema.org/understanding-json-schema/)
-   [JSON Schema API specification](https://json-schema.org/specification.html)

## Examples

The following example typechecks a property:

```
// Typecheck your properties
import {createCustomElement} from '@servicenow/ui-core';

createCustomElement('example-typecheck', {
    properties: {
        visible: {
            schema: {type: 'boolean'}
        }
    }
});
```

You can also typecheck the payload of an action when it is dispatched:

```
createCustomElement('example-foo', {
    actions: {
        [ACTION_NAME]: {
            schema: {
                type: 'object',
                properties: {
                    visible: {type: 'boolean'},
                    width: {type: 'number'},
                    height: {type: 'number'}
                },
                required: ['visible', 'width', 'height'] // all properties on object are required
            }
        }
    }
});

// This call logs a warning because the payload does not match the schema (width and height are required fields)
dispatch(ACTION_NAME, {visible: true});
```

## Required properties

To make a property required, set `required: true` in the property configuration:

```
createCustomElement('example-foo', {
    properties: {
        visible: {
            required: true,
            schema: {type: 'boolean'}
        }
    }
});
```

## Property dependencies

If a property depends on other properties existing, you can define a dependency between two properties. For example, if the property `users` must be set whenever the property `userIndex` is set, define the relationship as follows:

```
createCustomElement('example-foo', {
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

For more information, see the official [JSON Schema object property dependencies](https://json-schema.org/understanding-json-schema/reference/object.html#property-dependencies) documentation. Under the hood, the framework groups all the different property schemas together into one schema of type `object`, and merges each dependencies declaration together into one.

## Supported types

Review the official [JSON Schema documentation](https://json-schema.org/understanding-json-schema/) to learn more about supported types.

JSON Schema supports the following types:

-   `boolean`
-   `string`
-   `number`
-   `integer`
-   `object`
-   `array`
-   `null`

## Type qualifiers

Schemas can accept additional qualifiers to restrict types further. For example, both `number` and `integer` accept the `minimum` and `maximum` modifiers. For more information about the modifiers each type accepts, see the official [JSON Schema documentation](https://json-schema.org/understanding-json-schema/), or the [JSON Schema validation documentation](https://json-schema.org/latest/json-schema-validation.html).

