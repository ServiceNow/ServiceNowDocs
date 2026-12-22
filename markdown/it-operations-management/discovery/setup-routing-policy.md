---
title: Set up routing policy for automated certificate management
description: Set up a routing policy to automate your Certificate Inventory and Management. Creating a policy based on Certificate Authority \(CA\), environment, and other features confirm efficient TLS certificate management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery/setup-routing-policy.html
release: brazil
product: Discovery
classification: discovery
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Automated certificate management for TLS certificates, Configure, Certificate Inventory and Management, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Set up routing policy for automated certificate management

Set up a routing policy to automate your Certificate Inventory and Management. Creating a policy based on Certificate Authority \(CA\), environment, and other features confirm efficient TLS certificate management.

## Before you begin

Role required: pki\_admin or admin

## About this task

Use the routing policy to determine which CA must be contacted for certificate operations. It contains the CA, CA URL, Credential, Approval Group, Assignment Group, and CSR attributes. The routing policy triggers the flow for requesting certificates for specific CAs.

A certificate request is considered a duplicate if there is:

-   an in-progress task of the same type with the same subject common name
-   only one matching routing policy

Duplicate certificate requests aren't allowed by default. To allow them, select the **Allow Duplicate Request** check box.

**Note:** Routing policies cannot be deleted. To deactivate a routing policy, clear the **Is active** check box for the routing policy.

**Note:**

-   Approvals are only supported in the Fulfiller approval experience at this time. See a table of fields that go into the routing policies at, [Certificate routing policy form for EJBCA ACME](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/certificate-routing-policy-form-table.md).
-   When the CA's certificates needs to be picked up by Discovery, the same credential alias must be set as the `CredentialAlias` argument on the corresponding CA discovery pattern. Both associations use the identical alias value, one enables authentication for discovery, the other for automated certificate requests.

## Procedure

1.  Navigate to **All** &gt; **Certificate Management** &gt; **Certificate Routing Policies**.

2.  Select **New** and fill in the required fields on the form.

    While requests for new certificates and certificate renewal can be automated, many PKI teams prefer human validation before fulfillment. If so, select the **Approval required** check box.

    **Note:**

    Organization, Organizational Unit, Locality, State, Country, and Email accept comma-separated values. \* will be considered as any. Subject common name and Subject alternative name are supported with RegEx. The RegEx format has the following restrictions:

    -   It should not contain commas.
    -   It should not start and end with a forward slash \(/\) and \* matches any.
    -   For more information about the fields and values on a routing policy form, see [.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/certificate-routing-policy-form-table.md)
3.  The system matches the following CSR attributes with the entries in the Routing Policy \[sn\_disco\_certmgmt\_routing\_policy\] table:

    -   Organization
    -   Organizational Unit
    -   Locality
    -   State
    -   Country
    -   Email
    -   Environment
    -   Certificate Purpose\(internal/external\)
    -   Subject common name
    -   Subject alternative name
    **Note:**

    Some CAs require additional routing policy fields:

    -   Entrust CA Gateway: Certificate Authority Identifier, Certificate Profile, and Certificate Format \(general certificate format, not file format\).
    -   Microsoft CA: Certificate Authority, CA template name, CA Host IP, Credential, and CSR attributes.
    -   DigiCert: Certificate Authority API URL, required to handle automated processes and revocation flows.
    -   CyberArk: Refer to your CyberArk documentation for required routing policy fields.
    The system matches CSR attributes against active routing policies only. Matching rules:

    -   Fields must match exactly, including case.
    -   Enclose values that contain spaces or special characters in quotation marks.
    -   Leave a field blank to match any value for that field.
    -   Enter `*` as a wildcard to match any value for that field.
4.  The following options may occur.

<table id="choicetable_ccx_lnc_nqb"><tbody><tr><td id="d84741e255">

**If a single routing policy matches**

</td><td>

Verify the following conditions: -   Validate the subject common name using the RegEx pattern provided in the Routing Policy table, domain name, or \*.
-   Check for certificate request validity period not greater than the maximum validity period in the Routing Policy table.
-   Check for duplicate Certificate Request is allowed flag in the Routing Policy table.


</td></tr><tr><td id="d84741e276">

**If multiple routing policies are eligible**

</td><td>

The task is assigned to the default approver group.

</td></tr><tr><td id="d84741e285">

**If there is no routing policy found**

</td><td>

The task is assigned to the default approver group.

</td></tr><tr><td id="d84741e294">

**If single policy matches and approval needed flag is true**

</td><td>

The task is assigned to the task approval group defined in the routing policy.

</td></tr></tbody>
</table>
## Result

The approval group is assigned to the routing policy and contains the role: pki\_approver and at least one of the active group members available in that group. If the routing policy requires manual approval, then approval is requested from those in the approval group.

## What to do next

The following knowledge base articles guide you through the process of producing the credentials required and configuring routing policies for different certificate authorities:

For Digicert, see [\[Digicert\] Configure automated certificate management for TLS certificates \[KB2166364\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2166364).

For Entrust, see [\[Entrust\] Configure automated certificate management for TLS certificates \[KB2173533\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2173533).

For Let's Encrypt, see [\[Let's Encrypt - ACME\] Configure automated certificate management for TLS certificates \[KB2197962\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2197962).

For Microsoft CA, see [\[Microsoft CA\] Configure automated certificate management for TLS certificates \[KB2198094\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2198094).

For CyberArk, refer to your CyberArk documentation for configuring automated certificate management.

