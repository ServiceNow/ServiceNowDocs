---
title: Working with styles
description: Web component styles in Next Experience UI Framework are encapsulated, and you link them to a component through the styles configuration option.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/styles-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-16"
reading_time_minutes: 7
keywords: [styles, Sass variables, Now Design System, theming, CSS custom properties]
breadcrumb: [Explore, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Working with styles

Web component styles in Next Experience UI Framework are encapsulated, and you link them to a component through the styles configuration option.

Web component styles are encapsulated: styles don't bleed out of or into a component unless the component author explicitly allows it. You can use web component-specific pseudo selectors and patterns to style your components. For more information, see [Web Fundamentals: Self-Contained Web Components](https://developers.google.com/web/fundamentals/web-components/shadowdom#styling).

In UI Framework on Next Experience, you link styles to a component through the `styles` configuration option.

```
import {createCustomElement} from '@servicenow/ui-core';
import snabbdom from '@servicenow/ui-renderer-snabbdom';
import styles from './styles';

const view = ({properties: {name}}) => <p>Hello {name}!</p>;

createCustomElement('my-element', {
    renderer: {type: snabbdom},
    view,
    properties: {
        name: {
            default: 'Fred'
        }
    },
    styles: styles
});
```

## Using Now Design System styles

Your component can take advantage of Now Design System styles and rules by importing the following modules into your source:

```
@import '@servicenow/sass-kit/host';
@import '@servicenow/sass-utility/index';
```

`@servicenow/sass-kit/host` includes two types of Sass variables: system variables for color and font, and category variables for styling groups of components with similar functionality.

## Classes

To add a class to an element, use the `className` attribute:

```
<div className="my-class"></div>
```

If you use the default renderer \(snabbdom\), you can also use the `class` attribute to more easily toggle classes on an element:

```
// The following results in a div with just the class "foo"
<div class={{foo: true, bar: false}}></div>
```

**Note:** `class` and `className` are not intended to be used on the same element. Always use only one or the other.

## Theming for custom components

To enable theming for your project, define Sass variables and CSS custom properties for your custom components. After you deploy your project to an instance, Now Platform administrators can override the default values for your components' CSS custom properties in a Theme record.

**Note:** Themes can be applied only to components that render in CSM Configurable Workspace and to experiences created in App Engine Studio.

If your project uses only Next Experience components, you don't need to define custom Sass variables and CSS custom properties. Next Experience components are themable by default.

To enable theming for your custom component, create a file named `_theme.scss` in your project's `src` directory, alongside your `_now-component.scss` and `now-component.js` files. Use this `_theme.scss` file to define the Sass variables and CSS custom properties for your components. When you define Sass variables and CSS custom properties, follow these guidelines:

1.  Define a CSS custom property with the same name as the Sass variable.
2.  Provide a default value for each CSS custom property. You can set default values using Sass variables from `@servicenow/sass-kit/host`.
3.  Use your application scope's prefix as the namespace prefix for the Sass variable and CSS custom property. Don't use `now` or `sn` as a prefix; these namespaces are reserved for Next Experience components.

The following example shows how to define a Sass variable and CSS custom property in your project's `_theme.scss` file:

```
/* src/_theme.scss */

$x-mycompany-checkout-button--border-radius: var(
    --x-mycompany-checkout-button--border-radius,
    $now-actionable--border-radius
);
$x-mycompany-checkout-button--color: var(
    --x-mycompany-checkout-button--color,
    $now-color_text--tertiary
);
```

After you define your Sass variables in `_theme.scss`, use them in your component's main .scss file. Wrap colors in the `RGB()` function.

**Note:** The `RGB()` function must be uppercase, or you will encounter Sass compilation errors. The uppercase notation is valid CSS and prevents Sass from interpreting `RGB()` as one of its own built-in functions, such as `rgb()`.

```
/* src/_mycompany-checkout-button.scss */

@import '@servicenow/sass-kit/host';
@import './theme.scss';

.mycompany-checkout-button {
    border-width: 1px;
    border-style: solid;
    border-color: RGB($now-color_border--primary);
    border-radius: $x-mycompany-checkout-button--border-radius;
    color: RGB($x-mycompany-checkout-button--color);
    background-color: RGB($now-button--primary--background-color);
}
```

## System Sass variables

System Sass variables relate to color and font only. The following system Sass variables come with `@servicenow/sass-kit/host`. Each table lists the default RGB value for the variable; this topic doesn't include color swatch images.

## Primary colors

Use primary colors in your project to indicate the most important actions that users should take.

|Sass variable|Default value|
|-------------|-------------|
|`$now-color--primary-0`|`221,237,233`|
|`$now-color--primary-1`|`30,133,109`|
|`$now-color--primary-2`|`23,100,82`|
|`$now-color--primary-3`|`15,67,55`|

## Secondary colors

Use secondary colors to indicate actions that are complementary to primary actions. For example, you can use secondary colors for an Edit button when Create is the primary button.

|Sass variable|Default value|
|-------------|-------------|
|`$now-color--secondary-0`|`217,235,238`|
|`$now-color--secondary-1`|`1,119,142`|
|`$now-color--secondary-2`|`1,89,107`|
|`$now-color--secondary-3`|`1,60,71`|

## Neutral colors

Use neutral colors to provide a monochromatic palette that helps highlight primary and secondary colors. For example, you can use a neutral color for the background of a menu that contains primary and secondary actions as buttons.

|Sass variable|Default value|
|-------------|-------------|
|`$now-color_background--primary`|`255,255,255`|
|`$now-color_background--secondary`|`246,247,247`|
|`$now-color_background--tertiary`|`228,230,231`|
|`$now-color_divider--primary`|`135,147,148`|
|`$now-color_divider--secondary`|`172,180,181`|
|`$now-color_divider--tertiary`|`209,214,214`|
|`$now-color_text--primary`|`22,27,28`|
|`$now-color_text--secondary`|`66,80,81`|
|`$now-color_text--tertiary`|`99,114,116`|
|`$now-color_border--primary`|`135,147,148`|
|`$now-color_border--secondary`|`172,180,181`|
|`$now-color_border--tertiary`|`209,214,214`|

## Font family

The default value for `$now-font-family` defines which font family appears in every Next Experience component. For your component to use this default font family, set your component's `font-family` CSS property to either `$now-font-family` or the appropriate font family category Sass variable.

|Sass variable|Default value|
|-------------|-------------|
|`$now-font-family`|`'Source Sans Pro', sans-serif`|

## Category Sass variables

Category Sass variables relate to visual styling for several components that perform similar functions. The following category Sass variables come with `@servicenow/sass-kit/host`.

**Note:** Some Next Experience components inherit category Sass variables from more than one category.

## Menus

Menu components present options or contextual information to users. Components that inherit `menu` Sass variables by default include:

-   `now-popover`
-   `now-tooltip`
-   `now-dropdown-list`
-   `now-select`
-   `now-typeahead`

|Sass variable|Inherits by default|Default value|
|-------------|-------------------|-------------|
|`$now-menu--font-style`| |`normal`|
|`$now-menu--font-weight`| |`normal`|
|`$now-menu--font-family`|`$now-font-family`|`'Source Sans Pro', sans-serif`|
|`$now-menu--text-transform`| |`none`|
|`$now-menu--border-width`| |`1px`|
|`$now-menu--border-color`|`$now-color_border--secondary`|`172,180,181`|
|`$now-menu--border-radius`| |`2px`|
|`$now-menu--background-color`|`$now-color_background--primary`|`255,255,255`|

## Actionable

Actionable components execute commands or trigger events. Components that inherit `actionable` Sass variables by default include:

-   `now-button`
-   `now-button-bare`
-   `now-button-iconic`
-   `now-button-circular`
-   `now-button-stateful`
-   `now-split-button`
-   `now-dropdown`
-   `now-breadcrumbs`
-   `now-text-link`

|Sass variable|Inherits by default|Default value|
|-------------|-------------------|-------------|
|`$now-actionable--font-style`| |`normal`|
|`$now-actionable--font-weight`| |`normal`|
|`$now-actionable--font-family`|`$now-font-family`|`'Source Sans Pro', sans-serif`|
|`$now-actionable--text-transform`| |`none`|
|`$now-actionable--border-width`| |`1px`|
|`$now-actionable--border-radius`| |`0px`|

## Form controls

Form control components provide users with inputs that fetch data to provide to a form. Components that inherit `form-control` Sass variables by default include:

-   `now-checkbox`
-   `now-pill`
-   `now-radio-buttons`
-   `now-toggle`

|Sass variable|Inherits by default|Default value|
|-------------|-------------------|-------------|
|`$now-form-control--font-style`| |`normal`|
|`$now-form-control--font-weight`| |`normal`|
|`$now-form-control--font-family`|`$now-font-family`|`'Source Sans Pro', sans-serif`|
|`$now-form-control--text-transform`| |`none`|
|`$now-form-control--border-width`| |`1px`|
|`$now-form-control--border-radius`| |`0px`|

## Display types

Display type components present information to users through typographical styling. Components that inherit `display-type` Sass variables by default include:

-   `now-heading`
-   `now-label-value-inline`
-   `now-label-value-stacked`
-   `now-label-value-tabbed`
-   `now-modal`
-   `now-card-header`

|Sass variable|Inherits by default|Default value|
|-------------|-------------------|-------------|
|`$now-display-type--font-style`| |`normal`|
|`$now-display-type--font-weight`| |`normal`|
|`$now-display-type--font-family`|`$now-font-family`|`'Source Sans Pro', sans-serif`|
|`$now-display-type--text-transform`| |`none`|
|`$now-display-type--color`|`$now-color_text--primary`|`22,27,28`|

## Windows

Window components are containers that appear as an overlay on the main screen. Components that inherit `window` Sass variables by default include:

-   `now-modal`
-   `now-modeless-dialog`

|Sass variable|Inherits by default|Default value|
|-------------|-------------------|-------------|
|`$now-window--font-style`| |`normal`|
|`$now-window--font-weight`| |`normal`|
|`$now-window--font-family`|`$now-font-family`|`'Source Sans Pro', sans-serif`|
|`$now-window--text-transform`| |`none`|
|`$now-window--border-width`| |`1px`|
|`$now-window--border-color`|`$now-color_divider--secondary`|`172,180,181`|
|`$now-window--border-radius`| |`4px`|
|`$now-window--background-color`|`$now-color_background--primary`|`255,255,255`|

## Identifiers

Identifier components appear as iconography that represents objects or elements. Components that inherit `identifier` Sass variables by default include:

-   `now-avatar`
-   `now-icon`
-   `now-icon-presence`

|Sass variable|Inherits by default|Default value|
|-------------|-------------------|-------------|
|`$now-identifier--font-style`| |`normal`|
|`$now-identifier--font-weight`| |`normal`|
|`$now-identifier--font-family`|`$now-font-family`|`'Source Sans Pro', sans-serif`|
|`$now-identifier--text-transform`| |`none`|
|`$now-identifier--border-width`| |`1px`|
|`$now-identifier--border-radius`| |`0px`|

## Indicators

Indicator components provide extra contextual information to another component. Components that inherit `indicator` Sass variables by default include:

-   `now-badge`
-   `now-highlighted-value`

|Sass variable|Inherits by default|Default value|
|-------------|-------------------|-------------|
|`$now-indicator--font-style`| |`normal`|
|`$now-indicator--font-weight`| |`normal`|
|`$now-indicator--font-family`|`$now-font-family`|`'Source Sans Pro', sans-serif`|
|`$now-indicator--text-transform`| |`none`|
|`$now-indicator--border-width`| |`0px`|
|`$now-indicator--border-radius`| |`2px`|

## Loading

Loading components inform users of system work that is in progress. Components that inherit `loading` Sass variables by default include:

-   `now-loader`
-   `now-progress-bar`

|Sass variable|Inherits by default|Default value|
|-------------|-------------------|-------------|
|`$now-loading--font-style`| |`normal`|
|`$now-loading--font-weight`| |`normal`|
|`$now-loading--font-family`|`$now-font-family`|`'Source Sans Pro', sans-serif`|
|`$now-loading--text-transform`| |`none`|
|`$now-loading--border-width`| |`0px`|
|`$now-loading--border-radius`| |`0px`|
|`$now-loading--initial--background-color`|`$now-color--primary-1`|`30,133,109`|
|`$now-loading--border-color`|`$now-color--primary-2`|`23,100,82`|

## Navigation

Navigation components help users find information within an interface. Components that inherit `navigation` Sass variables by default include:

-   `now-content-tree`
-   `now-stepper`
-   `now-tabs`

|Sass variable|Inherits by default|Default value|
|-------------|-------------------|-------------|
|`$now-navigation--font-style`| |`normal`|
|`$now-navigation--font-weight`| |`normal`|
|`$now-navigation--font-family`|`$now-font-family`|`'Source Sans Pro', sans-serif`|
|`$now-navigation--text-transform`| |`none`|

## Containers

Container components box in and section off other components and elements. Components that inherit `container` Sass variables by default includes `now-card`.

|Sass variable|Inherits by default|Default value|
|-------------|-------------------|-------------|
|`$now-container--font-style`| |`normal`|
|`$now-container--font-weight`| |`normal`|
|`$now-container--font-family`|`$now-font-family`|`'Source Sans Pro', sans-serif`|
|`$now-container--text-transform`| |`none`|
|`$now-container--border-width`| |`1px`|
|`$now-container--border-color`|`$now-color_border--tertiary`|`209,214,214`|
|`$now-container--border-radius`| |`0px`|
|`$now-container--color`|`$now-color_background--primary`|`255,255,255`|

## View controls

View control components manage how content appears in an interface. Components that inherit `view-control` Sass variables by default include:

-   `now-accordion`
-   `now-pagination-control`

|Sass variable|Inherits by default|Default value|
|-------------|-------------------|-------------|
|`$now-view-control--font-style`| |`normal`|
|`$now-view-control--font-weight`| |`normal`|
|`$now-view-control--font-family`|`$now-font-family`|`'Source Sans Pro', sans-serif`|
|`$now-view-control--text-transform`| |`none`|
|`$now-view-control--border-width`| |`0px`|
|`$now-view-control--border-radius`| |`0px`|

## Messaging

Messaging components notify users of important information. Components that inherit certain `messaging` Sass variables by default include:

-   `now-alert`
-   `now-alert-list`

|Sass variable|Inherits by default|Default value|
|-------------|-------------------|-------------|
|`$now-messaging--font-style`| |`normal`|
|`$now-messaging--font-weight`| |`normal`|
|`$now-messaging--font-family`|`$now-font-family`|`'Source Sans Pro', sans-serif`|
|`$now-messaging--text-transform`| |`none`|
|`$now-messaging--border-width`| |`1px`|
|`$now-messaging--border-color`|`$now-color_border--secondary`|`172,180,181`|
|`$now-messaging--border-radius`| |`4px`|
|`$now-messaging--background-color`|`$now-color_background--primary`|`255,255,255`|

