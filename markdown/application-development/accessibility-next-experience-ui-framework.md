---
title: Accessibility
description: Dispatch the ARIA\_LIVE\_REGION\_UPDATE\_REQUESTED action to announce dynamic content changes to assistive technologies in components built on Next Experience UI Framework.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/accessibility-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 3
keywords: [accessibility, ARIA live region, ARIA\_LIVE\_REGION\_UPDATE\_REQUESTED, ariaLiveRegionTriggers, screen reader]
breadcrumb: [Advanced, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Accessibility

Dispatch the `ARIA_LIVE_REGION_UPDATE_REQUESTED` action to announce dynamic content changes to assistive technologies in components built on Next Experience UI Framework.

Web accessibility is the practice of making your site or content usable by the largest possible population. Accessibility support ranges from enabling the best experience in popular browsers to enhancing the experience for a variety of assistive technologies. This makes web experiences easier for users with disabilities or in an unfavorable access environment.

## ARIA live regions

Components can have dynamically changing parts, such as updating text, an alert or notification that doesn't require user interaction, or other dynamic changes to the page. These changes are visually apparent to most users, but they aren't necessarily obvious to all users. ARIA live regions close this gap by providing a way to programmatically expose dynamic content changes so that assistive technologies, notably screen readers, can announce them.

Component authors dispatch the `ARIA_LIVE_REGION_UPDATE_REQUESTED` action with a required **message** property to use the ARIA-live accessibility feature.

**Note:** Creating separate live regions within individual components can cause live regions to overwrite each other, and can also introduce bugs where a live region becomes undiscoverable after the initial page load. Dispatching `ARIA_LIVE_REGION_UPDATE_REQUESTED` instead of managing your own live region has been tested to offer the best support.

## ARIA\_LIVE\_REGION\_UPDATE\_REQUESTED payload

Import `actionTypes` and `ariaLiveRegionTriggers` from `@servicenow/ui-core` to dispatch the action. The action payload supports the following properties.

-   **__message__**

    The content that screen readers announce. This value is a string.

-   **__type__**

    The politeness setting for the announcement. This value is either `polite` or `assertive`.

    -   **`polite`**

        Use this setting for most messages. Assistive technology announces polite changes at the next idle moment without interrupting the user.

    -   **`assertive`**

        Use this setting only for the most time-sensitive or critical notifications that require the user's immediate attention or that block their current work. Assistive technology immediately interrupts any other task to announce this content, which can be extremely disruptive.

-   **__replaceContent__**

    By default, the action appends the **message** content to the ARIA live region. Set this property to `true` to replace the existing content instead.

-   **__trigger__**

    An optional property that maps to the `aria-relevant` attribute, which describes the types of changes to an `aria-live` region that assistive technology should treat as relevant and announce. The value is a space-separated list of change types from the `ariaLiveRegionTriggers` enum. If you supply a value that isn't valid, the framework doesn't set the `aria-relevant` attribute on the element.


## ariaLiveRegionTriggers enum

The `ariaLiveRegionTriggers` enum, exported from `@servicenow/ui-core`, provides the valid values for the **trigger** property.

-   **`ARIA_LIVE_TRIGGER_ADDITIONS`**

    Announce added nodes within the live region.

-   **`ARIA_LIVE_TRIGGER_REMOVALS`**

    Announce removed nodes within the live region.

-   **`ARIA_LIVE_TRIGGER_TEXT`**

    Announce changes to text content within the live region.

-   **`ARIA_LIVE_TRIGGER_ALL`**

    Shorthand for `ARIA_LIVE_TRIGGER_ADDITIONS ARIA_LIVE_TRIGGER_REMOVALS ARIA_LIVE_TRIGGER_TEXT` combined.


For more information, see the [MDN reference for aria-relevant](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-relevant).

## Sample code

The following minimal component demonstrates dispatching `ARIA_LIVE_REGION_UPDATE_REQUESTED` to append or replace live region content, with either a polite or assertive announcement.

```
import {createCustomElement, actionTypes, ariaLiveRegionTriggers} from '@servicenow/ui-core';
const {ARIA_LIVE_TRIGGER_ADDITIONS} = ariaLiveRegionTriggers;
const {ARIA_LIVE_REGION_UPDATE_REQUESTED} = actionTypes;

createCustomElement('aria-live-demo', {
    . . .
    view: ({message, type_polite, type_assertive, type_trigger}, {dispatch}) => {
        return (
            <div>
                <h4> Append ARIA Live content (Default behavior)</h4>
                <button
                    on-click={() => {
                        dispatch(ARIA_LIVE_REGION_UPDATE_REQUESTED, {message, type: type_polite, trigger: type_trigger});
                    }}
                >
                    Dispatch Polite Update Action
                </button>
                <button
                    on-click={() => {
                        dispatch(ARIA_LIVE_REGION_UPDATE_REQUESTED, {message, type: type_assertive, trigger: type_trigger});
                    }}
                >
                    Dispatch Assertive Update Action
                </button>
                <h4> Replace ARIA Live content </h4>
                <button
                    on-click={() => {
                        dispatch(ARIA_LIVE_REGION_UPDATE_REQUESTED, {message, type: type_polite, replaceContent: true, trigger: type_trigger});
                    }}
                >
                    Dispatch Polite Update Action & replace the content
                </button>
                <button
                    on-click={() => {
                        dispatch(ARIA_LIVE_REGION_UPDATE_REQUESTED, {message, type: type_assertive, replaceContent: true, trigger: type_trigger});
                    }}
                >
                    Dispatch Assertive Update Action & replace the content
                </button>
            </div>
        );
    },
    setInitialState: () => (
        {
            type_polite: 'polite',
            type_assertive: 'assertive',
            type_trigger: ARIA_LIVE_TRIGGER_ADDITIONS,
            message: 'This is sample assertive message of aria live placeholder'
        }
    )

    . . .
});
```

