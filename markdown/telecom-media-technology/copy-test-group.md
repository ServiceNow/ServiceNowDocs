---
title: Copy a test group
description: Copy a published test group in the Service Test Management application to create a draft that you can edit, instead of building a similar test group from the start.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-media-technology/copy-test-group.html
release: brazil
topic_type: task
last_updated: "2026-11-19"
reading_time_minutes: 1
keywords: [copy test group, duplicate test group]
breadcrumb: [Set up test group, Set up test configuration records, Configure, Service Test Management, Telecommunications, Media, and Technology \(TMT\)]
---

# Copy a test group

Copy a published test group in the Service Test Management application to create a draft that you can edit, instead of building a similar test group from the start.

## Before you begin

The test group must be in the **Published** state.

Role required: sn\_st\_mgmt.test\_def\_manager

## About this task

A test group in the **Published** state can't be edited directly. You can copy the published test group and use it.

## Procedure

1.  Navigate to **All** &gt; **Service Test Management** &gt; **Test Groups** &gt; **All**.

2.  Open the test group copy.

3.  Select **Copy**.


## Result

The system creates a copy of the test group in the **Draft** state, and copies these related records:

-   Test definition mappings.
-   Group characteristics, when the Product Model plugin is active.
-   Decomposition rules of each copied test definition mapping, when the Product Model plugin is active.

The relationship between the original test group and a specification isn't copied.

## What to do next

Change the copy as needed, and then publish it. See [Publish a test group](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-media-technology/publish-test-groups.md).

**Related topics**  


[Setting up a test group](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-media-technology/setting-test-group.md)

