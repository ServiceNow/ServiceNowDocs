---
title: ServiceNow instance external content connector
description: The ServiceNow instance external content connector retrieves KB article, Service Catalog item, and incident records \(and their attachments\) from an ServiceNow AI Platform source instance and makes their content and metadata searchable in AI Search applications in your ServiceNow AI Platform destination instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-administration/search-administration/servicenow-instance-external-content-connector.html
release: australia
product: Search Administration
classification: search-administration
topic_type: concept
last_updated: "2026-12-04"
reading_time_minutes: 3
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configure, External Content Connectors, Search administration, Configure core features, Administer the ServiceNow AI Platform]
---

# ServiceNow instance external content connector

The ServiceNow instance external content connector retrieves KB article, Service Catalog item, and incident records \(and their attachments\) from an ServiceNow AI Platform source instance and makes their content and metadata searchable in AI Search applications in your ServiceNow AI Platform destination instance.

The ServiceNow AI Platform instance that you want the external content connector to retrieve searchable content and metadata from is your source instance. The instance where the connector runs and populates search applications with the retrieved data is your destination instance.

Search administrators can run or schedule content crawls to retrieve updated content from your source instance, or user permissions crawls to retrieve updated security principals from your source instance. Both types of crawl feed their data to AI Search for indexing on your destination instance.

In your destination instance, the indexed content and metadata are stored as records in a connector-specific indexed source. Search administrators can create search sources from this indexed source and link them to search profiles to make the indexed records searchable in AI Search applications.

**Important:** Your source and destination instances must be distinct from one another. Don't use the ServiceNow instance external content connector to feed an instance's content back into itself.

## User mappings

To view search results from the source instance, a user on the destination instance must satisfy the following conditions:

-   There must be a matching user account defined for them on the source instance, with the same email address.
-   Their user account on the source instance must have access to the content represented by the search results.

If these conditions aren't satisfied, the destination instance user can't see search results crawled from the source instance.

## Security mechanism support

The ServiceNow instance external content connector doesn't retrieve source instance content secured with any of the following security mechanisms. Content secured with these mechanisms isn't available in your search experiences.

-   User criteria with script criteria
-   Access control lists \(ACLs\) with Applies To filter conditions
-   ACLs with Data Condition conditions
-   ACLs with Controlled by References advanced conditions
-   ACLs with Script advanced conditions
-   Field-level ACLs

    **Note:** Most field-level ACLs only prevent retrieval of the field they apply to, but field-level ACLs for any of the following fields prevent retrieval of the entire source content record.

    -   kb\_knowledge\_base
    -   name
    -   number
    -   short\_description
    -   sys\_id
    -   sys\_updated\_on

To learn about ACL types and conditions, see [Access Control Lists \(ACLs\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/access-control-rules.md).

The connector only supports the following Security Attribute Condition conditions in content ACLs. It doesn't retrieve source instance content secured with ACLs that include other Security Attribute Conditions, and that content isn't available in your search experiences.

-   AlwaysTrue=&lt;boolean&gt;
-   Group=&lt;groupSysId&gt;
-   GroupExplicit=&lt;groupSysId&gt;
-   HasAdminRole=true
-   HasMaintRole=true
-   HasNobodyRole=true
-   HasQueryRangeRole=true
-   HasRightsToRead=true
-   HasRightsToReadIsTrue=true
-   LoggedIn=true
-   LoggedIn=true^ORAllowUnauthRolelessAcl=true

    **Note:** The connector ignores the ^OR clause, treating this condition as LoggedIn=true.

-   Role=&lt;roleSysId&gt;
-   RoleExplicit=&lt;roleSysId&gt;
-   UserIsAuthenticated=true
-   UserIsAuthenticated=true^HasRightsToReadIsTrue=true

**Note:** Attribute values shown in &lt;angle brackets&gt; are placeholders. For example, the connector supports ACLs with AlwaysTrue=false and AlwaysTrue=true Security Attribute Conditions.

-   **[Configure your ServiceNow AI Platform source instance for external content indexing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/configure-sn-aip-instance-external-content-indexing.md)**  
Create and configure a non-interactive service user account on your ServiceNow AI Platform® source instance to allow access by the ServiceNow instance external content connector.
-   **[Create a ServiceNow instance external content connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/create-ext-cont-connector-snow-instance.md)**  
Create an external content connector to retrieve searchable content and security principals from a ServiceNow AI Platform instance.
-   **[Configure crawl settings for a ServiceNow instance external content connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/configure-crawl-settings-snow-instance-external-content-connector.md)**  
Specify the content types that you want your ServiceNow instance external content connector to retrieve when running content crawls.
-   **[ServiceNow instance external content schema](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/servicenow-instance-external-content-schema.md)**  
AI Search uses a schema when indexing content items retrieved by a ServiceNow instance external content connector. You can use these schema fields in search source filters and see them on search results for indexed content items.

**Parent Topic:**[Configuring External Content Connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/configuring-ext-cont-connectors.md)

**Related topics**  


[Create a content crawl for an external content connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/create-content-crawl-external-content-connector.md)

[Create a user permissions crawl for an external content connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/create-user-mapping-crawl-external-content-connector.md)

