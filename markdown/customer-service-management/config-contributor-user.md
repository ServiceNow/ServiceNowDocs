---
title: Configure contributor users
description: The CSM Contributor User plugin enables you to engage middle office teams in resolving customer issues and requests.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/config-contributor-user.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [User management, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure contributor users

The CSM Contributor User plugin enables you to engage middle office teams in resolving customer issues and requests.

## Before you begin

Role required: admin

## About this task

With the provided roles, relationships, and user profile attributes, contributors can report and follow up on cases created for customers, service organizations, or themselves.

The CSM Query Rules plugin \(com.snc.csm\_query\_rules\), which brings in the Query Rules framework plugin \(com.snc.query\_rules\), is installed with Customer Service Management. Contributor users rely on query rules, so confirm that the sn\_cs\_queryrules.use\_query\_rules property is true, as described in the last step \(that is, Step 4\). The CSM Contributor User plugin is moved to App Store beginning with the Australia release. For more information, see [CSM Query Rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-query-rules.md).

## Procedure

1.  Activate the CRM Contributor User plugin \(com.snc.csm\_contributor\_user\).

    **Important:** Starting with v2.6, the CSM Contributor User \(com.snc.csm\_contributor\_user\) plugin has been renamed to CRM Contributor User \(com.snc.csm\_contributor\_user\).

2.  Assign the contributor user roles to middle office users.

    For more details on the contributor user roles and their privileges, see [Contributor users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/customer-service-contributor-users.md) and [Contributor user roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-contributor-user-roles.md).

3.  Create relationships.

4.  Confirm the **sn\_cs\_queryrules.use\_query\_rules** property is set to true.


**Related topics**  


[Contributor users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/customer-service-contributor-users.md)

[Contributor user roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-contributor-user-roles.md)

