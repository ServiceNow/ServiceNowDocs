---
title: Supported artifacts in Localization Framework
description: Localization Framework extends its framework capabilities to certain artifacts and translates the content of the artifact items.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/localization-framework/supported-artifacts-lf.html
release: brazil
product: Localization Framework
classification: localization-framework
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Explore Localization Framework, Localization Framework, Translation and localization, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Supported artifacts in Localization Framework

Localization Framework extends its framework capabilities to certain artifacts and translates the content of the artifact items.

With the activation of the Localization Framework Installer plugin \(com.glide.localization\_framework.installer\), some artifacts are available by default. Some artifacts require the installation of the artifact-specific product plugins.

## Artifacts available with Localization Framework installation

The following artifacts are available with the installation of Localization Framework:

-   Catalog Item \(Service Catalog\)
-   NLU Model \(Natural Language Understanding Models\)
-   Surveys \(Assessments and Surveys\)

## Artifacts available with artifact-specific plugins

The following artifacts are available with the installation of artifact-specific product plugins after the installation of Localization Framework.

-   Virtual Agent Topic - available with the activation of the Glide Virtual Agent Lite plugin \(com.glide.cs.chatbot.lite\).
-   Document Template Block Content - available with the activation of the Human Resources Scoped App: Lifecycle Events for Enterprise plugin \[com.sn\_hr\_lifecycle\_ent\].
-   HTML Document Template - available with the activation of the Human Resources Scoped App: Lifecycle Events for Enterprise plugin \[com.sn\_hr\_lifecycle\_ent\].
-   Knowledge Base article - available with the activation of Knowledge Management Advanced plugin \[com.snc.knowledge\_advanced\] and set **glide.knowman.translation.enable\_lf\_article\_translation** property to true.
-   Email notifications, email templates and email layout - available with the activation of Glide Notification Translation plugin \(com.glide.notification.translation\).

**Parent Topic:**[Explore Localization Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-framework/exploring-localization-framework.md)

