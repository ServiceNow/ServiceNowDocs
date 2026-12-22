---
title: Set up Planning dependency update configuration
description: Configure the Planning dependency update configuration record to configure the plan record \(for which the dependencies are updated\), its target records, sources, and notification preferences.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/conf-plan-dep-update-confi-module.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configuring planning dependency updates, Dependency Configuration records, General administration setup for BCM, Configure, Business Continuity Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Set up Planning dependency update configuration

Configure the Planning dependency update configuration record to configure the plan record \(for which the dependencies are updated\), its target records, sources, and notification preferences.

## Before you begin

Role required: sn\_bcm.admin, sn\_bcp.plan\_admin

## Procedure

1.  Navigate to **Business Continuity** &gt; **General Administration** &gt; **Planning dependency update configuration**.

2.  Select **New**.

    The example shows the Planning dependency update configuration record.

    \[Omitted image "plan-dep-update-config.png"\] Alt text: Updating the BCP dependencies.

3.  On the form, fill in the fields.

    For more information on the fields in the form, see [Planning dependency update configuration form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/pla-dep-update-confi-form.md).

4.  Select **Submit**.

    Based on the sources and preferences configured in the Planning dependency update configuration record, the planning dependency updates are automatically updated for the plan record.

    The BCP owner and approver review the updated dependencies and complete the BCP workflow.


-   **[Planning dependency update configuration form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/pla-dep-update-confi-form.md)**  
Use the Planning dependency update configuration form to configure the plan record, its sources, and preferences such as the plan record name, sources, and notification preferences. You can also schedule an auto-update of the related assets in the plans.

**Parent Topic:**[Configuring planning dependency updates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/confi-planning-dep-updates.md)

