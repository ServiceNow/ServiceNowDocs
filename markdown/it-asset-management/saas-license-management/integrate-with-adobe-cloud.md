---
title: Integrating with Adobe Cloud
description: Integrate your ServiceNow instance with Adobe Cloud services to track your software subscriptions and to determine your license compliance.Create a project in the Adobe Developer Console for accessing Adobe APIs and add APIs to your project using OAuth.Create an Adobe Cloud integration profile on your ServiceNow instance by using OAuth credentials to track your software subscriptions and to determine your license compliance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/saas-license-management/integrate-with-adobe-cloud.html
release: australia
product: SaaS License Management
classification: saas-license-management
topic_type: concept
last_updated: "2026-11-04"
reading_time_minutes: 9
breadcrumb: [Integrate with SaaS applications, SaaS License Management, Software Asset Management, IT Asset Management, Asset Management]
---

# Integrating with Adobe Cloud

Integrate your ServiceNow® instance with Adobe Cloud services to track your software subscriptions and to determine your license compliance.

The Adobe Cloud integration supports the following Adobe Cloud services:

-   Adobe Creative Cloud
-   Adobe Experience Cloud
-   Adobe Document Cloud

**Note:** You can create an Adobe Cloud integration only if you’re using the Adobe Creative Cloud for Enterprise subscription plan. If you’re using any other subscription plan, such as Adobe Creative Cloud for Teams, Education, or Individuals, you can’t create an integration.

Integrate your Adobe subscriptions with Software Asset Management for compliance reporting using Adobe authentication. For more information about Adobe authentication integrations and certificates, see the [Adobe Authentication Guide](https://developer.adobe.com/developer-console/docs/guides/authentication/).

**Important:** Minimize security risks and protect information by granting access only to the necessary user or API permissions.

|Process|Required user role in the Adobe Cloud application|Authentication scopes|
|-------|-------------------------------------------------|---------------------|
|Download subscriptions|Administrator|None|

## Create a project and add APIs using OAuth

Create a project in the Adobe Developer Console for accessing Adobe APIs and add APIs to your project using OAuth.

### Before you begin

Role required: Adobe Cloud admin

### Procedure

1.  Create a project in the Adobe Developer Console to access the Adobe APIs by selecting **Create new project**.

    For more information, see [Projects Overview](https://developer.adobe.com/developer-console/docs/guides/projects/).

2.  Add an API to your project by selecting **Add API**.

    For more information, see [Add API to project using OAuth](https://developer.adobe.com/developer-console/docs/guides/services/services-add-api-oauth/).\[Omitted image "adobe-add-api.png"\] Alt text: Adobe Developer Console user interface showing the Add API functionality

3.  Select **User Management API** for the Adobe service that you want to integrate with.

    This service enables you to access the Adobe user management API. After you successfully add the API to your project, you’re redirected to the API overview page.

4.  Select **Next**.

5.  On the Configure API form, expand **Credentials**.

6.  Select the **OAuth Server-to-Server** authentication.

7.  Provide a name in the **Credential name** field to find the correct API credential easily on the **Admin Console** &gt; **Users** &gt; **API Credentials**.

    You can also modify the name later in your project on the OAuth Server-to-Server credential overview page.

8.  Select **Save configured API**.

    The following values are displayed on the credential overview page:

    -   CLIENT ID
    -   CLIENT SECRET
    -   SCOPES
    -   CREDENTIAL NAME
    -   TECHNICAL ACCOUNT ID
    -   TECHNICAL ACCOUNT EMAIL
    -   ORGANIZATION ID
    **Note:**

    Copy the CLIENT ID and ORGANIZATION ID and also retrieve the CLIENT SECRET to use them later.

9.  Get the Connection URL \(Instance URL\) from the Adobe Developer Console to create and get an OAuth token for Adobe Cloud.

    1.  In the Generate access token section, select **View cURL command**.

    2.  Copy the Connection URL.

        **Note:**

        Copy only the required URL from the entire command.

        For example, here the Connection URL is the highlighted part.

        \[Omitted image "access-token-adobe.jpg"\] Alt text: Connection URL in Adobe Developer Console.


## Create an Adobe Cloud integration profile using OAuth

Create an Adobe Cloud integration profile on your ServiceNow instance by using OAuth credentials to track your software subscriptions and to determine your license compliance.

### Before you begin

Activate the following plugins:

-   Software Asset Management Professional for Adobe \(com.sn\_samp\_adobe\)
-   Software Asset Management - SaaS License Management \(sn\_sam\_saas\_int\) from [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home)

Role required: sam\_admin, sam\_integrator

### About this task

If you’re using Software Asset Workspace, the option to create the Adobe Cloud integration profile in Core UI is inactive.

**Important:** Adobe has deprecated JWT authentication. You must migrate any integration using JWT authentication to OAuth Server-to-Server credentials. During migration, subscription data is re-imported through the new connection. Software models remain in place, but linked user subscriptions are deleted and re-imported, resetting the reclamation candidate generation cycle. Default reclamation rules resolve automatically while custom reclamation rules may require reconfiguration.

### Procedure

1.  Navigate to the integration profile.

<table id="choicetable_o3p_z3k_qtb"><thead><tr><th align="left" id="d333314e507">

Interface

</th><th align="left" id="d333314e510">

Action

</th></tr></thead><tbody><tr><td id="d333314e516">

**Core UI**

</td><td>

1.  Navigate to **All** &gt; **Software Asset** &gt; **SaaS License** &gt; **Direct Integration Profiles**.
2.  Select **New**.
3.  Select **Adobe Cloud Integration Profile**.


</td></tr><tr><td id="d333314e559">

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

    For more information about the required roles and scopes, see the [Minimal user permissions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/adobe-cloud-integration.md) table.

4.  Select **Submit**.

    The **Connection &amp; Credential** field appears on the form and is automatically set to **sn\_sam\_saas\_int.Adobe\_OAuth**.

5.  Select the preview icon \[Omitted image "preview-icon.png"\] beside the **Connection &amp; Credential** field to open the Connection &amp; Credential Aliases record.

6.  Select the **Create New Connection &amp; Credential** related link.

7.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Connection Name|Name of the Adobe Cloud connection.|
    |Connection URL \(Instance URL\)|URL for the connection. This field is automatically set to `https://<Instance Name>.adobelogin.com`. For more information about the steps to get the URL, see Step 9 in [Create a project and add APIs using OAuth](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/saas-license-management/integrate-with-adobe-cloud.md).|
    |OAuth Client ID|Client ID that you generated while [creating an Adobe Cloud OAuth credential](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/saas-license-management/integrate-with-adobe-cloud.md).|
    |OAuth Client Secret|Client Secret that you retrieved while [creating an Adobe Cloud OAuth credential](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/saas-license-management/integrate-with-adobe-cloud.md).|
    |OAuth Redirect URL|`https://<instance_name>/oauth_redirect.do`, where the instance name is the name of your ServiceNow instance.|
    |Organization ID|Adobe Cloud Organization ID that you find while [creating an Adobe Cloud OAuth credential](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/saas-license-management/integrate-with-adobe-cloud.md).|

8.  Select **Create and Get OAuth Token**.

    **Note:** For the role required to perform this step, refer to the [Minimal user permissions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/adobe-cloud-integration.md) table.

9.  On the integration profile form, select **Validate Connection** to verify the connection and credential details of this integration.


### Result

Adobe subscription data is pulled into Software Asset Management when the **SAM - Import Adobe User Subscriptions** scheduled job runs. When the subscription data is pulled, the **SAM - Optimize Adobe Subscriptions** scheduled job runs monthly to optimize the Adobe Creative Cloud subscriptions. If complete subscription data isn't getting pulled accurately into the Software Asset Management application, see [Determine and verify Adobe subscription information in your ServiceNow instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/verify-adobe-info.md).

**Important:** The Adobe Cloud integration doesn't include usage data by default because Adobe APIs currently don't provide usage data for subscriptions. The usage details are fetched from discovery sources such as SCCM. Activity-based reclamation criteria depend on usage data, so review the criteria before you rely on them. For further details on usage data, see [View or create software usage](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/view-sw-usage-workspace.md).

This job completion results in the following:

-   A reclamation candidate that reclaims Single App or individual product subscriptions with dual licenses when Adobe Creative Cloud All Apps is installed.

    Let's say, a user is subscribed to Adobe Creative Cloud All Apps and also consumes licenses for Single App or individual products such as Adobe Acrobat and Adobe Photoshop. In this dual license scenario, the Software Asset Management application recommends reclaiming the licenses for Single App or individual product subscriptions.

-   A reclamation candidate that reclaims three \(configurable\) or more Single App or individual product subscriptions that are actively used and an optimization candidate that recommends assigning Adobe Creative Cloud All Apps.

    Let's say, a user is subscribed to Adobe Acrobat, Adobe Illustrator, and Adobe Photoshop and uses all these products actively. In this scenario, the Software Asset Management application recommends reclaiming the licenses for these individual product subscriptions and recommends using Adobe Creative Cloud All Apps.

-   A reclamation candidate that reclaims Adobe Creative Cloud All Apps when less than three \(configurable\) individual products are actively used and an optimization candidate that recommends assigning Single App or individual product subscriptions that are actively used.

    Let's say, a user is subscribed to Adobe Creative Cloud All Apps but is using less than three individual Creative Cloud products actively. In this scenario, the Software Asset Management application reclaims the Adobe Creative Cloud All Apps license and recommends assigning these individual product subscriptions that are actively used.


### What to do next

If you want to set up multiple integration profiles with unique connections, create child aliases to manage different configurations and settings for each integration profile. For more information, see [Create a child alias to set up multiple integration profiles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/saas-license-management/create-child-alias-saas.md).

View the subscription data by navigating to **All** &gt; **SaaS License** &gt; **All User Subscriptions**. You can check the status of the **SAM - Import Adobe User Subscriptions** job by navigating to **All** &gt; **Software Asset** &gt; **Administration** &gt; **Job Results**.

After creating an integration profile, view information about the profile in the Software Asset Workspace by navigating to **License operations** &gt; **User subscription** &gt; **Direct integration profiles**. You can select an integration profile to view the following related lists:

-   Software Models
-   Unrecognized Subscription Identifiers
-   Scheduled Jobs
-   Scheduled Job Results
-   Software Subscriptions
-   Subscription Identifier Exclusion Rule
-   Subscription User Exclusion Rule

After creating an integration profile, you can define subscription exclusion rules to keep certain subscriptions from license cost calculations. For more information, see [Subscription exclusions for SaaS and SSO applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/subscription-exclusions.md).

Review reclamation summary for the reclamation details and act accordingly. Navigate to the reclamation summary by selecting **Software Asset Workspace** &gt; **License usage** &gt; **Reclamation**. For more information, see [License usage view](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/sam-workspace-workbench.md).

**Related topics**  


[Reclamation rules for Adobe integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/reclamation-rules-adobe.md)

[Publisher optimizations for Adobe](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/pub-opt-adobe.md)

