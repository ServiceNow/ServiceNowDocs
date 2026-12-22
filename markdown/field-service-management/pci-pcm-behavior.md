---
title: Preserve calculated interval and Preserve calculated meter behavior
description: The Preserve calculated interval \(PCI\) and Preserve calculated meter \(PCM\) settings on a planned work schedule determine how upcoming schedule occurrences are calculated: PCI from work order completion dates, and PCM from meter readings.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/field-service-management/pci-pcm-behavior.html
release: australia
topic_type: reference
last_updated: "2026-11-30"
reading_time_minutes: 9
keywords: [preserve calculated interval, preserve calculated meter, PCI, PCM, next run value]
breadcrumb: [Reference, Field Service Management]
---

# Preserve calculated interval and Preserve calculated meter behavior

The **Preserve calculated interval** \(PCI\) and **Preserve calculated meter** \(PCM\) settings on a planned work schedule determine how upcoming schedule occurrences are calculated: PCI from work order completion dates, and PCM from meter readings.

A planned work schedule creates schedule occurrences. A schedule occurrence is the record that shows when work is due for an asset, and the system creates a work order from it. Each asset in a plan has a plan work record that stores the date or meter value of its next occurrence.

Duration-based schedules calculate occurrences from dates, and the **Preserve calculated interval** setting controls whether those dates follow the original plan or the actual completion of each work order. Meter-based schedules calculate occurrences from meter readings, and the **Preserve calculated meter** setting controls whether the next meter value follows the original checkpoints or the actual readings.

## Preserve calculated interval

The **Preserve calculated interval** check box is available only for duration-based schedules that use one of these trigger types:

-   Interval
-   Monthly, with the **Fixed** option
-   Annually, with the **Fixed** option

PCI doesn’t apply to Weekly schedules or to Monthly or Annually schedules with the **Floating** option.

|PCI setting|Behavior|Use case|
|-----------|--------|--------|
|Selected|Each occurrence keeps its original calculated date, whenever the previous work order is completed.|Work that must follow a fixed calendar, such as a quarterly elevator service due on January 1, April 1, July 1, and October 1 under a maintenance contract. If one maintenance is late, the next maintenance stays on its scheduled date. The plan is predictable, and forecasting is supported.|
|Cleared \(Not selected\)|The next occurrence is calculated from the completion date of the previous work order, whether the work order is completed early, on time, or late.|Work where the time between visits matters more than the calendar, such as replacing an air filter every 90 days. If one replacement is done late or early, every later replacement moves with it, so each filter is used for the full 90 days.|

## Calculation of the next date when PCI is cleared

When the **Preserve calculated interval** check box is cleared, the next occurrence is calculated from the completion date by using the schedule’s repeat setting.

|Trigger type|Next occurrence|
|------------|---------------|
|Interval|The completion date plus the number of days in the **Repeat** field.|
|Monthly \(fixed\)|The completion date plus the number of months in the **Repeat every** field.|
|Annually \(fixed\)|The completion date plus the number of years in the **Repeat every** field.|

The completion date is the date the work order is closed. Later updates to a closed work order, such as a comment or an automatic update, don’t change the completion date, so they don’t move the schedule.

For example, if a work order is closed on November 5 and a comment is added on November 8, the completion date stays November 5. The next occurrence is calculated from November 5.

## Examples of PCI behavior

In this example, the work order for the first occurrence is due January 31, and the next occurrence is originally planned for March 2.

|Work order completed|Next occurrence with PCI selected|Next occurrence with PCI cleared|
|--------------------|---------------------------------|--------------------------------|
|February 10 \(10 days late\)|March 2|March 12|
|January 20 \(11 days early\)|March 2|February 19|
|January 31 \(on time\)|March 2|March 2|

|Schedule|Occurrence due|Work order completed|Next occurrence with PCI selected|Next occurrence with PCI cleared|
|--------|--------------|--------------------|---------------------------------|--------------------------------|
|Monthly \(fixed\), repeats every 2 months|October 29|November 5|December 29|January 5|
|Annually \(fixed\), repeats every year|October 29, 2026|December 5, 2026|October 29, 2027|December 5, 2027|

## Preserve calculated meter

Meter-based schedules plan work by a meter reading, such as runtime hours or mileage, instead of by a date.

When you create a meter-based schedule, the system calculates the next run value, which is the meter reading at which work is next due, and stores it on the plan work record. The first next run value is always higher than the current reading.

Two settings control the next run values.

|Setting|Where you set it|What it controls|
|-------|----------------|----------------|
|`sn_fsm_planned_wm.consider_initial_meter_reading`|System property|Where the first next run value is counted from.|
|**Preserve calculated meter**|Check box on the schedule|How every later next run value is calculated.|

## Initial meter reading

The `sn_fsm_planned_wm.consider_initial_meter_reading` property sets only the first next run value. The **Preserve calculated meter** setting doesn’t affect the first value.

-   When the property is set to true, the first next run value is the current meter reading plus the value in the **Every** field.
-   When the property is set to false, the first next run value is the first multiple of the **Every** value that is higher than the current reading.

|Current meter reading|Property set to true|Property set to false|
|---------------------|--------------------|---------------------|
|0|1,000|1,000|
|999|1,999|1,000|
|1,000 \(exact multiple\)|2,000|2,000|

Set the property to **true** for a new asset that already has a reading, such as factory runtime, so that maintenance is counted from the asset’s own starting point. Set it to **false** for an existing fleet that you add to a plan partway through its life, so that the checkpoints fall on round numbers.

## PCM behavior

|PCM setting|Behavior|Use case|
|-----------|--------|--------|
|Selected|Next run values stay on the original checkpoints, however late an occurrence is created. The checkpoints are the first next run value plus multiples of the **Every** value.|Maintenance that must happen at fixed meter points, such as a manufacturer service interval of every 1,000 hours of runtime.|
|Cleared|Each next run value restarts from the actual reading. It’s the reading when the occurrence was created, plus the **Every** value.|Maintenance that must follow a fixed amount of use since the last service, such as a car service every 1,000 kilometers from the reading at the last service.|

After the first next run value, only the **Preserve calculated meter** setting decides the next run value. With PCM selected, the checkpoints build on the first value, so the initial meter reading property decides where they fall. With PCM cleared, the values restart from the readings, so the property has no further effect.

## Work order completion for meter-based schedules

The meter reading when a work order is completed doesn’t change the next run value. The next run value is based only on the reading when the occurrence was created.

The reading usually changes very little between when work starts and when it’s completed, so the difference doesn’t affect the maintenance plan. Using the completion reading could also move or cancel later occurrences and work orders, for example, when a work order is closed long after it was created.

If you need next run values based on the completion reading, you can customize the behavior, for example, with a business rule that runs when a work order is completed.

The meter reading at completion is recorded on the occurrence as the last completion value, for reference only. It doesn’t change the next run value.

## Examples of PCM behavior

These examples use a schedule with an **Every** value of 1,000. When the schedule is created, no occurrence exists, and the plan work record shows the first next run value. Each later column shows the next run value after an occurrence is created at that reading. The occurrence value is always the reading itself.

|PCM setting|Consider initial meter reading property|First next run value|After reading 1,650|After reading 2,700|After reading 8,000|
|-----------|---------------------------------------|--------------------|-------------------|-------------------|-------------------|
|Selected|True|1,500|2,500|3,500|8,500|
|Selected|False|1,000|2,000|3,000|9,000|
|Cleared|True|1,500|2,650|3,700|9,000|
|Cleared|False|1,000|2,650|3,700|9,000|

|PCM setting|Consider initial meter reading property|First next run value|After reading 2,700|After reading 3,750|After reading 8,000|
|-----------|---------------------------------------|--------------------|-------------------|-------------------|-------------------|
|Selected|True|2,600|3,600|4,600|8,600|
|Selected|False|2,000|3,000|4,000|9,000|
|Cleared|True|2,600|3,700|4,750|9,000|
|Cleared|False|2,000|3,700|4,750|9,000|

How to read the examples:

-   With PCM selected and the property set to true, the values stay at the initial reading plus a multiple of 1,000. A jump to 8,000 gives 8,500 when the initial reading is 500, not 9,000.
-   With PCM selected and the property set to false, the values stay at round multiples of 1,000, and the initial reading is ignored.
-   With PCM cleared, each value is the reading plus 1,000. For example, a reading of 1,650 gives 2,650.
-   With PCM cleared, the two rows differ only in the first next run value. After that, they’re identical, because the property affects only the first value.

|Scenario|Result|
|--------|------|
|The meter jumps past the next run value. The property is set to false, the initial reading is 500, and the next run value is 1,000. The reading goes straight to 1,300.|An occurrence is created with a value of 1,300. The next run value becomes 2,300. The nightly scheduled job creates the work order for the 1,300 occurrence.|
|The completion reading differs from the occurrence reading. An occurrence is created at 1,500. The car is returned at 1,800 when the work order is completed.|The next run value stays 2,500 \(1,500 plus 1,000\). The completion reading of 1,800 isn’t used.|
|The work order is still open at the next reading. An occurrence is created at 2,600, so the next run value is 3,600. The work order for that occurrence is completed at a reading of 3,000.|The next run value stays 3,600. It doesn’t move to 4,000.|

## Forecasting

Forecasting is set on the plan. When forecasting is turned on, the system creates upcoming occurrences and work orders in advance, so that you can see planned work ahead of time.

|Schedule|Forecasting|Reason|
|--------|-----------|------|
|Duration-based, PCI selected|Supported|Occurrence dates are fixed in advance, so forecasted occurrences show a reliable plan.|
|Duration-based, PCI cleared|Not supported|The dates change after most completions, so forecasted occurrences wouldn’t show a reliable plan.|
|Meter-based|Not supported|Forecasting needs a number of occurrences over a number of days, and it isn’t known when a meter reading will reach the next run value.|

**Parent Topic:**[Field Service Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/fsm-reference.md)

**Related topics**  


[Learn about triggers for work schedules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/schedule-trigger-types.md)

[Configure a work schedule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/work-order-management/configure-work-plan.md)

[Planned Work Management system properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/planned_work_management_sys_properties.md)

