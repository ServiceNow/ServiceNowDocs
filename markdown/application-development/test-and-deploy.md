---
title: Test and deploy a Lux app
description: A Lux app moves from your local machine to a ServiceNow instance through preview, testing, debugging, validation, and deployment.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/test-and-deploy.html
release: brazil
topic_type: concept
last_updated: "2026-09-30"
reading_time_minutes: 1
keywords: [Test and deploy]
breadcrumb: [Lux Development, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Test and deploy a Lux app

A Lux app moves from your local machine to a ServiceNow instance through preview, testing, debugging, validation, and deployment.

Topics in this section start with the ways to preview an experience and with testing an app locally with Vitest. They then cover debugging a running page with Lux DevTools and diagnosing slow pages. They close with the validation checks that run between a local build and a deployed instance, and with the deployment pipeline.

-   **[Ways to preview a Lux experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ways-to-preview-an-experience.md)**  
Four mechanisms show you an app before it ships, from the Lux Lab Preview panel to a local production build. No shareable preview link is available, and no server-side staging view exists separate from your local dev server or a deployed instance.
-   **[Test an app locally](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/test-an-app-locally.md)**  
Testing a page locally with Vitest catches loader and rendering failures before you deploy. Separate unit tests cover your data-fetching logic, and separate render tests cover the HTML your component produces.
-   **[https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/debug-an-experience.md](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/debug-an-experience.md)**  

-   **[https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/validation-checks-and-when-they-run.md](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/validation-checks-and-when-they-run.md)**  

-   **[Deploy to an instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/deploy-to-an-instance.md)**  
Getting a change onto a ServiceNow instance is a three-step pipeline: build the app, deploy its records, then verify the service and the app. The same pipeline runs from the command line, from Lux Lab, or ServiceNow Lux Lab for VS Code.

**Parent Topic:**[Lux Development](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/lux-development-landing.md)

