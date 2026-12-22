---
title: How objective weights affect optimization
description: Understand how objective weights influence optimization results when objectives use different measures.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/how-objective-weights-affect-optimization.html
release: brazil
topic_type: reference
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Objectives and constraints installed, Schedule Optimization components, Reference, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# How objective weights affect optimization

Understand how objective weights influence optimization results when objectives use different measures.

## Weight conversion

Each objective measures something different. For example, travel is measured in hours, while unscheduled tasks are counted individually. Schedule Optimization converts these different measures into comparable costs and evaluates them. A higher weight doesn’t guarantee an objective is prioritized over another. The outcome depends on its weight and the weights of the other active objectives. For example, with the default settings, Schedule Optimization adds an unscheduled task to the schedule when the extra travel needed to reach it is 2 hours or less. If you increase the Minimize travel time weight to 50, travel has a much greater effect on the optimization result. Schedule Optimization then adds a task only when the extra travel is less than about 2.4 minutes. As a result, more tasks may remain unscheduled.

## Weight adjustment example guidelines

Choose your goal, then adjust the weights.

|Goal|Objective|Weight|
|----|---------|------|
|More tasks scheduled|Maximize task assignment|Set the weight to 100, then adjust other objectives to balance the schedule.|
|Higher-priority tasks scheduled first|Maximize higher priority task assignments|Raise the weight.|
|Less driving time|Minimize travel time|Raise the weight a little at a time. If the weight is too high, tasks may remain unscheduled.|
|Tasks started sooner|Minimize task start times|Raise the weight to favor earlier starts.|
|Fewer SLA violations|Minimize SLA violation \(hourly or fixed\)|Raise the weight for the SLA type you track.|
|Less overtime|Minimize overtime|Raise the weight.|
|Workload spread evenly|Maximize balance in number of hours|Raise the weight to spread work across technicians.|

## Test your changes

The steps to test your changes are:

1.  Choose the result you want to improve.
2.  Raise that objective’s weight, or lower the weights of objectives that compete with it.
3.  Run Schedule Optimization on the same sample data each time.
4.  Compare the results. Keep the change if it improves the result. Adjust the weights for different results and rerun the sample data.

**Parent Topic:**[Objectives and constraints used with Schedule Optimization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/hard-soft-constraints.md)

