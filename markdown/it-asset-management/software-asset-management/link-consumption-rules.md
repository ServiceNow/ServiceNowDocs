---
title: Link consumption rules to entitlements
description: After you've created a consumption rule, you must link the rule to one or more entitlements.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/software-asset-management/link-consumption-rules.html
release: australia
product: Software Asset Management
classification: software-asset-management
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 1
breadcrumb: [Use SAM Workspace, Software Asset Management, IT Asset Management, Asset Management]
---

# Link consumption rules to entitlements

After you've created a consumption rule, you must link the rule to one or more entitlements.

## Before you begin

Make sure that the following items exist:

-   A consumption rule. For more information, see [Create consumption rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/create-consumption-rule.md).
-   A software entitlement that uses a license metric that supports consumption rules.

Consumption rules aren't supported for the following license metrics:

-   IBM RVUs
-   IBM UVUs
-   Workday
-   Employee

The Entitlement Consumption Rules related list on the entitlement form doesn’t appear for these license metrics.

Role required: sam\_user

## Procedure

1.  Navigate to **Software Asset Workspace** &gt; **License operations** &gt; **Licensing** &gt; **Software entitlements**.

2.  Open the entitlement to which you want to link the consumption rule.

3.  Select the Entitlement Consumption Rules related list.

4.  Select **New**.

    The Create New Entitlement Consumption Rule page opens.

5.  On the form, fill in the fields.

<table id="choicetable_opb_b1n_jvb"><thead><tr><th align="left" id="d259623e138">

Field

</th><th align="left" id="d259623e141">

Description

</th></tr></thead><tbody><tr><td id="d259623e147">

**Software entitlement**

</td><td>

The software entitlement to which you’re linking the consumption rule.

</td></tr><tr><td id="d259623e156">

**Consumption rule**

</td><td>

The consumption rule that you want to link this entitlement to.

</td></tr><tr><td id="d259623e165">

**License pool**

</td><td>

Number of rights to reserve for the entities defined in the consumption rule. This field is optional. If you leave it empty, the entities can still consume rights, but no rights are set aside for them.**Note:** If the **Unrestricted consumption** check box is selected on the entitlement, every consumption rule linked to the entitlement must have a license pool.

For more information about license pools, see [Reconciliation of licenses across global entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/reconcile-licenses-global-entities.md).

</td></tr></tbody>
</table>6.  Select **Save**.

    The consumption rule appears in the Entitlement Consumption Rules related list.


## What to do next

For details on how the system evaluates a linked consumption rule against software installations, see [Consumption rule evaluation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/consumption-rule-evaluation.md).

**Parent Topic:**[Using Software Asset Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/using-sam-workspace.md)

