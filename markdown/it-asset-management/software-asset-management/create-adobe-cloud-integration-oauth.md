---
title: Create an Adobe Cloud integration profile using OAuth
description: Create an Adobe Cloud integration profile on your ServiceNow instance by using OAuth credentials to track your software subscriptions and to determine your license compliance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/it-asset-management/software-asset-management/create-adobe-cloud-integration-oauth.html
release: zurich
product: Software Asset Management
classification: software-asset-management
topic_type: task
last_updated: "2025-07-31"
reading_time_minutes: 6
breadcrumb: [Integrate with Adobe Cloud using OAuth Server-to-Server credentials, Integrating with Adobe Cloud, Software Asset Management publisher pack for Adobe, Supported software publisher licenses, Software Asset Management, IT Asset Management]
---

# Create an Adobe Cloud integration profile using OAuth

Create an Adobe Cloud integration profile on your ServiceNow instance by using OAuth credentials to track your software subscriptions and to determine your license compliance.

## Before you begin

Activate the following plugins:

-   Software Asset Management Professional for Adobe \(com.sn\_samp\_adobe\)
-   Software Asset Management - SaaS License Management \(sn\_sam\_saas\_int\) from [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home)

Role required: sam\_admin, sam\_integrator

## About this task

If you’re using Software Asset Workspace, the option to create the Adobe Cloud integration profile in Core UI is inactive.

**Important:** Adobe has deprecated JWT authentication. You must migrate any integration using JWT authentication to OAuth Server-to-Server credentials. During migration, subscription data is re-imported through the new connection. Software models remain in place, but linked user subscriptions are deleted and re-imported, resetting the reclamation candidate generation cycle. Default reclamation rules resolve automatically while custom reclamation rules may require reconfiguration.

## Procedure

1.  Navigate to the integration profile.

<table id="choicetable_o3p_z3k_qtb"><thead><tr><th align="left" id="d297701e106">

Interface

</th><th align="left" id="d297701e109">

Action

</th></tr></thead><tbody><tr><td id="d297701e115">

**Core UI**

</td><td>

1.  Navigate to **All** &gt; **Software Asset** &gt; **SaaS License** &gt; **Direct Integration Profiles**.
2.  Select **New**.
3.  Select **Adobe Cloud Integration Profile**.


</td></tr><tr><td id="d297701e158">

**Software Asset Workspace**

</td><td>

1.  Navigate to **License operations** &gt; **User subscription** &gt; **Direct integration profiles**.
2.  Select **New**.
3.  Select **Adobe Cloud** from the drop-down list.
4.  Select **Continue**.


</td></tr></tbody>
</table>2.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Display name|Name of the Adobe Cloud integration profile.|
    |Authentication type|Type of authentication to access Adobe Cloud APIs. Default value is OAuth 2.0.|
    |Profile type|Type of integration profile. This field is automatically set to Adobe subscription.|

3.  In the Process configuration section, view the required user roles or API permissions to minimize security risks and optimize SaaS licenses.

    **Note:**

    The **Download subscriptions** check box is selected by default and you can't clear it.

    For more information about the required roles and scopes, see the [Minimal user permissions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/software-asset-management/adobe-cloud-integration.md) table.

4.  Select **Submit**.

    The **Connection &amp; Credential** field appears on the form and is automatically set to **sn\_sam\_saas\_int.Adobe\_OAuth**.

5.  Select the preview icon \[Omitted image "preview-icon.png"\] beside the **Connection &amp; Credential** field to open the Connection &amp; Credential Aliases record.

6.  Select the **Create New Connection &amp; Credential** related link.

7.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Connection Name|Name of the Adobe Cloud connection.|
    |Connection URL \(Instance URL\)|URL for the connection. This field is automatically set to `https://<Instance Name>.adobelogin.com`. For more information about the steps to get the URL, see Step 9 in [Create a project and add APIs using OAuth](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/software-asset-management/create-adobe-cloud-oauth.md).|
    |OAuth Client ID|Client ID that you generated while [creating an Adobe Cloud OAuth credential](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/software-asset-management/create-adobe-cloud-oauth.md).|
    |OAuth Client Secret|Client Secret that you retrieved while [creating an Adobe Cloud OAuth credential](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/software-asset-management/create-adobe-cloud-oauth.md).|
    |OAuth Redirect URL|`https://<instance_name>/oauth_redirect.do`, where the instance name is the name of your ServiceNow instance.|
    |Organization ID|Adobe Cloud Organization ID that you find while [creating an Adobe Cloud OAuth credential](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/software-asset-management/create-adobe-cloud-oauth.md).|

8.  Select **Create and Get OAuth Token**.

    **Note:** For the role required to perform this step, refer to the [Minimal user permissions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/software-asset-management/adobe-cloud-integration.md) table.

9.  On the integration profile form, select **Validate Connection** to verify the connection and credential details of this integration.


## Result

Adobe subscription data is pulled into Software Asset Management when the **SAM - Import Adobe User Subscriptions** scheduled job runs. When the subscription data is pulled, the **SAM - Optimize Adobe Subscriptions** scheduled job runs monthly to optimize the Adobe Creative Cloud subscriptions. If complete subscription data isn't getting pulled accurately into the Software Asset Management application, see [Determine and verify Adobe subscription information in your ServiceNow instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/software-asset-management/verify-adobe-info.md).

**Important:** The Adobe Cloud integration doesn't include usage data by default because Adobe APIs currently don't provide usage data for subscriptions. The usage details are fetched from discovery sources such as SCCM. Activity-based reclamation criteria depend on usage data, so review the criteria before you rely on them. For further details on usage data, see [View or create software usage](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/software-asset-management/view-sw-usage-workspace.md).

This job completion results in the following:

-   A reclamation candidate that reclaims Single App or individual product subscriptions with dual licenses when Adobe Creative Cloud All Apps is installed.

    Let's say, a user is subscribed to Adobe Creative Cloud All Apps and also consumes licenses for Single App or individual products such as Adobe Acrobat and Adobe Photoshop. In this dual license scenario, the Software Asset Management application recommends reclaiming the licenses for Single App or individual product subscriptions.

-   A reclamation candidate that reclaims three \(configurable\) or more Single App or individual product subscriptions that are actively used and an optimization candidate that recommends assigning Adobe Creative Cloud All Apps.

    Let's say, a user is subscribed to Adobe Acrobat, Adobe Illustrator, and Adobe Photoshop and uses all these products actively. In this scenario, the Software Asset Management application recommends reclaiming the licenses for these individual product subscriptions and recommends using Adobe Creative Cloud All Apps.

-   A reclamation candidate that reclaims Adobe Creative Cloud All Apps when less than three \(configurable\) individual products are actively used and an optimization candidate that recommends assigning Single App or individual product subscriptions that are actively used.

    Let's say, a user is subscribed to Adobe Creative Cloud All Apps but is using less than three individual Creative Cloud products actively. In this scenario, the Software Asset Management application reclaims the Adobe Creative Cloud All Apps license and recommends assigning these individual product subscriptions that are actively used.


## What to do next

If you want to set up multiple integration profiles with unique connections, create child aliases to manage different configurations and settings for each integration profile. For more information, see [Create a child alias to set up multiple integration profiles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/saas-license-management/create-child-alias-saas.md).

View the subscription data by navigating to **All** &gt; **SaaS License** &gt; **All User Subscriptions**. You can check the status of the **SAM - Import Adobe User Subscriptions** job by navigating to **All** &gt; **Software Asset** &gt; **Administration** &gt; **Job Results**.

After creating an integration profile, view information about the profile in the Software Asset Workspace by navigating to **License operations** &gt; **User subscription** &gt; **Direct integration profiles**. You can select an integration profile to view the following related lists:

-   Software Models
-   Unrecognized Subscription Identifiers
-   Scheduled Jobs
-   Scheduled Job Results
-   Software Subscriptions
-   Subscription Identifier Exclusion Rule
-   Subscription User Exclusion Rule

After creating an integration profile, you can define subscription exclusion rules to keep certain subscriptions from license cost calculations. For more information, see [Subscription exclusions for SaaS and SSO applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/software-asset-management/subscription-exclusions.md).

Review reclamation summary for the reclamation details and act accordingly. Navigate to the reclamation summary by selecting **Software Asset Workspace** &gt; **License usage** &gt; **Reclamation**. For more information, see [License usage view](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/software-asset-management/sam-workspace-workbench.md).

**Related topics**  


[Publisher optimizations for Adobe](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/software-asset-management/pub-opt-adobe.md)

