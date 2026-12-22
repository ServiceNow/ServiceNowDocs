---
title: Enable M2M mapping between supplier contact and suppliers
description: Enable many-to-many \(M2M\) mapping so that one supplier contact can be the contact for multiple suppliers that share a parent-subsidiary relationship.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/supplier-lifecycle-operations/enable-m2m-supplier-contacts.html
release: australia
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Configure, Supplier Lifecycle Operations, Finance and Supply Chain]
---

# Enable M2M mapping between supplier contact and suppliers

Enable many-to-many \(M2M\) mapping so that one supplier contact can be the contact for multiple suppliers that share a parent-subsidiary relationship.

## Before you begin

Role required: admin

**Note:** M2M mapping between supplier contacts and suppliers is available starting with the Xanadu December 2024 release. The following steps are required to enable M2M mapping.

## Procedure

1.  Create and run a fix script to enable M2M mapping.

    For detailed steps, see [Run the fix script to enable M2M mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/run-fix-script.md).

2.  Verify that the version record is created for the script `include M2MSupplierSupportUtil`.

    For detailed steps, see [Verify version record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/verify-version-record.md).

3.  Configure the Supplier Email Domain \[sn\_slm\_email\_domain\] table to remove the `unique` constraint from the `Email Domains` column.

    For detailed steps, see [Remove the unique constraint from Email Domain](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/remove-unique-constraint.md).

    **Note:** This step is required only when you upgrade from an earlier version to the Xanadu December 2024 release.


## Result

The following rules are applied when you add or invite a supplier contact, create a supplier, or update the email address of a contact.

|Condition|M2M mapping turned off|M2M mapping enabled|
|---------|----------------------|-------------------|
|The contact is active on another supplier.|The contact can't be used. A message states that the email address is already associated with an existing account.|The contact can be used only if the other supplier is the parent, a higher-level parent, or a subsidiary of the supplier. Otherwise, the contact can't be used.|
|The email domain is registered to another supplier.|The contact can't be used, even if the contact is inactive. A message states that the domain of the email address is associated with another supplier.|The email domain isn't checked, so suppliers can share an email domain.|
|The contact is inactive, for example, because the contact was offboarded or rejected earlier.|The contact can be used if the email domain isn't registered to another supplier.|The contact can be used.|

-   **[Run the fix script to enable M2M mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/run-fix-script.md)**  
Run the fix script to enable M2M mapping between supplier contact and suppliers.
-   **[Verify version record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/verify-version-record.md)**  
After the fix script is created and run to enable M2M mapping between supplier contact and suppliers, a version record must be created.
-   **[Remove the unique constraint from Email Domain](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/remove-unique-constraint.md)**  
Multiple supplier records can have the same email domain after removing the **unique** constraint from the `Email Domain` column of the Supplier Email Domain \[sn\_slm\_email\_domain\] table.

**Parent Topic:**[Configure Supplier Lifecycle Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/config-supp-mgmt.md)

**Related topics**  


[Install Supplier Case Management]()

[Install Supplier Collaboration Portal]()

[Install Supplier Operations]()

[Install Supplier Payment Optimization]()

[Supplier Document Management]()

[Configure the document template for the Sign document action type for supplier task]()

[Advanced Work Assignment for Supplier Lifecycle Operations]()

[Supplier Relationship and Performance Management configuration]()

[Install Universal Request for SLO]()

[Configure smart assessments]()

[Run the fix script to enable M2M mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/run-fix-script.md)

[Verify version record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/verify-version-record.md)

[Remove the unique constraint from Email Domain](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/remove-unique-constraint.md)

