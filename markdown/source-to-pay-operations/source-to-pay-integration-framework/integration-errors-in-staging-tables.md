---
title: Integration errors in staging tables
description: ERP integration errors are recorded as system-generated error tasks in staging tables and appear in the Tasks area of the Source-to-Pay workspace, where outbound and inbound integration errors are categorized separately for resolution and reintegration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/source-to-pay-integration-framework/integration-errors-in-staging-tables.html
release: australia
product: Source-to-Pay Integration Framework
classification: source-to-pay-integration-framework
topic_type: concept
last_updated: "2026-11-26"
reading_time_minutes: 1
keywords: [APO, Accounts Payable Operations, Accounts Payable Workspace, ERP integration, staging table, outbound integration]
breadcrumb: [Source-to-Pay integration framework, Integration with third-party applications, Integrations, Source-to-Pay Operations, Finance and Supply Chain]
---

# Integration errors in staging tables

ERP integration errors are recorded as system-generated error tasks in staging tables and appear in the **Tasks** area of the Source-to-Pay workspace, where outbound and inbound integration errors are categorized separately for resolution and reintegration.

The integration errors are categorized as:

-   Outbound integration Error-occurs when the outbound staging record is run and the sub flows in the target ERP source fails due to an error. Example: Connection error. The sub flow auto-updates the error message in the **Processing message** field of the outbound staging table and sets the **Integration status** to error. The system auto-creates error task for erroneous record and auto-assigns to a specialist.
-   Inbound integration error- Occurs when the inbound flow fails to fetch the primary data from the target ERP sources due to error in the master flow or ERP subflow. The **Error** field in the inbound staging table is auto-updated with the appropriate error message.

A specialist can reinitiate the integration activity after fixing the integration errors. Bulk records are integrated through scheduled jobs.

The `sn_spend_intg.third_party_integration.error.batch_size` property \(default 100\) sets the maximum number of import errors in each outbound error record.

