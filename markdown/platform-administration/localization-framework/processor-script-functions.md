---
title: Processor script functions
description: The processor script contains functions that help you extract the translatable content and save the translated content which is included when you configure an artifact.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/localization-framework/processor-script-functions.html
release: brazil
product: Localization Framework
classification: localization-framework
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Artifact configurations, Configure the Localization Framework, Localization Framework, Translation and localization, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Processor script functions

The processor script contains functions that help you extract the translatable content and save the translated content which is included when you configure an artifact.

## getTranslatedContent\(params\)

This function is responsible for extracting the translatable content for the Localization Framework to use and consume that content and contains the following parameters:

|Name|Type|Description|
|----|----|-----------|
|tableName|String|The table name of the artifact record.|
|sysId|String|The sys\_id of the artifact record.|
|language|String|The language into which the artifact has to be translated \(target language\).|

**Note:** This script function is available by default when you configure the processor script. This script function requires that you configure its parameters to build the LFDocumentContent object.

## saveTranslatedContent\(documentContent\)

This function is responsible for saving the translations back to the system and has a parameter which is an object of LFDocumentContent.

All the processor scripts extend LFArtifactProcessorSNC which defines the default implementation of this function, that is, saving the translations to standard tables. Defining this function in the processor script overrides the default behavior.

**Note:** This script function is commented by default when a new processor script is created. For more information, see [Read script helper functions for LFDocumentContentBuilder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-framework/lf-document-content-builder.md).

**Parent Topic:**[Artifact configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-framework/framework-configuration.md)

