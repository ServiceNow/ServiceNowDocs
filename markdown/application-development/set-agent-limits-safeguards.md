---
title: Set agent limits and safeguards
description: Limit how long the agent runs and when it checks in with you, so that you stay in control of long runs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/set-agent-limits-safeguards.html
release: brazil
topic_type: task
last_updated: "2026-09-27"
reading_time_minutes: 1
keywords: [agent controls, max turns, check in turn, soft deletes, Read Aloud]
breadcrumb: [Use, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Set agent limits and safeguards

Limit how long the agent runs and when it checks in with you, so that you stay in control of long runs.

## Before you begin

Role required: sn\_app\_arc.user

## About this task

-   These limits work alongside the agent's own retry limit. When the agent makes several attempts at the same task without success, it stops and reports the problem instead of retrying indefinitely.
-   When a policy blocks an action, the agent reports the block and the reason and makes no further attempts. It doesn't try to work around the block.

## Procedure

1.  Navigate to **Settings** &gt; **General**.

2.  Scroll down to **Agent controls**.

3.  In **Max turns**, move the slider to the number of turns the agent can take before it stops with an error.

4.  In **Check-in at turn**, move the slider to the turn where the agent pauses and prompts you to confirm whether to continue.

    To turn off the pause, move the slider to 0. Set this value lower than **Max turns** so that the pause occurs before the hard stop.

5.  To have the agent evaluate its own progress at the check in turn instead of pausing, select **Let the agent decide**.

    The agent still pauses when it can't determine how to proceed.

6.  To listen to long responses read aloud, select **Read Aloud**.

    A speaker button appears on agent responses.

7.  To keep deleted files and folders recoverable, select **Soft Deletes**.

    The agent moves deleted items to a `dump/` directory with restore instructions instead of removing them permanently.

8.  In the **Retention \(days\)** field, enter the number of days to keep deleted items.

    When Arc starts, it permanently removes items older than the retention period.

9.  To view or restore deleted items, select **Browse Deleted Files**.

10. To return all settings to their default values, select **Reset to defaults**.


## Result

The agent uses your settings on its next run.

**Parent Topic:**[Using ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/servicenow-cowork-using.md)

