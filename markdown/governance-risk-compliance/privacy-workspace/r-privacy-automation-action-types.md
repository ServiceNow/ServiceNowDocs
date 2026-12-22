---
title: Automation action types for privacy assessments
description: Fields to complete for each action type that you can add to an action set on a privacy assessment template.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/privacy-workspace/r-privacy-automation-action-types.html
release: brazil
product: Privacy Workspace
classification: privacy-workspace
topic_type: reference
last_updated: "2026-11-22"
reading_time_minutes: 2
keywords: [automation, action type, processing activity]
breadcrumb: [Add automations to an assessment template, Configure smart assessments, Configure, Privacy Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Automation action types for privacy assessments

Fields to complete for each action type that you can add to an action set on a privacy assessment template.

The **Action type** field determines which fields appear on the **Set actions** form. Every action type requires a **Privacy task record** value, which identifies the record that the action updates. Every field accepts either a Scope based value, taken from the record that the assessment was sent from, or a Response based value, taken from a question response.

|Action type|Additional fields|Use when|
|-----------|-----------------|--------|
|Map business unit to processing activity|**Business unit record**|Responder identifies the business unit involved in the process|
|Map comments to processing activity|**Comment**, **Additional text**|Free-text responses need to be captured, such as additional information about the personal data being handled.|
|Map control objectives to privacy task|**Control objectives list**|Responder confirms that the process or product involves personal data.|
|Map criticality factors to PA|**Field Name**, **Field Value**|Criticality factors, such as systematic or large-scale monitoring, must be flagged. Sets a named field on the processing activity to a value that you enter, rather than mapping a related record.|
|Map data storage type to processing activity|**Data storage record**|Responder selects the data storage type used by the process or product.|
|Map data subject range to processing activity|**Data subject range record**|Responder specifies how many users’ data is processed.|
|Map data subject type to PA V2|**Data subject type record**|Responder selects a data subject type, such as candidates or employees. Used in the Privacy Screening Assessment \[V4\] template.|
|Map data subject type to processing activity|**Data subject type record**|Responder selects a data subject type, such as candidates or employees. Used in the Privacy Screening Assessment \[V3\] template.|
|Map department to processing activity|**Department record**|Responder identifies the department involved in the process or product. The **Department record** field is optional.|
|Map information objects \[Checkbox\]|**Information objects**|Personal information objects that the responder selects in the Personal data section must be mapped to the processing activity.|
|Map key stakeholder to processing activity|**Key stakeholder**|Responder names a person responsible for the process or product.|
|Map risk statements to privacy task|**Risk statements list**|Responder confirms that the process or product involves personal data.|
|Mark processing activity creation|**Privacy task record**|Responder confirms that the process or product involves personal data. The processing activity is created when the assessment is closed as complete.|

**Parent Topic:**[Add automations to a privacy assessment template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/add-automations-to-assessment-template.md)

