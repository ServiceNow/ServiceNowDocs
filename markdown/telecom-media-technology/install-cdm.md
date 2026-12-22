---
title: Install Customer Dispute Management
description: Install the Customer Dispute Management application to resolve the escalated customer issues.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-media-technology/install-cdm.html
release: brazil
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 1
breadcrumb: [Get started, Configure, Customer Dispute Management, Telecommunications, Media, and Technology \(TMT\)]
---

# Install Customer Dispute Management

Install the Customer Dispute Management application to resolve the escalated customer issues.

## Before you begin

Verify that the application and all of its associated ServiceNow Store applications have valid ServiceNow entitlements. For more information, see [Get entitlement for a ServiceNow product or application](https://store.servicenow.com/$appstore.do#!/store/help?article=KB0030186).

Review the plugins that the application requires and the optional plugins. For more information, see [Plugins installed with Service Test Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-media-technology/stm-requirements.md).

Role required: admin

## About this task

Customer Dispute Management \(CDM\) is delivered as the `com.sn_telco_adr_mgmt` plugin in the `sn_telco_adr_mgmt` scope. Complete these steps once, before agents start registering disputes.

The application activates the required plugins if they aren't already active.

For more information about viewing the components that are installed with an application, see [Find components installed with an application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/find-components.md).

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find the Customer Dispute Management application \(sn\_telco\_adr\_mgmt\) using the filter criteria and search bar.

    You can search for the application by its name or ID. If you can't find the application, you might need to request it from the ServiceNow Store.

    Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

3.  In the Application installation dialog box, review the application dependencies.

    Dependent plugins and applications appear if they're yet to be installed, are currently installed, or must be installed. If any plugins or applications require installation, install them before you install Customer Dispute Management.

4.  If demo data is available and you want to install it, select the **Load demo data** check box.

    Demo data are the sample records that describe application features for common use cases. Load the demo data when you first install the application on a development or test instance.

5.  Select **Install**.


## Result

The Customer Dispute Management application and its required plugins are installed. A confirmation message appears after installation is complete.

## What to do next

Setup Customer Dispute Management. For more information, see [Setup Customer Dispute Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-media-technology/cdm-configuring.md).

