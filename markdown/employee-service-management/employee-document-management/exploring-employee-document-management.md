---
title: Exploring Employee Document Management
description: With Employee Document Management, you can streamline document management and maintain documents with integrity, accuracy and access controls.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/employee-document-management/exploring-employee-document-management.html
release: brazil
product: Employee Document Management
classification: employee-document-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Employee Document Management, HR Documents, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Exploring Employee Document Management

With Employee Document Management, you can streamline document management and maintain documents with integrity, accuracy and access controls.

## Streamline management of employee documents

-   Centralize files that are currently stored on multiple cases.
-   Automatically or manually move employee documents from a case to the employee file.
-   Find documents using metadata tags.
-   Place legal holds on all documents for an employee \(HR profile\), or for all documents by document type.
-   Define who can access what documents.
-   Define retention policies that determine how long to retain employee documents and prevent purging for legal holds.
-   Define when to purge documents.

## Configure Employee Document Management

The base system provides pre-configured records that can be used immediately to expedite the configuration of Employee Document Management.

\[Omitted image "doc-type.png"\] Alt text: Document type structure showing topic detail, security policy, and retention policy under document type.

## Employee document definitions

To use Employee Document Management, you must define the following:

-   Document type: Defines how documents are categorized and are associated with Center of Excellence \(COE\), topic categories, and topic details. For example, you can create a document type for all documents related to Total Rewards or for each benefit. Document types also determine who can access, how long to retain, and if a legal hold is in effect.
-   Retention periods: Defines how long to keep an employee document based on regulations or company policy.
-   Retention policies: Combined with a retention period and criteria, determines how long to retain an employee document.
-   Security policies: Determines who can view, create, move, or authorize to purge employee documents.

You can configure employee documents to automatically move to the document repository when an HR case is completed and closed.

## Administrator, agent, and employee access to Employee Document Management

There are multiple levels of access for Employee Document Management.

-   Administrators configure the Employee Document Management application.
-   Agents upload employee documents on behalf of employees or as part of a case.
-   Employees who can upload and view their documents.

Employee Document Management administrators assign appropriate roles to employees who require access to employee documents. The security policy determines access and purge authorization.

The document type and the associated retention policy and retention period determine when to purge employee documents. The security policy can require approval to purge. The security policy requires a user to belong to the group that has purge authorization.

Legal holds can be placed on HR profiles. Legal holds prevent employee documents from being purged. You can also place and manage legal holds by document type. Managing by document type provides bulk-processing for increased efficiency.

## Employee Document Management for agents

Employee Document Management agents can:

-   Search for existing employee documents using different filters.
-   Place or upload employee documents directly into the repository.
-   When your company is also using HR Service Delivery, you can move employee documents from the HR case form to the repository. Employee documents can also be configured to automatically move when an HR case is closed.

## Employee access

Employees can view their own employee documents when the document type provides employee access. Employee documents are also available on HR cases and the Service Portal or Employee Service Center profile page. See [Define policies for a document type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/employee-document-management/hr-doc-management-config.md).

