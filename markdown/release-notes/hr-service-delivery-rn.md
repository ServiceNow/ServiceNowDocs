---
title: Case and Knowledge Management release notes
description: Standardize how you document, interact with, and fulfill employee inquiries and requests using ServiceNow Case and Knowledge Management.Case and Knowledge Management enhancements and new features in the Brazil release.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/hr-service-delivery-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-09"
reading_time_minutes: 2
breadcrumb: [Employee Service Management release notes, Product release notes]
---

# Case and Knowledge Management release notes

Standardize how you document, interact with, and fulfill employee inquiries and requests using ServiceNow Case and Knowledge Management.

## About Case and Knowledge Management

-   Create, manage, and resolve HR cases efficiently — Create, manage, and resolve HR cases from a centralized platform for benefits, payroll, and talent acquisition.
-   Standardize documentation and service delivery — Build a searchable knowledge base to standardize HR processes and ensure consistent service delivery.
-   Optimize agent productivity — Equip HR agents with tools to prioritize cases, access knowledge articles, and resolve inquiries faster.
-   Route and track requests in real time — Route employee requests to the right agents based on skills and track case status in real time.
-   Leverage AI to improve efficiency — Use ServiceNow Otto AI to help HR agents and managers handle routine inquiries, suggest knowledge articles, and close cases faster.

See  for more information.

## Activation and other requirements

-   **Activation information**

    Activate Human Resources Scoped App: Core \[com.sn\_hr\_core\] if you have the admin role. This plugin includes demo data and activates related plugins if they are not already active.


**Parent Topic:**[Employee Service Management release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/employee-service-management-rn-landing.md)

## Brazil Early Availability

Case and Knowledge Management enhancements and new features in the Brazil release.

### What's new

-   ****

    Use AI-powered activity response generation to instantly create, review, and refine work notes and comments in HR cases.


-   ****

    The HR Service Delivery Implementation agent shortens the path from install to a working HR Service Delivery deployment using an AI-first, centralized, and intuitive admin experience.


-   ****

    The EmployeeWorks Web App now supports redesigned interface for few task types with integrated AI chat help. The supported task types are:

    -   Approval
    -   Checklist
    -   E-signature
    -   Schedule a meeting
    -   Mark When Complete
    -   Upload documents
    -   URL
    -   View video
    **Note:** Some Restricted Caller Access \(RCA\) records require manual approval for the feature to work as expected.

    E-signature support lets employees sign documents securely, with signed copies automatically saved to their records.

    **Note:** E-Signature credentials feature will only be supported from Australia Patch 8 and Brazil Patch 2 releases.

    The plugins required are:

    -   EmployeeWorks Web App license \(obtained either by Employee Slate \(built for Now Assist\) or ServiceNow EmployeeWorks Web App\)
    -   Case and Knowledge Management for EmployeeWorks plugin
    -   E-signature for EmployeeWorks plugin

### What's deprecated or removed

-   **HRSD Process Mining Content Pack deprecation**

    The HRSD Process Mining Content Pack application \(com.sn\_hr\_process\_optimization\) is now deprecated and no longer supported or available for new activation. The unified Process Mining Content Pack application replaces it and will auto-install when you upgrade to Brazil or later. The deprecated application will remain active in your instance after upgrade; migrate to the unified Process Mining Content Pack to access new functionality and continued support. No manual migration steps are required—existing configurations transfer automatically.

-   **HR Service Delivery Virtual Agent Conversations**

    Virtual Agent Conversations in HR Service Delivery is now deprecated and no longer supported or available for new activation. AI Native SKU's provides the latest experience for this functionality.

-   **Issue Auto resolution for HR**

    Issue Auto resolution for HR is now deprecated and no longer supported or available for new activation. AI Native SKU's provides the latest experience for this functionality.


-   **Predict service and transfer HR cases agentic workflow**

    The Predict service and transfer HR cases agentic workflow is no longer deployed, enhanced, or supported. The new Predict service and transfer HR cases AI workflow replaces it and will be available to install when you upgrade to Brazil or later.


