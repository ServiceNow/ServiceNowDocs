---
title: Setting up Recommended Actions
description: Set up the Recommended Actions application so that you can create actions of type guidance, field recommendation, and playbooks. The Recommended Actions application \(sn\_nb\_action\) is installed with the base system. The Recommended Actions for Service application is installed when you install the &lt;&gt; application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/customer-service-management/ra-csm-setup.html
release: australia
topic_type: reference
last_updated: "2026-12-13"
reading_time_minutes: 3
breadcrumb: [Recommended Actions configuration, Implement Intelligence, Configure, Customer Service Management]
---

# Setting up Recommended Actions

Set up the Recommended Actions application so that you can create actions of type guidance, field recommendation, and playbooks. The Recommended Actions application \(sn\_nb\_action\) is installed with the base system. The Recommended Actions for Service application is installed when you install the &lt;&gt; application.

As a Recommended Actions author \(sn\_nb\_action.next\_best\_action\_author\), complete the following setup tasks:

<table id="table_vcr_lms_h5b"><thead><tr><th>

Step number

</th><th>

Setup task

</th><th>

Description

</th></tr></thead><tbody><tr><td>

1

</td><td>

[Assign roles to Recommended Actions users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/ra-csm-installed-components.md)

</td><td>

Assign roles to your users to control access to Recommended Actions features and information.

</td></tr><tr><td>

2

</td><td>

[Configuring the Recommended Actions application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/configure-recommended-actions.md)

</td><td>

Configure recommended actions by creating a context, rule, and recommendations with action types such as guidance, decision tree, field recommendation, and playbook.**Note:** The Guided Decisions application \(sn\_gd\_core\) is required to create guided decision trees.

</td></tr><tr><td>

3

</td><td>

[Configure queues for asynchronous evaluation of recommendations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/queues-for-recommended-actions-application.md)

</td><td>

This step is applicable only when you select asynchronous mode of evaluating the recommendations on the contextual side panel in the CSM Workspace.

</td></tr><tr><td>

5

</td><td>

[Configure Recommended Actions component in the UIB](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/ra-csm-enable-ra-variant-record-page.md)

</td><td>

If Recommended Actions doesn't appear on a variant of a record page \(such as the CSM default record page, CSM Interaction record page, or Front-line case page\), ensure that the variant is marked active.

</td></tr><tr><td>

6

</td><td>

[Install Recommended Actions - Advanced](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/install-recommended-actions-cs-app.md)

</td><td>

Installing this application is not mandatory. Download the Recommended Actions - Advanced application from the ServiceNow® Store to create recommendations based on Artificial Intelligence and Machine Learning models developed using ServiceNow® Predictive Intelligence.

</td></tr></tbody>
</table>For more details on Recommended Actions on the record pages such as front-line case page, CSM default record page, etc, see the respective record page topic under the [CSM Configurable Workspace record pages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/csm-config-workspace-record-pages.md).

## Integrating decision trees in Recommended Actions

Optionally, set up the Guided Decisions Experience application so that you can create decision trees and then integrate them in recommended actions. Admins can complete the following setup tasks.

<table id="table_xfr_pf1_1mb"><thead><tr><th>

Step number

</th><th>

Setup task

</th><th>

Description

</th></tr></thead><tbody><tr><td>

1

</td><td>

[Install the Guided Decisions Experience application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/install-guided-decisions-exp-app-new.md)

</td><td>

Install the Guided Decisions Experience application from the ServiceNow® Store. This application enables you to configure decision trees that you can use as recommendations.**Important:** The Guided Decisions Experience \[com.snc.guided\_decisions\_playbook\_experience\] plugin is planned for deprecation in the Denmark release. For more information, see the [Guided Decisions Experience Deprecation: Migrating Guided Decision Trees to Guided Decision Playbooks](https://support.servicenow.com/kb?sys_kb_id=4c606e1847030f1c3b05ff48436d434d&id=kb_article_view) KB article.

</td></tr><tr><td>

2

</td><td>

[Configuring decision trees](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/configuring-guided-decisions.md)

</td><td>

Configure decision trees that agents can use to troubleshoot solutions for customer issues.

</td></tr><tr><td>

3

</td><td>

[Add Guided Decisions to Recommended Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/add-guided-decisions-to-recommended-actions.md)

</td><td>

Add decision trees to recommended actions, so that agents can take relevant action during troubleshooting based on a record context.

</td></tr></tbody>
</table>For more details on the components installed with Guided Decisions Experience application, see [Components installed with Guided Decisions Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/components-installed-with-guided-decisions.md).

