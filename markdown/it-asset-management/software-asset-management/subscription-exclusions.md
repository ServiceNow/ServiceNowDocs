---
title: Subscription exclusions for SaaS and SSO applications
description: Define subscription exclusions for your SaaS and SSO applications to optimize your licensing costs by keeping the excluded subscriptions out of license cost calculations.Define exclusions for your subscription identifiers to keep them excluded from the Software Asset Management application's license calculations. Subscription identifiers uniquely identify your SaaS and SSO applications.Define exclusions for certain user subscriptions to keep them excluded from the Software Asset Management application's license calculations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/subscription-exclusions.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [License exclusions, Configuring Software Asset Management, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
solution_area: IT
solution_area_id: SOLU055
solution_area: IT
solution_area_id: SOLU055
---

# Subscription exclusions for SaaS and SSO applications

Define subscription exclusions for your SaaS and SSO applications to optimize your licensing costs by keeping the excluded subscriptions out of license cost calculations.

You can keep certain low-value and high-volume user subscriptions from being charged during the Software Asset Management application's licensing calculations. You can define two types of subscription exclusions: Identifier-based exclusions and User-based exclusions.

**Important:** Identifier-based exclusions are specific to individual subscription profile types, whereas User-based exclusions apply across all SaaS integration profiles.

## How exclusion rules affect license calculations

Subscriptions that match an exclusion rule aren't included in your license calculations. The Software Asset Management application calculates licenses from the subscriptions that are pulled for each integration profile. An exclusion rule is applied when those subscriptions are pulled, so a new rule doesn't change your license calculations until the next pull and reconciliation.

To see the effect of an exclusion rule on your licensing costs, complete these steps:

1.  Create the user-based or identifier-based exclusion rule.
2.  Pull the subscriptions for the integration profile that the rule applies to.
3.  Run the **SAM - Software License Reconciliation** scheduled job.

The pull and reconciliation jobs run on their schedules. To see the results sooner, run them on demand. The name of the job that pulls subscriptions varies by integration, so run the job for your integration.

**Parent Topic:**[License exclusions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/software-asset-management-license-exclusions.md)

**Related topics**  


[Integrate with SaaS applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/saas-license-management/create-integration-profile.md)

[Integrate with SSO providers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/saas-license-management/saas-sso-integration.md)

[Software reconciliation for compliance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/c_SAMReconciliation.md)

## Define identifier-based exclusions for SaaS and SSO applications

Define exclusions for your subscription identifiers to keep them excluded from the Software Asset Management application's license calculations. Subscription identifiers uniquely identify your SaaS and SSO applications.

### Before you begin

Role required: sam\_admin

### About this task

Subscription identifiers help you track your software subscriptions and understand your license calculations. You can optimize your licensing costs by defining subscription identifier-based exclusions so that these identifiers aren't included while calculating your licensing costs.

**Note:** If you’re using the Software Asset Workspace, the option to navigate to the integration profile in Core UI is inactive.

### Procedure

1.  Navigate to the integration profile.

    |Interface|Action|
    |---------|------|
    |**Core UI**|Navigate to **All** &gt; **Software Asset** &gt; **SaaS License** &gt; **Direct Integration Profiles**.|
    |**Software Asset Workspace**|Navigate to **License operations** &gt; **User Subscriptions** &gt; **Direct integration profiles**.|

2.  Select an integration profile for which you're defining an identifier-based exclusion.

3.  Select the Subscription Identifier Exclusion Rule related list.

4.  Select **New**.

5.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Subscription identifier|The subscription identifier for which you're creating the exclusion rule.|
    |Profile type|Type of integration profile.|
    |Domain|Domain to which the data belongs.|
    |Active|The option when the exclusion rule is active.|

6.  Select **Save**.


### Result

The identifier-based exclusion rule is created for the subscription identifier. To apply the rule to your license calculations, pull the subscriptions for the integration profile, and then run the **SAM - Software License Reconciliation** scheduled job. For more information, see [Subscription exclusions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/subscription-exclusions.md).

## Define user-based exclusions for SaaS and SSO applications

Define exclusions for certain user subscriptions to keep them excluded from the Software Asset Management application's license calculations.

### Before you begin

Role required: sam\_admin

### About this task

You can create subscription user exclusion rules so that these user subscriptions aren’t included while calculating your licensing costs. The exclusion rules for these user subscriptions help you optimize your licensing costs.

### Procedure

1.  Navigate to the integration profile.

    |Interface|Action|
    |---------|------|
    |**Core UI**|Navigate to **All** &gt; **Software Asset** &gt; **SaaS License** &gt; **Direct Integration Profiles**.|
    |**Software Asset Workspace**|Navigate to **License operations** &gt; **User Subscriptions** &gt; **Direct integration profiles**.|

2.  Select an integration profile for which you're defining a user-based exclusion.

3.  Select the Subscription User Exclusion Rule related list.

4.  Select **New**.

5.  On the form, fill in the fields.

<table id="table_rzk_52z_rfc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

User principal name

</td><td>

User name or email address of the user.

</td></tr><tr><td>

Profile type

</td><td>

Type of integration profile.This field is not visible in the default view. You can add this field to the form using the custom view.

</td></tr><tr><td>

Domain

</td><td>

Domain to which the data belongs.

</td></tr><tr><td>

Active

</td><td>

The option when the exclusion rule is active.

</td></tr></tbody>
</table>6.  Select **Save**.


### Result

The user-based exclusion rule is created for the user. To apply the rule to your license calculations, pull the subscriptions for the integration profile, and then run the **SAM - Software License Reconciliation** scheduled job. For more information, see [Subscription exclusions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/subscription-exclusions.md).

