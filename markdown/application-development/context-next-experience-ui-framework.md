---
title: Next Experience UI Framework context
description: Share global-like data, such as theming, across components without passing properties down the component tree.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/context-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-16"
reading_time_minutes: 2
keywords: [UI Framework, context, createContext, updateContext]
breadcrumb: [Explore, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Next Experience UI Framework context

Share global-like data, such as theming, across components without passing properties down the component tree.

Context provides the ability to supply data to components without explicitly passing properties down through the component tree. Use context only for global-like data, such as theming. Use it sparingly, because it makes component reuse more difficult.

## Creating a context

Create a context by calling `createContext`:

```
import {createContext} from '@servicenow/ui-core';

const themeContext = createContext('now-theme', {
  default: {'--now-color--primary': '79,82,189'},
  schema: {
    properties: {
      '--now-color--primary': {
        type: 'string'
      }
    },
    required: ['--now-color--primary']
  }
});
```

A name, such as `'now-theme'`, is required. The second argument, which defines a default value and schema, is optional but recommended. `createContext` returns a `Symbol` that is used to uniquely identify the context.

## Updating context value

Set context at runtime using `updateContext`.

Components update context values using `updateContext`. `updateContext` is part of the `coeffects` object passed to effect functions and the helpers argument passed to the component's view function.

```
import themeContext from './themeContext'; // export is the return value of createContext
import {createCustomElement} from '@servicenow/ui-core';

createCustomElement('now-application', {
  actionHandlers: {
    'THEME_UPDATE_REQUESTED'({updateContext, action: {payload: {theme}}}) {
      updateContext({
        context: themeContext,
        value: theme
      });
    }
  }
});
```

## Getting context values

All components can read context. Context is resolved from a single source managed through `createContext` and `updateContext`.

`context` is part of the `coeffects` object passed to effect functions, and part of the `state` argument passed to the component's view function.

```
import themeContext from './themeContext'; // export is the return value of createContext
import {createCustomElement} from '@servicenow/ui-core';

createCustomElement('now-something', {
  view({context: {[themeContext]: theme}}) {
    return <div style={theme}>Hello.</div>;
  },
  actionHandlers: {
    'SOMETHING_HAPPENED'({context: {[themeContext]: theme}}) {
      console.log(theme);
    }
  }
});
```

## Example: using context for theming

The following example illustrates basic context usage: creating a theme context, updating it in response to a user selection, and reading it in a nested component.

```
import {createCustomElement, createContext} from '@servicenow/ui-core';
import snabbdom from '@servicenow/ui-renderer-snabbdom';

const themeContext = createContext('theme', {
  default: {'background-color': '#fff', color: '#000'},
  schema: {
    type: 'object',
    properties: {
      'background-color': {type: 'string'},
      'color': {type: 'string'}
    },
    required: ['background-color', 'color']
  }
});

createCustomElement('now-chrome', {
  properties: {
    themes: {schema: {type: 'object'}},
    selectedTheme: {}
  },
  renderer: {type: snabbdom},
  view: ({properties: {themes, selectedTheme}}, {dispatch}) => {
    return (
      <div>
        <div>
          <label>selected theme:</label>
          <select on-change={e => {
            dispatch('THEME_CHANGE_REQUESTED', {theme: e.target.options[e.target.selectedIndex].value});
          }}>
            {Object.keys(themes).map(theme => <option value={theme} selected={theme === selectedTheme}>{theme}</option>)}
          </select>
        </div>
        <slot></slot>
      </div>
    );
  },
  setInitialState({properties: {themes, selectedTheme}}) {
    return {themes, selectedTheme}
  },
  actionHandlers: {
    THEME_CHANGE_REQUESTED({state, context, action: {payload: {theme}}, updateContext, updateState}) {
      updateContext({
        context: themeContext,
        value: state.themes[theme]
      });
      updateState({
        path: 'selectedTheme',
        value: theme,
        operation: 'set'
      });
    }
  }
});

createCustomElement('now-application', {
  renderer: {type: snabbdom},
  view: ({context: {[themeContext]: theme}}) => {
    return (
      <div style={theme}>
        Hello, world!
      </div>
    );
  }
});

const themes = {
  dark: {'background-color': '#000', color: '#fff'},
  light: {'background-color': '#fff', color: '#000'}
};

document.body.innerHTML = `<now-chrome themes='${JSON.stringify(themes)}' selected-theme='light'><now-application></now-application></now-chrome>`;
```

