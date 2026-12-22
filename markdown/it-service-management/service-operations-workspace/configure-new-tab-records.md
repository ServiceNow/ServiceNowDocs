---
title: Configure record creation from the new tab menu in Service Operations Workspace
description: Customize the records that can be created from the new tab menu in all pages of Service Operations Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/service-operations-workspace/configure-new-tab-records.html
release: brazil
product: Service Operations Workspace
classification: service-operations-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Landing page configurations in Service Operations Workspace for ITSM, Getting started with Service Operations Workspace for ITSM, Configuring Service Operations Workspace for ITSM, Service Operations Workspace for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure record creation from the new tab menu in Service Operations Workspace

Customize the records that can be created from the new tab menu in all pages of Service Operations Workspace.

## Before you begin

Role required: admin

## About this task

By default, an interaction or incident record can be created from the new tab menu in all pages of Service Operations Workspace.

\[Omitted image "tab-record-creation.png"\] Alt text: Record creation from tab in workspace pages

You can customize the JSON value to provide a variety of options. For example, use this method to create a knowledge article directly from the new tab menu. For more information about knowledge article creation, see [Knowledge Management in Service Operations Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/knowledge-articles-sow.md).

## Procedure

1.  Navigate to **All** &gt; **Now Experience Framework** &gt; **Experiences**.

2.  From the list of UX applications, select **Service Operations Workspace**.

3.  On the UX Application form, from the UX Page Properties related list, select the **chrome\_tab** property.

4.  On the UX Page Property page, when the **Type** field is set to **json**, edit the **Value** field, for example, to add or delete routes or tables.

    To add a new option, for example, to create a knowledge article, add a new JSON object inside the **newTabMenu** object. Provide the name and the action performed when you select the option as a key-value pair inside the **newTabMenu** object. The following is an example of creating a problem.

    ```
    "label": { 
    
    "translatable": true, 
    
    "message": "New Problem" 
    
    }, 
    
    "routeInfo": { 
    
    "route": "record", 
    
    "fields": { 
    
    "table": "problem", 
    
    "sysId": "-1" 
    
    }, 
    
    "multiInstField": "sysId" 
    
    }, 
    
    "condition": { 
    
    "tableDescription": { 
    
    "table": "problem", 
    
    "canCreate": true 
    
    } 
    
    } 
    
    }, 
    ```

5.  Select **Update**.


**Parent Topic:**[Landing page configurations in Service Operations Workspace for ITSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/landing-page-configurations-sow-itsm.md)

