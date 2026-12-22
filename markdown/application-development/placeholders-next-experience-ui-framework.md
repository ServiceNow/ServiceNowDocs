---
title: Placeholders
description: Defer rendering of a Next Experience UI Framework component until it intersects the viewport, using the nowPlaceholderHeight and nowPlaceholderWidth properties to reserve its space until then.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/placeholders-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 1
keywords: [placeholders, nowPlaceholderHeight, nowPlaceholderWidth, viewport rendering]
breadcrumb: [Advanced, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Placeholders

Defer rendering of a Next Experience UI Framework component until it intersects the viewport, using the `nowPlaceholderHeight` and `nowPlaceholderWidth` properties to reserve its space until then.

To reduce the number of components rendered to only what is needed, you can defer the rendering of a component until it intersects the viewport.

Set `nowPlaceholderHeight`, `nowPlaceholderWidth`, or both to enable this behavior. Until the component instance intersects the viewport, the component does not render. Instead, it occupies the space defined by `nowPlaceholderHeight` and `nowPlaceholderWidth`, so the scrollbar remains as accurate as possible.

When the component instance intersects the viewport, the framework removes the placeholder height and width, calls the component's `view()` method, and renders the component into the DOM.

## Apply placeholders to a list of components

Use the following example to apply the placeholder properties to a list of components so that each list item does not render until it intersects the viewport.

```
createCustomElement('my-component', {
	view({listItems}) {
		return (
			<div>
				{listItems.map(listItem => (
					<my-list-item
						now-placeholder-height="100px"
						now-placeholder-width="200px"
						key={listItem.id}
						name={listItem.name}
					></my-list-item>
				))}
			</div>
		);
	}
});
```

## Set placeholders in a component's configuration

If you author the `my-list-item` component and want every instance of it to defer rendering until it intersects the viewport, set the properties in the component configuration.

```
createCustomElement('my-list-item', {
  properties: {
    nowPlaceholderHeight: {
      default: '50px'
    },
    nowPlaceholderWidth: {
      default: '100px'
    }
  },
  view() {
    return ...
  }
})
```

