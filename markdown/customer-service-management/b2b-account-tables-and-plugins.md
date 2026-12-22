---
title: B2B account tables and plugins
description: Lists the tables that store business-to-business \(B2B\) accounts, contacts, and their relationships, and the plugins that deliver them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/b2b-account-tables-and-plugins.html
release: brazil
topic_type: reference
last_updated: "2026-12-09"
reading_time_minutes: 2
breadcrumb: [Customer Data Foundation, Data models, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# B2B account tables and plugins

Lists the tables that store business-to-business \(B2B\) accounts, contacts, and their relationships, and the plugins that deliver them.

## Tables

|Table|Table name|Description|
|-----|----------|-----------|
|Account|`customer_account`|B2B customer or partner organization. Extends `core_company`. The **Customer** and **Partner** fields set the account type, and an account can be both.|
|Contact|`customer_contact`|Individual at a B2B account. Extends `sys_user`. Each contact has one primary account, and a contact is always treated as an external user, whatever roles it has.|
|Account Relationship|`account_relationship`|Typed link between two accounts, such as a partner and a customer. When you create, update, or delete a relationship, the reverse relationship is created, updated, or deleted automatically. The table comes with CRM Base Entities; the relationship type and label fields come with Customer Service Management.|
|Account Relationship Type|`sn_customerservice_account_relationship_type`|Named type for an account relationship, with labels for each direction. The default Partner Account type uses Is Partner Of and Is Customer Of.|
|Account Relationship Access|`sn_customerservice_account_relationship_access`|Access rules for account relationship types. Configuration table; it holds no customer data.|
|Contact Relationship|`sn_customerservice_contact_relationship`|Link between an account and a contact that relates the contact to an additional account, with a responsibility and a related-party type.|
|Account Team Member|`sn_customerservice_team_member`|Internal employee assigned to an account with a responsibility.|
|Account Address|`account_address_relationship`|Link between an account and a location, with one or more address types and a **Primary** flag. An account can have several addresses.|
|Address Type|`cmn_location_type`|Types that can be assigned to an account address, such as billing or shipping.|
|Account Access|`sn_csm_account_access`|Access that is restricted to entities due to their associated contacts.|
|Related Party Configuration|`sn_customerservice_related_party_configuration`|Defines the related-party types and default responsibilities available for each relationship.|

## Plugins

|Plugin|ID|Purpose|
|------|---|-------|
|CRM Base Entities|`com.snc.cs_base`|Delivers the Account, Contact, Account Relationship, Account Address, Address Type, and Account Access tables, and the base ACLs.|
|Customer Service Management|`com.sn_customerservice`|Delivers the Account Relationship Type, Account Relationship Access, Contact Relationship, Account Team Member, and Related Party Configuration tables, and the customer access management tables.|
|CRM Base Extension Entities|`com.snc.cs_base_extension`|Customer Service base extensions, including the Consumer to Consumer Relationship and Consumer Team Member tables.|

For more information about the data model, see [B2B - Account data model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/b2b-account-data-model.md).

**Related topics**  


[B2B - Account data model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/b2b-account-data-model.md)

[Configure accounts and contacts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/configure-csm-accounts-contacts.md)

[Contact relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/c_ContactRelationships.md)

