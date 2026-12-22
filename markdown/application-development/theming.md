---
title: Theming with Lux
description: Lux generates every theme token from a brand configuration. Developers set an app's default look in code, and admins can change tokens or assign themes per user without a rebuild.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/theming.html
release: brazil
topic_type: concept
last_updated: "2026-09-29"
reading_time_minutes: 1
keywords: [Theming]
breadcrumb: [Configure experiences, Lux Development, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Theming with Lux

Lux generates every theme token from a brand configuration. Developers set an app's default look in code, and admins can change tokens or assign themes per user without a rebuild.

-   **[Theming model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/theming-model.md)**  
Lux generates every color, radius, and font token from a small brand configuration, and a theme record can override any of those tokens per tenant.
-   **[Configure app-level theming](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/configure-app-level-theming.md)**  
Configure app-level CSS for styles that belong to the app and must stay the same regardless of the tenant or user-resolved theme. Lux supports two optional files for this, `tailwind.app.css` and `head.app.css`.
-   **[Configure theme-level theming](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/configure-theme-level-theming.md)**  
Configure brand colors, shape, theme-owned fonts, logos, favicons, and mobile color mappings in a `theme.js` module. Theme-level values can vary by tenant or user without a change to component code or an app rebuild.
-   **[Theme field reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/theme-field-reference.md)**  
The fields of a `theme.js` theme object set brand colors, neutral colors, shape, fonts, mobile color mappings, logos, and favicons. Each field's value determines the tokens and document resources that the theme generates.

**Parent Topic:**[Configure experiences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/configure-experiences.md)

