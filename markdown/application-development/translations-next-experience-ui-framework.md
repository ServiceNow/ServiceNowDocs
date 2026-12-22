---
title: Translations
description: Mark string literals for translation at build time with the t\(str\) method from the library-translate package, and enable translation-key prefixes for debugging.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/translations-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 1
keywords: [translations, t function, prefixTranslations]
breadcrumb: [Recipes, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Translations

Mark string literals for translation at build time with the t\(str\) method from the library-translate package, and enable translation-key prefixes for debugging.

Use the `t(str)` method from the `@servicenow/library-translate` package to mark a string literal for translation during the build. At runtime, in a supported scoped app with a translation template, `t(str)` replaces the string literal with the translated value.

## Installation

```
npm install @servicenow/library-translate -E
```

## Usage

```
import {createCustomElement} from '@servicenow/ui-core';
import snabbdom from '@servicenow/ui-renderer-snabbdom';
import {t} from '@servicenow/library-translate';

createCustomElement('my-element', {
	renderer: {type: snabbdom},
	view: ({properties}) => {
		const {greeting, name} = properties;
		return <p>{t("{0}, {1}! I'm speaking your langauge!", greeting, name)}</p>;
	},
	properties: {
		greeting: {},
		name: {}
	}
});
```

## Prefixes

To enable prefixes, run your component as follows:

```
now-cli develop --env.prefixTranslations
```

Alternatively, you can add `__TRANSLATIONS_PREFIX_ENABLED__ = true` to the window.

Once enabled, strings passed into `t(...)` are prefixed with `SNT:`.

