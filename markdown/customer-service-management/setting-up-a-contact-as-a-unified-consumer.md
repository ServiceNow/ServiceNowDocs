---
title: Setting up a contact as a consumer
description: Set up a contact as a consumer by creating a single, unified profile that supports both the contact and consumer persona in the Customer Service Management \(CSM\) application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/setting-up-a-contact-as-a-unified-consumer.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configuring a contact as a consumer, Configuring a Unified User, User management, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Setting up a contact as a consumer

Set up a contact as a consumer by creating a single, unified profile that supports both the contact and consumer persona in the Customer Service Management \(CSM\) application.

## Overview of unified consumer

A unified consumer is a single user profile that combines both contact and consumer persona within Customer Service Management \(CSM\). This feature eliminates the need to create and manage separate consumer user accounts for individuals who function in both roles.

The following table describes the setup procedure for activating a unified consumer:

|Task|Description|
|----|-----------|
|Update system property|Update the sn\_customerservice.consumer.allowed\_user\_types system property to display the customer\_contact extension records in the reference list. For more information, see [Activate Unified Consumer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/activate-unified-consumer.md).|
|Create a contact|Create the contact record. For more information, see [Create customer contacts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/import-create-csm-contacts.md).|
|Assign role to a contact|Assign the Consumer \(sn\_customerservice.consumer\) role to a contact. For more information, see [Assign the consumer role to a contact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/assign-the-unified-consumer-role-to-a-contact.md).|
|Associate the contact with a consumer|Link the contact to an existing consumer record. For more information, see [Associate an existing contact user with a consumer record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/associate-an-existing-contact-user-with-a-consumer-record.md).|

**Related topics**  


[Configuring a contact as a consumer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/configuring-a-contact-as-a-unified-consumer.md)

