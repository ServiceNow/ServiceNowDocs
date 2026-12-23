---
title: Configure Super Intelligence Control Tower
description: Configuring the Control Tower for ServiceNow Otto from the Configurations page.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/intelligent-experiences/ai-control-tower/configuring-ai-governance.html
release: zurich
product: AI Control Tower
classification: ai-control-tower
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
keywords: [Now Assist, Gen AI, Generative AI, AI Governance, Now LLM, large language model]
breadcrumb: [Configure, Super Intelligence Control Tower \(legacy\), Enable AI experiences]
---

# Configure Super Intelligence Control Tower

Configuring the Control Tower for ServiceNow Otto from the **Configurations** page.

## Before you begin

Role required: AI steward \[sn\_ai\_governance.ai\_steward\]

## Procedure

1.  Navigate to the **Workspaces &gt;** **Super Intelligence Control Tower \(Legacy\) &gt;** **Configuration** view in the Control Tower.

2.  Expand **Data** and select **Opt in** under **Data sharing**.

    To view the **Data** section, confirm that the generative AI Controller plugin is installed.

    The **Opt in** option is enabled by default.

    **Note:** Opting out of data sharing can only be reversed by your Account Executive or the Now Support team.

    For more information about Data sharing, see the FAQs \(common questions\) section on the Data Sharing page.

3.  Select **Controls** and activate the **Automatically trigger playbooks** option.

    The **Automatically trigger playbooks** option is inactive by default.

    Enabling the **Automatically trigger playbooks** and adding an AI asset to this environment automatically triggers approval requests.

    **Note:** When the Automatically trigger playbooks isn't enabled, the approval requests aren't generated automatically, however, the asset manager can initiate them manually.

    Verify to have the **Automatically trigger playbooks** option enabled in your production environment.


## Result

The Control Tower is configured.

