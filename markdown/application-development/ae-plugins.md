---
title: Autonomous Engineer plugins
description: Autonomous Engineer requires the plugins that Build Agent requires, and the required plugins vary by version.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/ae-plugins.html
release: australia
topic_type: reference
last_updated: "2026-12-09"
reading_time_minutes: 1
keywords: [Autonomous Engineer, plugins, dependencies, sn\_glider, sn\_build\_agent, ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configure, Autonomous Engineer, Agentic development on the ServiceNow AI Platform, Building applications]
---

# Autonomous Engineer plugins

Autonomous Engineer requires the plugins that Build Agent requires, and the required plugins vary by version.

Autonomous Engineer is a separate application available in the ServiceNow Store. Installing Autonomous Engineer also installs Build Agent as a dependency. Installing Build Agent alone does not install Autonomous Engineer. The plugins that Build Agent requires are also required for Autonomous Engineer.

## Plugins for Build Agent \(Trial/Free\)

Build Agent is available as a trial app on a freemium model. To install Build Agent \(Trial\), visit the [ServiceNow Store](https://www.servicenow.com/products/vibe-coding.html#benefits).

The following plugins are required:

1.  `sn_glider`: the only required plugin for Build Agent in the Australia EA \(Australia patch 0\) version
2.  `sn_build_agent`: required for Australia starting with Patch 1

## Plugins for Build Agent \(Premium\)

If you exceed the free interaction limit, you must wait 30 days for a reset, or install the paid version of Build Agent.

The `sn_now_creator` plugin is required, which contains the `sn_build_agent_pro` plugin.

**Parent Topic:**[Configure Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/configure-autonomous-engineer.md)

