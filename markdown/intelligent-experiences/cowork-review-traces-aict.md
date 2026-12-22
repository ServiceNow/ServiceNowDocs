---
title: Review Arc traces in Control Tower
description: Check the quality and safety scores of Arc sessions in Control Tower, and then open a session or trace to see each metric's score and details.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/cowork-review-traces-aict.html
release: australia
topic_type: task
last_updated: "2026-09-30"
reading_time_minutes: 3
keywords: [Control Tower, traces, Monitor tab, sample rate]
breadcrumb: [Trace evaluation for Arc in Control Tower, Configure, ServiceNow Arc, Enable AI experiences]
---

# Review Arc traces in Control Tower

Check the quality and safety scores of Arc sessions in Control Tower, and then open a session or trace to see each metric's score and details.

## Before you begin

The Control Tower for Enterprise AI Foundation plugin \(sn\_aict\_foundation\) must be activated on the instance. You can't review Arc traces until this plugin is active.

Role required: sn\_app\_arc.admin and sn\_ai\_governance.ai\_steward, or sn\_app\_arc.user and sn\_ai\_observe.ai\_data\_sender

## About this task

-   In Control Tower, each AI system is tracked as an asset in the Inventory. Arc appears as the ServiceNow Arc Agent asset, which Control Tower creates when a user connects Arc to the instance. The asset starts in the Unmanaged state, with limited functionality, and shows traces only after you move it to the Managed state. Nothing else needs to be configured to receive traces. For more information about asset states, see [Managed and unmanaged AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-ai-managed-unmanaged.md).
-   Review traces to see how users work with Arc and to catch a drop in quality or safety scores, or a security issue in a response.
-   For how Control Tower scores traces, see [Trace evaluation for Arc in Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/cowork-trace-evaluation.md).

## Procedure

1.  Navigate to **All** &gt; **Control Tower** &gt; **Home**.

2.  Select **Inventory**.

3.  In the search field, enter `Arc`.

4.  Select **ServiceNow Arc Agent**.

5.  To move the asset to the Managed state, select **Move to Managed**.

    The asset shows Managed, and the **Monitor** tab appears.

    To move several assets at once from the Inventory list, see [Move AI assets to managed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-move-assets-to-managed.md).

6.  Select the **Monitor** tab.

    The tab shows the average overall quality and safety scores, the metrics evaluated and their sample rate, average latency and tokens per session, and agent activity over time.

    **Note:** Scores appear only after evaluation finishes, which takes some time after a trace arrives. Until then, the score cards show no data. Refresh the page to see new scores.

7.  Scroll to **Recent evaluated sessions** and review the quality and safety score for each session.

8.  Select a session.

    The session page lists the lowest scoring metrics, a score and reason for each metric, and the traces in the session.

9.  Select a trace, and then select a span.

    The span details show each metric score and the reason behind it.

    To trace a low score to its cause, see [Investigate a low-scoring session](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mon-ai-investigate-session-task.md).

10. To change which metrics run on this asset, select the gear icon on the **Metrics evaluated** card.

    Select the metrics in **Edit metrics evaluated for this asset**, and then select **Save metric**.

    For the available metrics, see [Evaluation metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mon-ai-evaluation-metrics-reference.md).

    For more options, including sample rates for this asset, see [Configure asset-specific metrics for external AI systems](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mon-ai-configure-asset-metrics-external.md).

11. To score more traces, navigate to **All** &gt; **Control Tower** &gt; **Home** &gt; **Settings** &gt; **Rules and templates** &gt; **Evaluation**, and increase the **Sample rate** on the **AI evaluations** sub tab.

    Select **Update** to save the change.

    For more information about evaluation settings, see [Activate evaluation scoring for external AI systems](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mon-ai-monitor-external-ai-system.md).

    To set the sample rate for each metric, see [Configure global metrics for external AI systems](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/mon-ai-configure-global-metrics-external.md).


**Parent Topic:**[Trace evaluation for Arc in Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/cowork-trace-evaluation.md)

