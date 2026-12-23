---
title: Connect Hub release notes
description: Version history for the ServiceNow Connect Hub application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-wdf-rn-connect-hub.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 3
breadcrumb: [ServiceNow Store - Workflow Data Fabric version history release notes, ServiceNow Store version history release notes]
---

# Connect Hub release notes

Version history for the ServiceNow® Connect Hub application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 3.0.0 - December 2026**
    -   New:
        -   OAuth scopes are now visible on connector detail pages. Users can view a dedicated section listing granted OAuth scopes, including scope names and descriptions, for OAuth 2.0 connections in WDF Connect.
        -   Proactive token expiry notifications are now shown on the WDF Home page. Users receive actionable alerts at 30, 7, and 1 days before OAuth token expiry, with configurable alert frequency and direct links to refresh tokens.
        -   Inbound connections now display alerts and loaders. Alerts appear for successful and failed calls on inbound connection create and view pages, and loaders are shown when submitting or saving.
        -   Admins can now create Connect Hub connections directly from the Data Pipeline UI. A modal allows users to create new connections without leaving the Data Pipeline interface, with immediate updates to the pipeline's connection list.
        -   A system-metadata cache table for MCP tools is now available. This table enables faster loading of MCP server, tool, and schema data in Flow Designer, with flow/subflow linkage for impact visibility.
        -   Duplication checks for MCP servers are now supported. The system checks for existing MCP servers with matching URLs and returns associated aliases and servers.
        -   Appsee metrics now track error messages in Connect Hub. All API and component errors are captured for monitoring and review by system administrators.
        -   Telemetry for MCP Registry onboarding is now emitted. Usage events are recorded for server onboarding attempts, supporting adoption tracking and live validation.
    -   Changed:
        -   Outbound connection forms now mask nested secret fields on reopen. Secret fields display a masked value if a secret is stored, reducing unnecessary re-entry.
        -   JWT Bearer keystore handling and default values in outbound connections have been improved. The form now accurately reflects saved keystore states, and prefilled defaults are displayed and validated correctly.
        -   Switching authentication options in outbound connections now clears abandoned fields. Old values are explicitly cleared from the database when changing login methods, preventing stale data from persisting.
        -   Outbound connection credential edits now store secrets encrypted. Editing API keys or passwords from the form ensures credentials are stored securely, matching the behavior of new connection creation.
        -   Outbound connection endpoint creation and error handling have been enhanced. Endpoints are saved sequentially, with clear feedback and retry options if failures occur, and failed endpoints are listed with reasons.
        -   Outbound connection forms now support JSON credential fields. Credential fields of type JSON are rendered and validated correctly during creation and editing.
        -   Outbound connection edit forms now prevent unsaved changes from affecting other endpoints. Field changes are isolated per endpoint, and Save is disabled when required fields are cleared.
        -   Endpoint lists in outbound connections now maintain consistent ordering. Endpoints retain their numbering and order across page reloads.
        -   External Systems page UI and search experience have been improved. Long names are truncated with ellipsis, connector type chips are always shown, search results are accurate, and UI elements such as the search bar and empty-state graphics are properly aligned and sticky.
-   **Version 2.4.3 - September 2026**

    Minor release with Data Ingestion connectors.

-   **Version 2.3.2 - July 2026**
    -   Defect fixes for Build Agent
    -   Story for Build Agent requirements
    -   Project greenlight stories
-   **Version 2.1.0 - June 2026**

    New: One‑Click MCP Connector creation from MCP Registry.

-   **Version 2.0.1 - May 2026**
    -   Connect Hub is a centralized integration experience that provides seamless connectivity between ServiceNow and third‑party systems.
    -   With Connect Hub, organizations can discover, manage, and integrate external platforms such as Atlassian, SharePoint, and Salesforce to streamline workflows and improve cross-platform collaboration.
    -   Users can browse and configure a wide range of connectors, including model context protocol \(MCP\) connectors, for standardized integration patterns and metadata collectors that simplify integration setup and maintenance through configuration rather than custom code.
    -   Connect Hub supports secure authentication and connection management through API keys, OAuth tokens, and access controls, keeping integrations compliant with organizational security standards.
    -   Connect Hub supports bidirectional connectivity for both inbound and outbound communication, allowing systems to exchange data and trigger actions based on defined events and business rules.

**Parent Topic:**[ServiceNow Store - Workflow Data Fabric version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-workflow-data-fabric-highlights.md)

