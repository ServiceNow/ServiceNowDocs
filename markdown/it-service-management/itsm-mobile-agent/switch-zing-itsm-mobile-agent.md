---
title: Switch back to Zing search in ITSM Mobile Agent
description: If AI search is already enabled in ITSM Mobile Agent, enable the Zing search configuration to use your own search profiles and configurations. This setting enables Zing search in ITSM Mobile Agent and all workspaces.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/itsm-mobile-agent/switch-zing-itsm-mobile-agent.html
release: brazil
product: ITSM Mobile Agent
classification: itsm-mobile-agent
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [AI Search in ITSM Mobile Agent, Exploring ITSM Mobile Agent, ITSM Mobile Agent, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Switch back to Zing search in ITSM Mobile Agent

If AI search is already enabled in ITSM Mobile Agent, enable the Zing search configuration to use your own search profiles and configurations. This setting enables Zing search in ITSM Mobile Agent and all workspaces.

## Before you begin

Role required: admin

For information about Zing search in mobile, see [Global search for mobile](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/mobile/mobile-search-config.md).

## Procedure

1.  Enter `sys_properties.list` in the navigation filter.

2.  Select **New**.

3.  On the System property form, enter the following values:

    -   Name: **glide.ais.global\_search.use\_zing**
    -   Value: `true`
4.  Select **Submit**.


