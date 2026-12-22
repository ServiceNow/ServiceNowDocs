---
title: Build with Lux
description: You build a Lux app in code, starting from its pages. A page is a Lit web component that Lux registers as a route based on where you put its file.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/build-with-lux.html
release: brazil
topic_type: concept
last_updated: "2026-09-30"
reading_time_minutes: 1
keywords: [Build with Lux]
breadcrumb: [Lux Development, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Build with Lux

You build a Lux app in code, starting from its pages. A page is a Lit web component that Lux registers as a route based on where you put its file.

Use page variants to let more than 1 page module claim the same route. Topics in this chapter also cover layouts and editable regions, making a component property configurable inline, and authoring widgets. They close with components: their fundamentals, their lifecycle, and how to make 1 reusable across pages and apps.

-   **[Create a page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-a-page.md)**  
Add a page to a Lux app. A page is a Lit web component that Lux registers as a route based on where you put its file.
-   **[Lux Page variants](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/page-collections.md)**  
A page collection lets more than one page module claim the same route. Lux determines which one to serve, per request, per user, instead of you branching a single `render()` on role checks.
-   **[Layouts and editable regions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/layouts-and-editable-regions.md)**  
A layout wraps every page in your app's chrome \(header, sidebar, footer\) while pages render only their own content. Within a page, a region composes widgets into a structured arrangement that a visual editor can rearrange later.
-   **[Lux widgets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/widgets.md)**  
A widget in Lux is a custom UI unit authored for a specific application. The platform ships no widgets; every widget on an instance was authored for an app.
-   **[https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-a-component.md](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-a-component.md)**  


**Parent Topic:**[Lux Development](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/lux-development-landing.md)

