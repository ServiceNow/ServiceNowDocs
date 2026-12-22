---
title: Request provisioning of an SFDC org with a ServiceNow CPQ environment
description: Learn how to submit a request through ServiceNow CPQ Support for environment setup.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/order-management/cpq-request-provisioning-of-an-sfdc-org-with-a-servicenow-cpq-environment.html
release: australia
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Request provisioning of an SFDC org with a ServiceNow CPQ environment

Learn how to submit a request through ServiceNow CPQ Support for environment setup.

## Before you begin

Role required: admin

## Procedure

1.  Install Salesforce CPQ version 244 or later.

2.  Provide the email address associated with a user in the org who will serve as the first Admin user.

    This user will grant other users access after they appear in the User Access list of users after attempting to log in.

3.  Create a user in the desired SFDC org for ServiceNow CPQ provisioning.

    The user should have permissions to install packages. If a ServiceNow CPQ user cannot be created, provide the My Domain URL of the org as well.

4.  Open a case by using the [ServiceNow Support portal](https://support.servicenow.com).

    In the request, provide the following details:

    -   The SFDC org ID \(Setup → Settings → Company Settings → Company Information → Salesforce.com Organization ID\)
    -   A short note explaining that you created a user with email and that we need to retrieve these credentials
    -   The My Domain URL of the org and the org ID, if a ServiceNow CPQ user cannot be created
    For step-by-step instructions for opening a support case, see [Create a case on Now Support for CPQ Customers](https://support.servicenow.com/kb?sys_kb_id=d67d3e71475d7a90f64de825126d4326&id=kb_article_view).

    ServiceNow CPQ Support and DevOps will notify you when the work is complete.


