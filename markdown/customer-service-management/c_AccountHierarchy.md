---
title: Account hierarchy
description: Use the account hierarchy feature to create and view a parent-child relationship between accounts.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/c\_AccountHierarchy.html
release: brazil
topic_type: concept
last_updated: "2026-12-04"
reading_time_minutes: 1
breadcrumb: [Create customer relationships, Configure accounts and contacts, Customer data, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Account hierarchy

Use the account hierarchy feature to create and view a parent-child relationship between accounts.

The account hierarchy uses a tree structure to show the parent, child, and sibling accounts. This structure represents the legal entity structure of the accounts and their relationships.

Agents can do the following from the account hierarchy:

-   Expand and collapse the tree structure.
-   Switch between the parent view and the full view.
-   Select an account to open the related Account form.

## Account hierarchy in the workspace view

To view the account hierarchy in CRM Workspace, navigate to an account record and select the Open Hierarchy \(\[Omitted image "account-hierarchy-workspace-icon.png"\] Alt text: Account hierarchy uses a collapsible tree structure to display the different levels of parent, child, and sibling accounts\) icon on the **Account** field.

\[Omitted image "csm-account-hierarchy-workspace.png"\] Alt text: Parent view of the account hierarchy structure with information about the current account and options to update and delete the account details.

Two different views of the account hierarchy are available.

-   Enable **Parent view** to see the current account, the parent account \(if applicable\), and any child or sibling accounts.
-   Disable **Parent view** to see only the parent account.

## Account hierarchy in the Core UI view

In the Core UI, the account hierarchy is available in the Account Hierarchy section on the Account form. Two different views of the account hierarchy are available. In both views, the current account is highlighted in the account structure.

-   **Parent view:** Displays the current account, the parent account \(if applicable\), and any child or sibling accounts.
-   **Full view:** Displays the entire structure of the organization from the root account.

## Configuring the account hierarchy

Users with the sn\_crm\_account\_data\_manager, sn\_crm\_account\_relationship\_data\_manager, sn\_crm\_foundation\_data\_manager, sn\_crm\_foundation\_admin, or admin role can define the hierarchy between accounts on the Account form by using the **Parent Account** field. For more information, see [Create an account hierarchy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/t_CreateAnAccountHierarchy.md).

-   From the Account form for the child account, select the parent in the **Parent Account** field.
-   For top-level accounts, don't fill in the **Parent Account** field.

