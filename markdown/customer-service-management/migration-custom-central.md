---
title: Customer Central
description: Learn about how CSM Agent Workspace Customer Central functions with CSM Configurable Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/customer-service-management/migration-custom-central.html
release: australia
topic_type: concept
last_updated: "2026-10-25"
reading_time_minutes: 1
breadcrumb: [Migrate Agent Workspace features to CSM/FSM Configurable Workspace, Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CSM Configurable Workspace, Organize agent workspaces, Configure, Customer Service Management]
---

# Customer Central

Learn about how CSM Agent Workspace Customer Central functions with CSM Configurable Workspace.

Customer Central displays all the touch points that a customer has had with a contact center in the form of information cards.

In CSM Configurable Workspace, Customer Central is available on interaction, case, account, contact, and consumer records.

-   Set up the Customer Information view in CSM Configurable Workspace using [Guided Setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/cust-central-configure-info-tab.md).
-   Set up the Customer Information view in CSM Agent Workspace using [Guided Setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/configure-information-tab.md).

|Legacy table name|UIB table name|
|-----------------|--------------|
|sys\_declarative\_action\_assignment|sys\_ux\_screen|

## Verify and extend Customer Central after migration

Role required: admin

**Procedure**

1.  Open an interaction record in CSM Configurable Workspace and confirm that the Customer Central panel displays the customer information cards correctly.
2.  Open a case record and check whether the Customer Central tabs appear.
3.  Navigate to **All** &gt; **Customer Service** &gt; **Administration** &gt; **Guided Setup**, select **Get Started**, and use the **Customer Central - Customer Information for CSM Configurable Workspace** category to complete the Customer Central configuration tasks.
4.  Verify that Customer Central appears correctly on each record type that your agents use.

## Tips for Customer Central

Customer Central shows customer data in two views: Customer Information and Customer History.

-   In the Customer Information view, include only the critical customer information that agents need quick access to, such as specific reports, lists, and records.
-   To keep both views up to date, set the number of days of data to display, as described in [Set the number of days of data to display](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-custom-central.md).
-   When you configure the Customer History view, set the application scope to **Customer Central**.

## Set the number of days of data to display

The setting applies to both the Customer Information and Customer History views.

Role required: admin

**Procedure**

1.  Navigate to **All** &gt; **Customer Central** &gt; **Administration** &gt; **Properties**.
2.  Enter the number of days.

    The default is 30.


