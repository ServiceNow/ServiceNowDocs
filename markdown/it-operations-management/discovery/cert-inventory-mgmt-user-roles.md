---
title: Certificate Inventory and Management roles and responsibilities
description: Dedicated users with specialized roles are assigned to optimize the monitoring and tracking of requests for new and renewing certificates.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery/cert-inventory-mgmt-user-roles.html
release: brazil
product: Discovery
classification: discovery
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Explore, Certificate Inventory and Management, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Certificate Inventory and Management roles and responsibilities

Dedicated users with specialized roles are assigned to optimize the monitoring and tracking of requests for new and renewing certificates.

The Certificate Inventory and Management dashboard and certificate configuration settings are activated or deactivated depending on the assigned roles.

<table id="table_o1v_pbq_31c"><thead><tr><th>

Role

</th><th>

Responsibilities

</th></tr></thead><tbody><tr><td>

Discovery administrator \[discovery\_admin\]

</td><td>

Has full access to all Certificate Inventory and Management features and configuration. Includes all permissions of the **sn\_disco\_certmgmt.pki\_admin** role.

</td></tr><tr><td>

Certificate administrator \[sn\_disco\_certmgmt.pki\_admin\]

</td><td>

The headless user \(an account not tied to a specific user\) is included in the base system and equipped with the **sn\_disco\_certmgmt.pki\_admin** role. It serves as the caller for automatically generated renewal certificate tasks and incidents. To customize this user, adjust the user ID using the Discovery property: **glide.discovery.certs.cert\_admin\_user\_id** instead of leaving it as the default headless user.

 Can modify non-standard attributes in the original certificate record, including state, status, assigned to, assignment group, renewal tracking, and service type. The certificate's inherent attributes remain unaltered. The default state for discovered certificates is installed. Users with this role can manually change the state to issued, installed, revoked, or retired, including revoking certificates. Users with this role also have read/write access to certificates and certificate tasks associated with certificate Discovery, and can view all dashboards.

 **Note:**

-   The **sn\_disco\_certmgmt.pki\_admin** role contains the **sn\_disco\_certmgmt.pki\_user** role.
-   Any user with the **sn\_disco\_certmgmt.pki\_admin** role can be added to the approver field in the certificate request form. Users with the **sn\_disco\_certmgmt.pki\_admin** role must be assigned the approval\_admin role manually to approve or reject requests from the certificate task form. This approver does not need to log in to approve the task. In a certificate task form or related list, a system administrator or a user with the approval\_admin or **sn\_disco\_certmgmt.pki\_admin** role can add multiple approvers or edit the existing one.
-   The approver\_user role is required to approve a request by logging in. Without the approver\_user role, a user does not have the option to navigate to **My Approvals** where the requests can be approved.

</td></tr><tr><td>

Certificate user\[sn\_disco\_certmgmt.pki\_user\]

</td><td>

Can access all dashboards and view certificates. Has read/write access to certificate tasks. Users with this role can request new certificates and submit renewal requests from the Service Catalog.

</td></tr><tr><td>

Certificate approver\[sn\_disco\_certmgmt.pki\_approver\]

</td><td>

Reviews and approves or rejects certificate requests. Users with this role do not request or renew certificates.

</td></tr><tr><td>

Certificate requester\[sn\_disco\_certmgmt.certificate\_requester\]

</td><td>

Can request new certificates and submit renewal requests from the Service Catalog.

</td></tr></tbody>
</table>