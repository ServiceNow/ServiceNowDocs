---
title: Configure experiences
description: Configure experiences by setting the properties that drive each instance and using the inline and admin editing surfaces to manage those values. You can arrange widgets into layout regions and apply themes to control appearance without touching code.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/configure-experiences.html
release: brazil
topic_type: concept
last_updated: "2026-09-30"
reading_time_minutes: 1
keywords: [Configure experiences]
breadcrumb: [Lux Development, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Configure experiences

Configure experiences by setting the properties that drive each instance and using the inline and admin editing surfaces to manage those values. You can arrange widgets into layout regions and apply themes to control appearance without touching code.

Topics in this section cover the configuration model, the configurable property types, the inline configuration modes, and the in-page editor that administrators use. Topics also cover how to edit and save page layouts, and how to apply themes to an app—from brand configuration to individual design tokens.

-   **[Configuration model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/configuration-model.md)**  
Lux makes a component's behavior configurable at 3 levels: code, admin policy, and individual preference without 3 separate systems to learn. You add one decorator, `@config`, to a class field to opt a property into all of it.
-   **[Configurable properties for Lux experiences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/configurable-properties.md)**  
A property becomes configurable and visible in the props pane when you add a decorator to it. The decorator options set the field type that the props pane renders, and also set the storage key that the resolved value is read back from.
-   **[Inline configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/inline-configuration.md)**  
Inline configuration turns a property a developer declares in code into something a customer admin can change on a live page, without a code change or a redeploy. An author picks one of 4 modes per property, and the framework stores and reads back the resulting values.
-   **[https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/admin-experience.md](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/admin-experience.md)**  

-   **[Layout configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/layout-configuration.md)**  
A config admin can restructure the layout of a page directly on the rendered page, without modifying code, by editing and persisting the regions a page exposes. This section covers the region and wrapper contract that makes a layout editable, what editing and persisting a layout costs, and how widgets get placed into regions.
-   **[Theming with Lux](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/theming.md)**  
Lux generates every theme token from a brand configuration. Developers set an app's default look in code, and admins can change tokens or assign themes per user without a rebuild.

**Parent Topic:**[Lux Development](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/lux-development-landing.md)

