---
title: Update ServiceNow Arc
description: ServiceNow Arc checks for updates automatically and verifies each update before it installs. You can also check for updates yourself at any time.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/update-cowork.html
release: brazil
topic_type: task
last_updated: "2026-10-05"
reading_time_minutes: 1
keywords: [update, app update, version]
breadcrumb: [Use, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Update ServiceNow Arc

ServiceNow Arc checks for updates automatically and verifies each update before it installs. You can also check for updates yourself at any time.

## Before you begin

Role required: sn\_app\_arc.user

## About this task

Arc checks for updates at startup. When it finds a required update, it shows the **Update and Restart** screen. When it finds an update in the background, it shows a notification that you can dismiss.

If Arc is installed for all users of a Mac, or installed by your organization on a Windows computer, updating requires administrator rights, and the update screen asks for an administrator password.

If your organization manages updates through MDM, Arc doesn't check for updates or show update notifications, and **About** shows **Managed by your organization** for **Updates**. Your organization delivers new versions. For more information, see [Deploying Arc to managed computers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/deploy-arc-mdm.md).

## Procedure

1.  In the ServiceNow Arc application, open **Settings**.

2.  Select **About**.

3.  Select **Update now**.

    The **Update now** button appears only when an update is available. If Arc is current, **About** shows **Up to date** with the version number, for example **Up to date \(v1.0.0\)**.


## What to do next

For more information about resolving common issues, see [Troubleshoot Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/troubleshoot-arc.md).

**Parent Topic:**[Using ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/servicenow-cowork-using.md)

