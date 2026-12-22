---
title: Salesforce amendments and ServiceNow CPQ
description: A brief look at the ServiceNow CPQ amendments feature, which adds and updates fields in existing objects.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/salesforce\_amendments\_and\_logik\_io.html
release: brazil
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [ServiceNow CPQ integration with Salesforce B2B Commerce, ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Salesforce amendments and ServiceNow CPQ

A brief look at the ServiceNow CPQ amendments feature, which adds and updates fields in existing objects.

The ServiceNow CPQ amendments feature follows the standard CPQ amendment model by adding additional fields to existing objects as well as triggers to update these fields appropriately.

## Prerequisites

The ServiceNow CPQ Extension for Salesforce CPQ must be installed in the org.

## How the amendments feature works

When an amendment is created from a contract, a CPQ quote and CPQ quote lines are generated. A ServiceNow CPQ trigger on the CPQ quote line automatically populates the Committed Configuration ID from the related subscription record and sets the Action Context to Amend.

When a reconfiguration of the quote line is saved, the configuration line item includes the prior quantity and price.

When the standard Salesforce CPQ amendment process is completed, the contract is updated with subscriptions using the new quantities and terms as expected.

The following fields are added to facilitate this functionality.

|Object|Field|
|------|-----|
|ConfigurationLineItem c|LGK CommittedConfigurationId c|
|ConfigurationLineItem c|LGK PriorQuantity c|
|ConfigurationLineItem c|LGK PriorPrice c|
|ConfigurationLineItem c|LGK ActionContext c|
|SBQQ QuoteLine c|LGK CommittedConfigurationId c|
|SBQQ QuoteLine c|LGK ActionContext c|
|SBQQ Subscription c|LGK ConfigurationId c|
|SBQQ Subscription c|LGK BomData c|

You can disable this functionality in Setup &gt; Custom Settings &gt; Manage ServiceNow CPQ Tenant &gt; Edit &gt; Disable Amendment Triggers.

**Parent Topic:**[ServiceNow CPQ integration with Salesforce B2B Commerce](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/logik_io_integration_with_salesforce_b2b_commerce.md)

