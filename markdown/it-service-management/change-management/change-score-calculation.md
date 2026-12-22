---
title: Success score calculation
description: To calculate the success score, formula indicators are provided. These indicators apply the multiplication operation to the data collected by the automated indicators to arrive at the final score.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/change-management/change-score-calculation.html
release: brazil
product: Change Management
classification: change-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Change success score, Configure, Change Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Success score calculation

To calculate the success score, formula indicators are provided. These indicators apply the multiplication operation to the data collected by the automated indicators to arrive at the final score.

You can view the Change success score formula indicators in Performance Analytics under the indicator group **Change success score - multipliers**.

The following table lists the default multipliers used in the success score calculation.

|Automated indicator|Multiplier applied by formula indicator|
|-------------------|---------------------------------------|
|Successful changes|3|
|Successful changes with issues|-2|
|Unsuccessful changes|-5|
|P1 incident caused by change|-10|
|P2 incident caused by change|-5|
|P3 incident caused by change|-2|

-   **[Modify score calculation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/modify-success-score-calculations.md)**  
Modify the multiplier values in the formula indicators to calculate the final success score.

**Parent Topic:**[Change success score](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/change-success-score.md)

