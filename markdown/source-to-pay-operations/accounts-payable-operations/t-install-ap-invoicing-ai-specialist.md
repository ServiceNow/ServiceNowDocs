---
title: Install the Accounts Payable AI Specialist application
description: Install the Accounts Payable AI Specialist application \(sn\_ap\_ais\) and its dependent applications from the ServiceNow Store so that the Accounts Payable Invoicing AI Specialist can process supplier invoice cases in the LUX Workspace for Accounts Payable Operations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/t-install-ap-invoicing-ai-specialist.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
keywords: [install, Accounts Payable AI Specialist, com.sn\_ap\_ais, Lux workspace]
breadcrumb: [Configure, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Install the Accounts Payable AI Specialist application

Install the Accounts Payable AI Specialist application \(sn\_ap\_ais\) and its dependent applications from the ServiceNow Store so that the Accounts Payable Invoicing AI Specialist can process supplier invoice cases in the LUX Workspace for Accounts Payable Operations.

## Before you begin

-   Ensure that the application and all of its associated ServiceNow Store applications have valid ServiceNow entitlements. For more information, see [Get entitlement for a ServiceNow product or application](https://store.servicenow.com/$appstore.do#!/store/help?article=KB0030186).
-   The Accounts Payable AI Specialist application listing in the ServiceNow Store has information on dependencies, licensing or subscription requirements, and release compatibility.

Role required: admin

## About this task

The Accounts Payable AI Specialist application contains the Accounts Payable Invoicing AI Specialist, its AI agents, and its tools. When you install it, the following dependent applications are also installed if they aren't installed already:

-   ServiceNow Otto for Accounts Payable Operations \(APO\) \(sn\_ap\_gen\_ai\)
-   Accounts Payable Invoice Processing \(sn\_ap\_apm\)
-   Zero Touch Service Desk \(snc.sn\_ztsd\)

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find the Accounts Payable AI Specialist application \(sn\_ap\_ais\) by using the filter criteria and search bar.

    You can search for the application by its name or ID. If you can't find the application, you might have to request it from the ServiceNow Store.

3.  Select version 1.1.0 from the list, and then select **Install**.

    The Review Installation Details dialog box lists the dependent applications, their versions, and the status Will be installed for each application that the installation adds.

    \[Omitted image "apo-lux-ais-install-details.png"\] Alt text: The Review Installation Details dialog box for Accounts Payable AI Specialist, version 1.1.0-1

4.  If you're prompted, follow the links to the ServiceNow Store to get any additional entitlements for dependencies.

5.  In the **Installation schedule** section, select **Install now** or **Install later**.

6.  Select **Install**.


## Result

The Accounts Payable AI Specialist application and its dependent applications are installed. The Accounts Payable Invoicing AI Specialist, its AI agents, and its AI skills are inactive until you activate them.

## What to do next

[Activate the Accounts Payable Invoicing AI Specialist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/t-activate-ap-invoicing-ai-specialist.md)

