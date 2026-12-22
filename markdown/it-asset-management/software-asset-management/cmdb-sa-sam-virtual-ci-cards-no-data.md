---
title: Empty Virtual CI relationships cards
description: Find out why a card on the Virtual CI relationships sub-tab of the Software Asset Management \(SAM\) advisor dashboard displays no data.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/cmdb-sa-sam-virtual-ci-cards-no-data.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: topic
last_updated: "2026-11-10"
reading_time_minutes: 1
keywords: [SAM advisor dashboard no data, Virtual CI relationships empty card, virtual CIs on hosts without cluster relationships, CMDB Query Builder saved queries]
breadcrumb: [Use SAM advisor, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Empty Virtual CI relationships cards

Find out why a card on the **Virtual CI relationships** sub-tab of the Software Asset Management \(SAM\) advisor dashboard displays no data.

## Symptom

A card on the **Virtual CI relationships** sub-tab of the SAM advisor dashboard displays a message indicating that no data is available. The message also indicates that no scores exist for the selected criteria. The card doesn't display a score.

## Cause

No software installs match the criteria of the card. The cards count only software installs of the software products in the SAM advisor scope. The data collection stores a result only for matching installs, so a card without matching installs has no score to display.

For a card that counts missing or incorrect relationships, no data can also mean that the data collection found no such CIs. For the criteria of each card, see [Virtual CI relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/cmdb-sa-sam-dashboard.md).

## Resolution

## Procedure

1.  In the navigation filter, enter `cmdb_ci_win_server.list`.

    To check Linux Server CIs, enter `cmdb_ci_linux_server.list`.

2.  Filter the list on \[**Is Virtual**\] \[**is**\] \[**true**\].

    If neither list has records, the cards that count virtual server CIs have no data.


## Cause

The Virtual CIs on hosts without cluster relationships card has no data when its saved CMDB Query Builder queries return no results during the latest data collection. For example, a query times out or ends with an error.

## Resolution

## Procedure

1.  Check the card again after the next run of the **CMDB Advisor - SAM Daily Data Collection** scheduled job.


