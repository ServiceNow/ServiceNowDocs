---
title: Deploying Arc to managed computers
description: Deploy ServiceNow Arc to your organization's Mac and Windows computers through your mobile device management \(MDM\) tool, and choose whether your MDM tool or Arc delivers updates.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/deploy-arc-mdm.html
release: brazil
topic_type: concept
last_updated: "2026-12-07"
reading_time_minutes: 1
keywords: [MDM, mobile device management, Jamf, Intune, system wide install, auto update]
breadcrumb: [Configure, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Deploying Arc to managed computers

Deploy ServiceNow Arc to your organization's Mac and Windows computers through your mobile device management \(MDM\) tool, and choose whether your MDM tool or Arc delivers updates.

Your organization's IT team can push Arc to managed computers with the MDM tool it already uses, such as Jamf Pro for macOS or Microsoft Intune for Windows. Users don't have to download or install Arc themselves.

## Before you deploy

Use a system wide installation only for MDM deployment. It doesn't support several users running Arc at the same time on one computer.

**Important:** Before you deploy Arc through MDM, users must uninstall any copy of Arc that they installed themselves, so that the copy your MDM tool installs is the one that runs.

## Updates on managed computers

Arc can update itself automatically when the ServiceNow Arc app on your instance is updated from the ServiceNow Store. To manage updates through your MDM tool instead, turn off automatic updates with the setting for each platform:

-   macOS: Set the `DisableAutoUpdate` managed preference to `true` for the `com.servicenow.cowork` domain.
-   Windows: Set the `DISABLEAUTOUPDATE` installer property to `1`.

**Parent Topic:**[Configuring ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/servicenow-cowork-configuring.md)

