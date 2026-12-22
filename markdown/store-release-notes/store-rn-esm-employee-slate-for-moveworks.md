---
title: Employee Slate for Moveworks release notes
description: Version history for the ServiceNow Employee Slate for Moveworks application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-esm-employee-slate-for-moveworks.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 6
breadcrumb: [ServiceNow Store - Employee Service Management version history release notes, ServiceNow Store version history release notes]
---

# Employee Slate for Moveworks release notes

Version history for the ServiceNow® Employee Slate for Moveworks application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 1.7.1 - December 2026**
    -   New:
        -   Favorites capability in EmployeeWorks. Employees can now favorite knowledge articles, catalog items, topic pages, and apps throughout EmployeeWorks, including references in assistant answers. A centralized Favorites page is available with search and filtering by type. Mobile support is included. Existing Employee Center favorites are available in EmployeeWorks from day one, and previously saved links continue to work. Admins can configure which content types are favoritable. Access rules are enforced on every view, and actions such as adding, opening, and removing favorites are tracked.
        -   Header action buttons for Moveworks. Header action buttons are now available in the Moveworks experience, enabling quick access to key actions.
        -   Delegate availability in preferences tab. The preferences tab in EmployeeWorks now displays delegate availability for the Moveworks experience.
        -   Rewrite rules for catalog, knowledge, and topics. Rewrite rules have been created to ensure card clicks work correctly for catalog, knowledge, and topic pages.
    -   Changed:
        -   Enhanced Explore page and flyout coverage. End-to-end automated tests now validate the Browse features, ensuring reliability and consistent user experience. Visual automation coverage has been expanded for the Explore page and Explore flyout, including new scenarios and baseline updates.
        -   ESLint plugin upgrades and configuration improvements. ESLint plugins for accessibility, style, translation, app, and SSR have been updated to the latest versions. Lint configurations are now seeded from plugin presets, and a custom-element tag prefix has been added for improved maintainability. The admin console description has been updated.
-   **Version 1.6.6 - November 2026**
    -   Added the EmployeeWorks experience in Now Mobile support
    -   Fixed issues across the mobile experience, page loading, and navigation
    -   Fixed accessibility issues across the sidebar, Browse, and catalog
-   **Version 1.6.3 - November 2026**
    -   View tasks, requests, and topics from all connected ServiceNow instances in EmployeeWorks.
    -   See tasks and requests from connected instances in one place.• Browse topics from connected instances with admin settings for handling topic collisions.
-   **Version 1.5.2 - October 2026 \(Australia\)**
    -   View tasks and approvals across the EmployeeWorks Web App assistant along with the Tasks and Requests page. It includes delegated and customer-defined task types, with actions that could be completed in split view.
    -   Browse topics on the mobile app as an employee. Choose from different topic templates to organize and present content as the service owner.
    -   Set a single corner-radius style from the Admin Console to apply consistent branding across cards, buttons, and form fields in EmployeeWorks for your organization.
-   **Version 1.1.15 - October 2026 \(Zurich\)**
    -   View tasks and approvals across the EmployeeWorks Web App assistant along with the Tasks and Requests page. It includes delegated and customer-defined task types, with actions that could be completed in split view.
    -   Browse topics on the mobile app as an employee. Choose from different topic templates to organize and present content as the service owner.
    -   Set a single corner-radius style from the Admin Console to apply consistent branding across cards, buttons, and form fields in EmployeeWorks for your organization.
-   **Version 1.4.3 - September 2026 \(Australia\)**
    -   Directory template: New landing-page layout guides employees through topic subtopics for clearer content pathways.
    -   Breadcrumb navigation: Employees can now easily navigate through the topic hierarchy with contextual breadcrumb links.
    -   Ask Otto name configuration: Admins can customize the displayed assistant name while supporting the configured Moveworks bot-friendly name by default.
    -   Browse UI refinements: Visual and usability improvements across Browse deliver a more consistent and polished experience.
    -   Inline admin configuration: Admins can now edit Browse options, Quick Links, Knowledge, and Applications directly without navigating to separate configuration records.
    -   Image auto-compression: Images are automatically compressed and optimized per display context \(thumbnail, carousel, hero feed\).
    -   Task delegation: Employees can now delegate tasks to colleagues directly from the task details view.
    -   Person card report counts: Person cards in the org chart now display total report count alongside direct report count by default.
    -   Home page background theming: Admins can set home page backgrounds per theme in the Admin Console, enabling different audiences to have distinct visual experiences.
-   **Version 1.3.3 - August 2026 \(Australia\)**
    -   Introduced topic-based content discovery with category-based navigation in Employee Slate, updating the browse experience.
    -   Enhanced org charts with responsive layouts, profile cards redesign, and team visualization.
    -   Provided field visibility controls on knowledge articles.
    -   Introduced configuration scope controls so task configs and Lit-based action widgets can independently target Employee Center or Employee Slate, enabling teams to ship new configs with existing mappings.
    -   Introduced task record preprocessing for skills to fetch context, enrich records, and format output before skill invocation.
    -   Rebranded Now Assist, Moveworks, and AI Experience to Otto for consistency.
-   **Version 1.1.12 - August 2026 \(Zurich\)**
    -   Introduced topic-based content discovery with category-based navigation in Employee Slate, updating the browse experience.
    -   Enhanced org charts with responsive layouts, profile cards redesign, and team visualization.
    -   Provided field visibility controls on knowledge articles.
    -   Introduced configuration scope controls so task configs and Lit-based action widgets can independently target Employee Center or Employee Slate, enabling teams to ship new configs with existing mappings.
    -   Introduced task record preprocessing for skills to fetch context, enrich records, and format output before skill invocation.
    -   Rebranded Now Assist, Moveworks, and AI Experience to Otto for consistency.
-   **Version 1.2.0 - July 2026 \(Australia\)**
    -   This release provides the following updates:
        -   Enhanced Org chart and profile with visual updates and profile image edits
        -   Introduced an option to configure a custom AI insights skill
        -   Introduced Home page widget configuration from the admin console, starting with Quick links
        -   Improved performance and accessibility support
        -   Introduced a mandatory consent where you can accept terms and conditions on the portal based on the Moveworks consent enforcement
-   **Version 1.1.4 - July 2026 \(Zurich\)**
    -   This release provides the following updates and enhancements:
        -   Enhanced Org chart and profile with visual updates and profile image edits
        -   Introduced an option to configure a custom AI insights skill
        -   Enhanced the Approval checklist skill with its default admin configuration to On-Demand for Employee Slate
        -   Introduced Home page widget configuration from the admin console, starting with Quick links
        -   Improved performance and accessibility support
        -   Introduced a mandatory consent where you can accept terms and conditions on the portal based on the Moveworks consent enforcement
-   **Version 1.1.2 - June 2026 \(Australia\)**
    -   This release provides the following enhancements and improvements:
        -   Enhanced accessibility support
        -   Performance improvements
        -   Support for L10n
        -   Enhanced telemetry support for tracking user behavior
        -   Enhanced the home page layout with auto-adjust flexibility based on the widgets count
        -   Enhanced Admin configuration to support Tasks and requests \(fka Inbox\), To-dos task type configurations
-   **Version 1.0.7 - June 2026 \(Zurich\)**
    -   This release provides the following enhancements and improvements.
        -   Enhanced accessibility support
        -   Performance improvements,
        -   Support for L10n
        -   Enhanced telemetry support for tracking user behavior
        -   Enhanced the home page layout with auto-adjust flexibility based on the widgets count.
        -   Enhanced Admin configuration to support Tasks and requests \(fka Inbox\), To-dos task type configurations.
-   **Version 1.0.2 - May 2026**

    A Moveworks powered, conversation-first employee experience where every interaction is personalized to the individual—dynamically surfacing the content, answers, and actions they need, across all system they work in, the moment they need it.


**Parent Topic:**[ServiceNow Store - Employee Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-esm.md)

