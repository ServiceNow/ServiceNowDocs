---
title: Move employee documents in Agent Workspace for HR Case Management
description: Move employee documents from a case in Agent Workspace for HR Case Management to employee document repository. The employee document repository provides a central repository for quick and easy identification of documents using different sorting features.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/agent-workspace-for-hr-case-management/hr-agent-ws-mov-doc.html
release: brazil
product: Agent Workspace for HR Case Management
classification: agent-workspace-for-hr-case-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Employee Document Management for Agent Workspace for HR Case Management, Use, Agent Workspace, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Move employee documents in Agent Workspace for HR Case Management

Move employee documents from a case in Agent Workspace for HR Case Management to employee document repository. The employee document repository provides a central repository for quick and easy identification of documents using different sorting features.

## Before you begin

Role required: sn\_hr\_ef.document\_writer, sn\_hr\_core.case\_writer

## Procedure

1.  Navigate to **All** &gt; **HR Case Management** &gt; **Agent Workspace for HR Case Management**.

2.  Select a case that has employee documents attached.

    **Note:** From the list view, there is no way to identify HR cases with employee documents attached. To locate an HR case, you need the HR case number or the Opened for person.

3.  Select **Move Attachments**.

4.  In the Move Attachments to Employee documents window:

    1.  Select the check box next to the documents you want to move.
    2.  Select the **Document Type** for each document. The document type determines categorization, who can access it, and the retention policy. Create a document type if none appears for the associated topic detail. Creating a document type confirms correct categorization.
    3.  Select **Move Selected**.
    **Note:** The **Target COE** and **Topic Detail** fields can be modified only if the document has been added under the wrong type of HR case.

    \[Omitted image "move-docs-workspace2.png"\] Alt text: Move Attachments to Employee documents dialog showing document selection, document type assignment, and Move Selected button


## Result

-   The employee documents move from the HR case to the employee document repository.
-   To view a list of all employee documents in the list column, select **Employee Documents**.
-   The moved attachments appears in the contextual side panel under the employee documents icon within the case.

