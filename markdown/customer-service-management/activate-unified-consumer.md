---
title: Activate Unified Consumer
description: Activate the Unified Consumer functionality within the Customer Service Management \(CSM\) application by updating the sn\_customerservice.consumer.allowed\_user\_types system property. This change enables you to display other sys\_user extension records in the reference list for the users in the csm\_consumer table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/activate-unified-consumer.html
release: brazil
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 1
breadcrumb: [Setting up a user as a Unified Consumer, Configuring a user as a Unified Consumer, Configuring a Unified User, User management, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Activate Unified Consumer

Activate the Unified Consumer functionality within the Customer Service Management \(CSM\) application by updating the sn\_customerservice.consumer.allowed\_user\_types system property. This change enables you to display other sys\_user extension records in the reference list for the users in the csm\_consumer table.

## Before you begin

Role required: sn\_crm\_foundation\_admin

## About this task

To enable access to internal users, add sys\_user to the sn\_customerservice.consumer.allowed\_user\_types system property.

## Procedure

1.  Navigate to **All** &gt; **System Properties** &gt; **All Properties**.

2.  Open the sn\_customerservice.consumer.allowed\_user\_types system property.

3.  In the **Value** field, add sys\_user to the existing value.

    For example, `csm_consumer_user,sys_user`. Keep the default value, and separate values with commas and no spaces.

    **Note:** While creating a consumer user from the consumer form, you’re redirected to the interceptor form to select the user type.

4.  Select **Update**.


## What to do next

Add a user to your instance. For more information, see [Creating and associating a Unified Consumer user to a consumer record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/associating-users-to-a-consumer-record.md).

