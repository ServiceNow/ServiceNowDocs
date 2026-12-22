---
title: Proactive cases
description: Proactively notifies consumer users of case alerts and enables real-time collaboration with providers without any additional configuration in connected consumer instances.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/service-exchange/service-bridge-v2-proactive-case.html
release: brazil
product: Service Exchange
classification: service-exchange
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [proactive cases, alert monitoring, case notification, consumer notification]
breadcrumb: [Explore, Service Exchange]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Proactive cases

Proactively notifies consumer users of case alerts and enables real-time collaboration with providers without any additional configuration in connected consumer instances.

A proactive case in Service Exchange is similar to the synchronization that occurs between a provider's and customer's instances when the customer submits a service request. However, in this case, the fulfillment process proactively triggers by alert monitoring.

After a customer on boards through Service Exchange, that customer gets notified of cases that are created from alert monitoring. Customers proactively receive up-to-date information about issues that affect them, and are informed about the progress of the resolution of those issues.

How proactive cases work:

1.  An alert related to an onboarded Service Exchange consumer triggers in the provider instance, and the system created a case record.
2.  The system creates a remote task for the case and adds a link to it as a comment on the case.
3.  An automatic Customer Service Management notification is sent to the primary customer contact, and a link to the provider task is also included.
4.  Any state changes or additional comments that are added to the case record in the provider's instance appear in the customer's instance. The status change in the case triggers creation of a case on the provider's instance.

## Set up proactive cases

Proactive cases use the same configuration as remote tasks.

1.  Create and publish a remote task definition \(RTD\) that maps your Case table to the consumer's task table. See [Create a remote task definition in Service Exchange for Providers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/service-exchange/service-bridge-v2-create-remote-tasks-defs.md).
2.  Have the consumer activate the RTD, or turn on Auto activate remote task definition in the consumer settings. See [Activate a remote task definition record in Service Exchange](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/service-exchange/service-bridge-v2-activate-remote-task.md).
3.  Create a flow in Workflow Studio that runs the Create remote task for Consumer action when a case for the consumer's account is created. See [Create a remote task using Workflow Studio in Service Exchange for Providers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/service-exchange/service-bridge-v2-create-remote-task-flow-desig.md).

