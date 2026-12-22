---
title: Request Attachments from Remote System action
description: Request the transfer of the identified attachments using the specified correlation. The system moves attachments associated with the record on the remote system to the local system.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub-remote-process-sync/request-attachments-remote-system-action.html
release: brazil
product: Integration Hub Remote Process Sync
classification: integration-hub-remote-process-sync
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Actions, Integration Hub Remote Process Sync, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Request Attachments from Remote System action

Request the transfer of the identified attachments using the specified correlation. The system moves attachments associated with the record on the remote system to the local system.

## Roles and availability

Available as a ServiceNow Core Remote Process Sync action.

-   **Subscription requirements**

    This action requires an Integration Hub subscription. For more information, see [Request Integration Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/request-ih-overview.md) and [Legal schedules - IntegrationHub overview](https://www.servicenow.com/content/dam/servicenow-assets/public/en-us/doc-type/legal/snc-addendum-integrationhub.pdf).

-   **Role requirements**

    This action requires roles granted by delegated development or assigned to the user. For more information, see [User access to Workflow Studio flows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/user-access-flow-designer.md).


## Inputs

Provide a value for each input that your action needs. To add dynamic values, you can also drag pills from the Data panel or select them from the pill picker.

-   **Attachments**

    Data type: **Array of Objects**

    Array containing a list of attachment objects to evaluate.

-   **Remote System**

    Data type: **Record**

    Reference to the Process Sync Remote System record for the remote instance you are synchronizing processes with. This record identifies the instance that receives outbound synchronization changes or that sent inbound synchronization changes.

-   **Correlation Detail**

    Data type: **Object**

    Object containing correlation information about a synchronized record. The object identifies the local and remote correlation IDs associated with a local record.


## Outputs

These outputs appear in the Data panel. You can use them as inputs elsewhere in your flow.

**Status**: Data type: **String**

Status code returned by the action.

