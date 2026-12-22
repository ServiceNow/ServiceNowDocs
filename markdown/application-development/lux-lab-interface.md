---
title: Lux Lab interface
description: The Lux Lab interface divides the app into regions for project files, code editing, agent chat, panel output, and instance status.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/lux-lab-interface.html
release: australia
topic_type: concept
last_updated: "2026-09-30"
reading_time_minutes: 1
keywords: [Lux Lab interface, Interface regions]
breadcrumb: [Exploring Lux Lab, Lux Lab, Building pro-code applications, Developing your application, Building applications]
---

# Lux Lab interface

The Lux Lab interface divides the app into regions for project files, code editing, agent chat, panel output, and instance status.

## Interface regions

When you open a project, the Lux Lab interface has the following primary regions:

```
┌─────────────────────────────────────────────────────────────┐
│  Project | Instance          Run  |  Preview  |  Deploy      │  ← Top Bar
├────┬──────────────┬──────────────────────────┬──────────────┤
│    │              │                          │              │
│ A  │              │      Code Editor         │  Agent Chat  │
│ c  │   Explorer   │  (tabs + breadcrumb)     │    Panel     │
│ t  │              │                          │              │
│ i  ├──────────────┴──────────────────────────┤              │
│ v  │  Terminal | Build | Console |           │              │
│ i  │  Problems | Tests | Compliance          │              │
│ t  ├─────────────────────────────────────────┘              │
│ y  │  Instance  •  Work Items                               │
└────┴────────────────────────────────────────────────────────┘
│  Status Bar                                                  │
└──────────────────────────────────────────────────────────────┘
```

The following table describes the purpose of each region.

|Region|Purpose|
|------|-------|
|Top bar|Project and instance selectors, the **Run**, **Preview**, and **Deploy** action buttons, the notification icon, and the buttons that show and hide panels|
|Activity Bar|Narrow icon strip on the far left that switches between Explorer, Source Control, Search, and other views|
|Explorer|File tree for your local project, shown when the Explorer icon is active|
|Code Editor|Main editing area with tabs and a breadcrumb trail, with support for split views|
|Agent Chat panel|AI assistant panel for conversational agent interactions|
|Bottom panel|Tabbed panel with Terminal, Build, Console, Problems, Tests, and Compliance|
|Instance and Work Items|Area pinned at the bottom of the left sidebar that shows the connected instance and current work items|
|Status Bar|Bottom strip with the branch name, sync status, IntelliSense, and other indicators|

**Parent Topic:**[Exploring Lux Lab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/exploring-lux-lab.md)

