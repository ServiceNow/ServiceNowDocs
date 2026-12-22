---
title: Install Virtual Agent for Sourcing and Procurement Operations
description: Install Virtual Agent for Sourcing and Procurement Operations from the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/install-virtual-agent-for-shoppinghub.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Virtual Agent for Sourcing and Procurement Operations, Sourcing and Procurement Operations and Employee Center integration, Integrate, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Install Virtual Agent for Sourcing and Procurement Operations

Install Virtual Agent for Sourcing and Procurement Operations from the ServiceNow Store.

## Before you begin

Role required: admin, virtual\_agent\_admin

## About this task

Activate the following plugins:

|Name|Description|
|----|-----------|
|Glide Virtual Agent \(com.glide.cs.chatbot\)|Activates the Virtual Agent framework and other necessary plugins. This is a prerequisite for the Shopping Virtual Agent plugin to work.|
|Virtual Agent Experience Pack for Sourcing and Procurement Operations \(sn\_shop\_va\)|Activates a conversational bot platform for providing user assistance through conversations for Sourcing and Procurement Operations.|
|Natural Language Understanding Models for Sourcing and Procurement Operations \(sn\_spend\_nlu\)|Provides the Natural Language Understanding \(NLU\) models that the Virtual Agent uses to detect the intent of user utterances. Required to set up NLU for the Shopping Hub virtual agent.|

## Procedure

1.  Navigate to **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find the application using the filter criteria and search bar.

    You can search for the application by its name or ID. If you cannot find an application, you may have to request it from ServiceNow store.

    Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website to view all the available apps and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

3.  Select **Install**.

4.  In the Application installation dialog box, review the application dependencies.

    Dependent plugins and applications are listed if they will be installed, are currently installed, or need to be installed.

5.  If demo data is available and you want to install it, select **Load demo data**.

    Demo data comprises sample records that describe application features for common use cases. Load demo data when you first install the application on a development or test instance.

    **Important:** If you don't load the demo data during installation, it's unavailable to load later.

6.  Select **Install**.


**Parent Topic:**[Virtual Agent for Sourcing and Procurement Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/virtual-agent-for-psm.md)

