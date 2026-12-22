---
title: Configure the rack allocation workflow for TNI
description: Activate the rack placement AI agent and the Racks Allocation Workflow so that the Find Allocation button appears on data center infrastructure allocation change requests.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/telecom-network-inventory/telecommunications-network-inventory/configure-rack-allocation-workflow-tmt.html
release: australia
product: Telecommunications Network Inventory
classification: telecommunications-network-inventory
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Configure agentic workflows, Configure, Telecommunications Network Inventory]
---

# Configure the rack allocation workflow for TNI

Activate the rack placement AI agent and the Racks Allocation Workflow so that the Find Allocation button appears on data center infrastructure allocation change requests.

## Before you begin

Role required: `sn_aia.admin`

The TNI and DCNAM AI Content Collection \(`sn_nidcn_gen_ai`\), Now Assist for Telecommunications \(`sn_telco_gen_ai`\) 2.6.0, and `sn_ai_plat_adv` 4.0.0 are installed.

Users who run the allocation need the role `sn_ni_core.dc_ops_agent` or `sn_ni_core.inventory_agent`.

## About this task

The rack placement AI agent and the Racks Allocation Workflow are inactive when installed. Until both are active, the **Find Allocation** button does not appear on change requests. For the general procedure, see [Configure agentic workflows for ServiceNow Otto](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/configure-agentic-workflows-otto.md).

## Procedure

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic solutions**.

2.  Select the **AI agents** tab, and then open **Rack placement AI agent**.

3.  Select **Activate**.

    A message confirms that the Rack placement AI agent is activated, and the button changes to **Deactivate**.

4.  Open **Racks Allocation Workflow**.

5.  Select **Activate**.

    The workflow status changes to **Active**, and the button changes to **Deactivate**.


## Result

On a change request that uses the **Data Center Infra allocation** change model, the **Find Allocation** button appears for users who have access to the workflow. For more information, see [Data center infra allocation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/data-center-rack-allocation.md).

**Parent Topic:**[Configure agentic workflows for ServiceNow Otto](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/configure-agentic-workflows-otto.md)

**Related topics**  


[Reserve a rack using data center infrastructure allocation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/reserve-a-rack-using-data-center-infra-allocation.md)

[Activate an agentic workflow template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/activate-aia-use-case.md)

