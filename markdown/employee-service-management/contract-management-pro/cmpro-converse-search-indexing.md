---
title: Index contracts table for conversational search
description: Index the data for conversational search.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/contract-management-pro/cmpro-converse-search-indexing.html
release: australia
product: Contract Management Pro
classification: contract-management-pro
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure conversational search, Configure AI capabilities, Configure, Contract Management Pro, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Index contracts table for conversational search

Index the data for conversational search.

## Before you begin

For existing contracts, verify you have run the scheduled job to copy signed contract documents into the contract repository. For more information, see [Copy contract documents to contract repository](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-na-conv-copy-docs-to-cntr.md).

Role required: admin

## About this task

After installing ServiceNow Otto for Contract Management Pro, index the data for getting search results.

## Procedure

1.  Navigate to **All** &gt; **AI Search** &gt; **AI Search Index** &gt; **Indexed Sources**.

2.  In the Name column, search for `Contract Repository`.

3.  Select **Contract Repository** indexed source.

4.  Select **Index All tables**.


## Result

The contract repository tables are indexed for AI Search.

