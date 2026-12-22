---
title: New cloud account request fields
description: New cloud account request form and related list field descriptions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/cloud-account-management/account-creation-details.html
release: brazil
product: Cloud Account Management
classification: cloud-account-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Reference, Cloud Account Management, ITOM Cloud Accelerate, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# New cloud account request fields

New cloud account request form and related list field descriptions.

<table id="simpletable_rbp_cr5_vzb"><thead><tr><th>

Fields

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Environment

</td><td>

Name of the environment.

</td></tr><tr><td>

This is a GovCloud account \(applicable only for AWS\)

</td><td>

Check-box to request an AWS GovCloud account.

</td></tr><tr><td>

Cloud provider

</td><td>

Name of the cloud provider platform such as AWS or Azure.

</td></tr><tr><td>

Account name suffix

</td><td>

The suffix a name for easier tracking.

</td></tr><tr><td>

Account name

</td><td>

Auto-generated name derived from the cost center, business unit, business application, and suffix values. Special characters are automatically removed.

</td></tr><tr><td>

Monthly budget amount \($\)

</td><td>

Monthly budget for this account. When the budget threshold is reached, an email alert is sent based on the cloud provider.

-   For AWS accounts, an alert is sent to the root user of the AWS organization account and owner of the newly created account.
-   For Azure subscriptions, an alert is sent to the contact email preconfigured in the config form.

Even if the threshold is exceeded, there are no restrictions in accessing the account but you can’t create resources for the suspended account.

</td></tr><tr><td>

Project/Application service

</td><td>

The project or application to associate with this account.

</td></tr><tr><td>

Cost center

</td><td>

Cost center to associate with this account.

</td></tr><tr><td>

Business Unit

</td><td>

Business unit to associate with this account.

</td></tr><tr><td>

Department

</td><td>

Department to associate with this account.

</td></tr><tr><td>

Business application

</td><td>

Business application to associate with this account.

</td></tr><tr><td>

Tags

</td><td>

Key-value information to categories the account. For example, by region, country, organization, or a branch.

</td></tr><tr><td>

Account owner

</td><td>

Owner of this account.

</td></tr><tr><td>

Propagate ownership to cloud assets.

</td><td>

The account owner information is propagated to all assets for this account.

</td></tr><tr><td>

Primary teams managing this account

</td><td>

The teams that will manage the account and assets, acting as the responsible party when the owner is absent.

</td></tr><tr><td>

Secondary teams supporting this account

</td><td>

The secondary team that will support the account.

</td></tr></tbody>
</table>**Note:** For AWS and AWS GovCloud accounts, the values entered in the **Cost center**, **Business Unit**, **Department**, **Project/Application service**, **Business application**, and **Environment** fields are synced to AWS as tags. AWS restricts tag values to letters, numbers, spaces, and the following special characters: `+ - = . _ : / @`. Any other characters are automatically replaced with spaces. If all characters in a field value are unsupported, the tag is skipped. A tooltip on the form indicates this behavior. These actions are recorded in the execution log, which you can view in the request details page.

To return to the procedure, see [Request a cloud account](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/cloud-account-management/request-account.md).

**Parent Topic:**[Cloud Account Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/cloud-account-management/cam-reference.md)

