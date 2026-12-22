---
title: Install Conversational Integration with WhatsApp \(WhatsApp Cloud API\)
description: Install the Conversational Integration with WhatsApp \(WhatsApp Cloud API\) so that your business can interact with requesters on the WhatsApp app. The application includes demo data and installs related ServiceNow Store applications and plugins if they are not already installed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/conversational-interfaces/virtual-agent/messg-direct-whatsapp-install.html
release: australia
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Configure, Conversational Integration with WhatsApp \(WhatsApp Cloud API\), Integrate VA with messaging apps, Integrate VA with other channels, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Install Conversational Integration with WhatsApp \(WhatsApp Cloud API\)

Install the Conversational Integration with WhatsApp \(WhatsApp Cloud API\) so that your business can interact with requesters on the WhatsApp app. The application includes demo data and installs related ServiceNow Store applications and plugins if they are not already installed.

## Before you begin

-   Ensure that the application and all of its associated ServiceNow Store applications have valid ServiceNow entitlements. For more information, see [Get entitlement for a ServiceNow product or application](https://store.servicenow.com/$appstore.do#!/store/help?article=KB0030186).

Role required: admin

## About this task

The following applications or plugins are installed with Conversational Integration with WhatsApp \(WhatsApp Cloud API\):

-   **Conversational Custom Chat Integration \(com.glide.cs.custom.adapter\)**

    Provides custom chat integration framework of scriptable APIs to enable the Virtual Agent application on any conversational interface.

    For more information on this plugin, see [Creating conversational custom chat integrations in Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/va-custom-adapter-framework.md).

-   **ServiceNow IntegrationHub Runtime \(com.glide.hub.integration.runtime\)**

    Enables execution of Integration Hub actions and flows.

-   **Agent-Initiated Messaging Interface \(sn\_agent\_initiated\)**

    Provides configurations for the agent-initiated messaging capabilities. 

    **Note:** Optional. This plugin is required only if agent-initiated messaging is required.

-   **Glide Virtual Agent \(com.glide.cs.chatbot\)**

    Enables core Virtual Agent functionality and automatically activates the dependent Virtual Agent plugins.

    **Note:** This plugin requires a Virtual Agent subscription.

-   **Conversational Messaging \(com.glide.messaging.awa\)**

    Enables features for conversational messaging, such as messaging actions in Workspace.


## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find the Conversational Integration with WhatsApp \(WhatsApp Cloud API\) application \(sn\_va\_whatsapp\) using the filter criteria and search bar.

    You can search for the application by its name or ID. If you cannot find the application, you might have to request it from the ServiceNow Store.

    Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

3.  In the Application installation dialog box, review the application dependencies.

    Dependent plugins and applications are listed if they will be installed, are currently installed, or need to be installed. If any plugins or applications need to be installed, you must install them before you can install Conversational Integration with WhatsApp \(WhatsApp Cloud API\).

4.  If demo data is available and you want to install it, select the **Load demo data** check box.

    Demo data are the sample records that describe application features for common use cases. Load the demo data when you first install the application on a development or test instance.

5.  Select **Install**.


**Parent Topic:**[Configure Conversational Integration with WhatsApp \(WhatsApp Cloud API\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/messg-direct-whatsapp-configure.md)

