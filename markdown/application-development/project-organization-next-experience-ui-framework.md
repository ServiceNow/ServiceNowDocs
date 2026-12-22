---
title: General guidelines for project organization
description: Follow these general guidelines to organize a Next Experience UI Framework project's files as it grows beyond a single component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/project-organization-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 2
keywords: [project organization, UI Framework, now-cli, project structure]
breadcrumb: [General guidelines, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# General guidelines for project organization

Follow these general guidelines to organize a Next Experience UI Framework project's files as it grows beyond a single component.

## Base structure

Use the `now-cli project` command to scaffold a UI Framework project. This command creates a starting structure similar to the following.

```
-src/
  -example-my-component/
      index.js
      tests/
// Other project files
```

`src/example-my-component/index.js` contains all aspects of the component's source, including the view and the call to `createCustomElement()`. As you and your team add more to these pieces, `index.js` becomes difficult to maintain. Follow these tips to keep your project maintainable and consistent with other teams.

## Tip 1: Move view to its own file

As you add more elements to the view, its JSX becomes harder to maintain. Create a separate `view.js` file under the component folder \(`src/example-my-component`\) and export the view function from it.

`view.js`:

```
const view = (state, dispatch) => {
    return <div>// view code goes here</div>;
};

module.exports = {view};
```

## Tip 2: Move createCustomElement\(\) to its own file

Use `createCustomElement()` to create a custom element for your component. The configuration object passed as its second argument contains the component's view, properties, actionHandlers, behaviors, styles, and more. For the same reason as Tip 1, move the call to `createCustomElement()` into its own file under `src/example-my-component`. The following example names this file `my-component.js`.

Your structure then becomes:

```
-src/
  -example-my-component/
      index.js
      my-component.js
      view.js
      tests/
// Other project files
```

## Tip 3: Implement actions, styles, and behaviors as separate files

Implement actions \(and actionHandlers\) in one file, and implement behaviors and styles each in their own file. The project structure then becomes:

```
-src/
  -example-my-component/
      index.js
      my-component.js
      actions.js
      behaviors.js
      styles.scss
      view.js
      tests/
// Other project files
```

## Tip 4: Import and export the custom element from index.js

Import the custom element into `index.js` and export it from there. This approach is particularly useful when your project contains multiple components, because it makes importing each component less verbose.

## Tip 5: Apply these tips to every component in a multi-component project

If your project contains multiple components, for example `example-foo`, `example-bar`, and `example-baz`, apply tips 1 through 4 to each one. The resulting structure looks like the following.

```
-src/
  -example-foo/
      index.js
      foo.js
      actions.js
      behaviors.js
      styles.scss
      view.js
      tests/
  -example-bar/
      index.js
      bar.js
      actions.js
      behaviors.js
      styles.scss
      view.js
      tests/
  -example-baz/
      index.js
      baz.js
      actions.js
      behaviors.js
      styles.scss
      view.js
      tests/
// Other project files
```

