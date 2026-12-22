---
title: Configure the Nexus map configurations
description: Configure the appearance of the Nexus map \(Resilience map\) for a specific main node by defining its UI settings. It involves defining visual elements such as colors, icons, and connector configurations. By configuring the settings at the Nexus map level, you can associate a single main node with multiple Nexus configurations, enabling flexible loading of settings for different entities.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/configure-nexus-map-configurations.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Configure the Main node configurations, Configure, Operational Resilience, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Configure the Nexus map configurations

Configure the appearance of the Nexus map \(Resilience map\) for a specific main node by defining its UI settings. It involves defining visual elements such as colors, icons, and connector configurations. By configuring the settings at the Nexus map level, you can associate a single main node with multiple Nexus configurations, enabling flexible loading of settings for different entities.

## Before you begin

Role required: sn\_oper\_res.admin

## About this task

**Note:** When you create the Nexus map configuration, the system automatically creates the Node configurations and Connector configurations from the Main node configuration, prompting you to configure the node and connector visualization. If you have already created a configuration for a specific node type in another Nexus map configuration, it is pre-populated with the most recently created configuration.

## Procedure

1.  Navigate to **All** &gt; **Data Relationships Framework** &gt; **Main node configuration**.

2.  Open the desired Main node configuration from the list.

    The following example shows the Main node configurations available in the instance.

    \[Omitted image "main-node.png"\] Alt text: Main node configurations.

3.  In the Nexus map configurations related list, select **New**.

    The Nexus map configuration new record is displayed as shown in the example.

    \[Omitted image "nexus-map-new-record-empty.png"\] Alt text: New record.

    For more information on the fields, see [Nexus map configuration form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/nexus-map-configuration-form.md).

4.  Enter a unique name for the Nexus map configuration in the **Name** field.

    The Main node configuration record for which the Nexus map configuration is being configured is displayed by default in the **Main node configuration** field.

5.  Select the desired Workspace in the **Workspace type** field.

    **Note:** If the desired Workspace isn't available in the field, you can create a workspace record by accessing the "Nexus map configuration workspace type" module through the **All** menu.

6.  Add a short description for the Nexus map configuration in the **Short description** field.

7.  To mark the Nexus map configuration as active, select the **Active** option field.

    A sample record is shown for reference.

    \[Omitted image "nexus-map-new-record.png"\] Alt text: Nexus map configuration new record.

8.  To submit the details of the Nexus map configuration, select **Submit**.

    The Nexus map configuration record is displayed in the Nexus map configurations related list as shown in the example.

    \[Omitted image "nexus-map-config-record.png"\] Alt text: Nexus map configuration record.

    Opening the record shows the details of the Nexus map configuration as shown in the following examples.

    \[Omitted image "nexus-map-config-record-tab1.png"\] Alt text: Tab1.\[Omitted image "nexus-map-config-record-tab2.png"\] Alt text: Tab2.

    The **Main node** tab displays the name of the Main node table along with its associated conditions. The **Node UI details** tab shows the Node UI type, which is set to "Node map default node" by default.

    After creating the Nexus map configuration, you might make changes at the Main node level, such as adding or modifying relationships. To synchronize those changes into the Nexus map configuration, use the **Sync from main node configuration** UI action.

    The Node configurations and Connector configurations related lists for the selected Nexus map configuration, as shown in the examples, are displayed in the record.


## What to do next

To configure the node settings for the Nexus map, see [Configure the Node configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/configure-node-configurations.md).

To configure the connector settings for the Nexus map, see [Configure the Connector configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/configure-edge-configurations.md).

