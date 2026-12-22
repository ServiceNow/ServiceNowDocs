---
title: oneExtend LLM skill
description: ServiceNow Otto for WDF includes the oneExtend LLM skill that guides you through integration setup.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/recommendation-skill.html
release: brazil
topic_type: concept
last_updated: "2026-11-23"
reading_time_minutes: 1
breadcrumb: [Explore, ServiceNow Otto for WDF, Workflow Data Fabric Home, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# oneExtend LLM skill

ServiceNow Otto for WDF includes the oneExtend LLM skill that guides you through integration setup.

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

The oneExtend LLM skill is included with the ServiceNow Otto for WDF experience. Follow the instructions in [Configure ServiceNow Otto for Workflow Data Fabric](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/configure-now-assist-for-workflow-data-fabric.md) to install the plugin.

By default, all skills exist in the global domain. When you use AI in a domain-separated environment, users are only able to access data in their domain. For example, if a user uses the summarization skill, AI only uses material that exists in the user's domain when generating that summary. Additionally, there is no co-mingling of data for domain-separated instances when using generative AI skills. The data resides only on the instance, and the shared services used for generative AI do not persist any requests \(prompts\) and responses. For more information, see [Domain separation in the AI Admin Hub console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/domain-separation-in-the-now-assist-admin-console.md). \(Note that global domain is not the same as global scope. For more information, see [Exploring Next Experience pickers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/next-experience-pickers.md).\)

**Related topics**  


[Ask ServiceNow Otto for WDF for recommendations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/ask-now-assist-for-recommendation.md)

