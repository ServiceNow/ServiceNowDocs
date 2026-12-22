---
title: Counter example
description: Build a simple counter component that increments and resets a tally value, and see how state, updateState, and styles work together in Next Experience UI Framework.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/counter-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 2
keywords: [counter example, updateState, state, custom element]
breadcrumb: [Examples, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Counter example

Build a simple counter component that increments and resets a tally value, and see how state, updateState, and styles work together in Next Experience UI Framework.

This beginner-level example builds on the concepts covered in Main Concepts. It creates a simple counter component that increments a tally count and resets it back to zero.

The finished component displays a heading, an **Increment** button, a **Clear** button, and the current tally value below them.

## Specs

The example creates a single custom element, `example-counter`. That's all you need to demonstrate state and `updateState`.

## Set up the project

1.  Create a new directory named `example-component-counter` and change to it.
2.  Run `now-cli project`.
3.  When prompted, provide the following values:

    -   Package/repository name: `example-component-counter`
    -   Description: `Just a simple counter`
    -   Custom element \(component\) name: `example-counter`

The generator creates an empty component for you to build out. Open `example-component-counter` in your IDE and navigate to `src/example-counter/index.js`.

## Fill out the counter component

1.  Add content to the view. Change the `return` statement to:

    ```
    return (
    	<div>
    		<h2>Click Counter</h2>
    		<span>
    			<button type="button">Increment</button>
    		</span>
    		<span>
    			<button type="button">Clear</button>
    		</span>
    		<div>Value: </div>
    	</div>
    );
    ```

    The buttons don't do anything yet, and the value isn't bound to any data. This example uses the native `button` tag instead of the `now-button` component. In a production component, import and use Now Design System components instead.

2.  Add `tally` as a field in state by providing an initial value under `setInitialState` in the `createCustomElement()` configuration:

    ```
    createCustomElement('example-counter', {
    	//...
    	setInitialState() {
    		return {tally: 0};
    	}
    });
    ```

    This gives `tally` an initial value of `0`.

3.  In the view implementation, `state` is injected as a parameter, along with `updateState` as a helper. Destructure `tally` off `state` and add it to the rendered `<div>` element:

    ```
    const view = (state, {updateState}) => {
    	const {tally} = state;
    	return (
    		<div>
    			<h2>Click Counter</h2>
    			<span>
    				<button type="button">Increment</button>
    			</span>
    			<span>
    				<button type="button">Clear</button>
    			</span>
    			<div>Value: {tally}</div>
    		</div>
    	);
    };
    ```

    Tally now reads `0`, but it's stuck there until the buttons do something.

4.  Wire up the **Increment** and **Clear** buttons so they update the tally when clicked. Each button's `on-click` handler calls `updateState` to change the state value.

    The general pattern looks like this:

    ```
    <button
    	type="button"
    	on-click={
    		() =>  updateState(/* update the property value */)
    	}>Increment
    </button>
    ```

    The **Increment** button increases `tally` by one on each click:

    ```
    <button
    	type="button"
    	on-click={
    		() =>  updateState({tally: (tally + 1)})
    	}>Increment
    </button>
    ```

    The **Clear** button resets `tally` back to zero:

    ```
    <button
    	type="button"
    	on-click={
    		() => updateState({tally: 0})
    	}>Clear
    </button>
    ```

5.  Apply these changes to the view. Clicking **Increment** now increases the value on Tally, and clicking **Clear** resets Tally to `0`.
6.  Conclude the example by adding styles to the component. Create a SCSS file named `counter.scss` in the `src/` directory:

    ```
    .counter {
    	margin: 15px;
    }
    
    h2 {
    	font-family: Arial;
    	color: seagreen;
    }
    
    button {
    	margin: 4px;
    	padding: 8px;
    	border: 1px solid darkgray;
    }
    
    h3 {
    	align-content: center;
    	font-size: 16px;
    	margin: 12px;
    }
    ```

7.  Import the stylesheet and register it with the `createCustomElement()` configuration object under the `styles` array:

    ```
    import style from './counter.scss';
    
    createCustomElement('example-counter', {
    	renderer: {type: snabbdom},
    	view,
    	setInitialState() {
    		return {tally: 0};
    	},
    	styles: style
    });
    ```


## Conclusion

The finished component displays a styled heading, the **Increment** and **Clear** buttons, and the current tally value below them. The heading renders in a green serif-free font. The buttons have a light border and consistent spacing. This example demonstrates how to handle an element click by updating state, and shows `styles`, `state`, and `updateState` working together.

