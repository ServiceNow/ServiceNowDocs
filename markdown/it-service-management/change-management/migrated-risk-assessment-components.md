---
title: Migrated risk assessment components
description: When you migrate a change risk assessment, the system maps records from legacy risk assessment to the new risk assessment tables.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/change-management/migrated-risk-assessment-components.html
release: brazil
product: Change Management
classification: change-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Migrate from legacy change risk assessments, Analyze change request risk and impact, Reference, Change Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Migrated risk assessment components

When you migrate a change risk assessment, the system maps records from legacy risk assessment to the new risk assessment tables.

To create a functional risk assessment on the assessment framework, the system converts risk assessment records to the most logical equivalent assessment risk records. This might mean multiple assessment risk records are created from one legacy risk record.

|Risk assessment components|Change risk assessment components|
|--------------------------|---------------------------------|
|Assessment Main \[assessment\_main\]|Change Risk Assessment \[change\_risk\_asmt\]|
|Assessment Question \[assessment\_question\]|Assessment category \[asmt\_metric\_category\]|
|Assessment Metric \[asmt\_metric\]|
|Assessment Question Choice \[assessment\_question\_choice\]|Assessment metric definition \[asmt\_metric\_definition\]|
|Risk Assessment Thresholds \[risk\_assessment\_threshold\]|Assessment Thresholds \[change\_risk\_asmt\_threshold\]|
|Assessment Conditions \[assessment\_conditions\]|Included in the Change Management - Risk Assessment \(com.snc.change.risk\_assessment\) plugin.|

**Parent Topic:**[Migrate from legacy change risk assessments](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/legacy-change-risk-assessment-migration.md)

