---
title: Activity stream
description: Learn about how the CSM Agent Workspace Activity stream functions in CSM Configurable Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/migration-activity-stream.html
release: brazil
topic_type: concept
last_updated: "2026-10-25"
reading_time_minutes: 1
breadcrumb: [Migrate Agent Workspace features to CSM/FSM Configurable Workspace, Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Activity stream

Learn about how the CSM Agent Workspace Activity stream functions in CSM Configurable Workspace.

Activity stream enables agents to communicate with requesters and make internal notes about the work done on a record. Configure the Activity stream and Activity stream Compose components in UI Builder to set up Activity stream in CSM Configurable Workspace.

The activity stream is available on the base system record pages, such as the CSM default record page. If you customized the activity stream in CSM Agent Workspace, map those parameters to the UI Builder component parameters in the following table.

For more information about the Activity Stream component, see the [Next Experience Components documentation](https://developer.servicenow.com/dev.do#!/reference/next-experience/components?&query=&order_by=nameAsc&limit=120&offset=0&categories[]=uib_component&categories[]=uib_macroponent-component&categories[]=uib_facades) and select **Activity Stream** from the list of Next Experience Components.

## Activity Stream corresponding parameters

CSM Agent Workspace Activity stream matched with CSM Configurable Workspace parameters.

**Note:** Not every CSM Configurable Workspace component parameter has a corresponding CSM Agent Workspace \(legacy\) parameter.

|Component|Legacy component name|Legacy component parameter name|UIB component parameter name|
|---------|---------------------|-------------------------------|----------------------------|
|Activity Stream|now-activity-stream-connected|table|table|
|sysID|sysID|
|isNewRecord|isNewRecord|
| |title|
| |view|
| |showConversationFilter|
| |showTileAvatars|
| |showTileIcons|
| |events|
| |supplemental|
| |ambChannels|
| |filterOptions|
| |timestamp|
|Activity Stream compose|now-activity-stream-compose-connected|table|table|
|sysID|sysID|
|isNewRecord|isNewRecord|
|fields|Fields|
| |title|
| |useTabs|

