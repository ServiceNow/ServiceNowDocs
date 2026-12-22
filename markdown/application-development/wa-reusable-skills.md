---
title: Reusable skills for adaptive desktop actions for web
description: Reusable skills let the agent reuse steps from its successful runs on a website. Replay can reduce model turns and run time.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/wa-reusable-skills.html
release: brazil
topic_type: concept
last_updated: "2026-12-11"
reading_time_minutes: 2
keywords: [adaptive learning, record and replay, web agent, functional blocks]
breadcrumb: [Adaptive desktop actions for web, Explore, AI Desktop Actions, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Reusable skills for adaptive desktop actions for web

Reusable skills let the agent reuse steps from its successful runs on a website. Replay can reduce model turns and run time.

**Important:**

Generative AI may produce inaccurate or incomplete information. Always validate AI-generated content.

## Key benefits

Without reusable skills, every run reasons through the whole task from the start, even when the agent has done the same task on the same website before. Each run costs model turns, time, and tokens, and the route the model takes can differ from run to run. Reusable skills can provide the following benefits on websites that the web agent has already used:

-   Fewer model turns
-   Faster runs
-   More consistent results

**Note:** If a run has failed or timed-out steps, the agent learns the run without those steps, provided the agent recovers and the goal finishes. The agent doesn't learn a run that gave up after its last failure.

## How it works

**Note:** The **sn\_naa.adaptive\_learning.enabled** system property turns recording and replay on or off together. The property is off by default. When the property is off, the web agent records nothing, replays nothing, and runs go through the reasoning loop as before. For the list of components that install with agentic desktop, see [Components installed with AI Desktop Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/components-installed-with-agentic-desktop.md).

Reusable skills have the following parts:

-   Recording: When a goal succeeds, the web agent stores the steps it took as reusable functional blocks. The agent groups the blocks by website in a block library for that host.
-   Filtering and merging: Recording filters out noise such as scrolls, waits, repeated clicks, and positional picks. Repeated runs merge into one block instead of creating copies.
-   Retrieval: When a goal targets a website with recorded blocks, the agent finds the blocks that the goal needs. The agent keeps the blocks that the goal asks for and their prerequisites, and orders them by the goal and their dependencies.
-   Value filling: Blocks hold the steps and the fields they fill, but no values. Replay takes field values from the wording of the new goal.
-   Replay: The Chrome extension performs the planned steps directly. Replay stops before a step it can't do, such as a value that the goal doesn't give, a page opened part-way through the flow, or a failure.
-   Handover and resume: When replay can't continue, the agent completes the remaining steps in probabilistic mode. Replay then resumes after the gap.

**Note:** If the goal gives a user name and password, replay completes the login. If the goal names a stored credential, replay stops before the login fields and the agent logs in with the Login tool. Replay then continues with the steps after the login. The agent doesn't write credential values to recorded blocks, replay steps, or logs.

