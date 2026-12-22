---
title: Config API
description: The Config API provides constants and functions for reading and writing Next Experience UI Framework configuration values. These values include the base URL used by the HTTP and GraphQL effects in an embeddable environment.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/config-next-experience-ui-framework.html
release: brazil
topic_type: reference
last_updated: "2026-09-22"
reading_time_minutes: 1
keywords: [Config API, getConfigItem, setConfigItem, getConfig, observeConfigItem, setEmbeddableBaseUrl, getEmbeddableBaseUrl, AMB\_GC]
breadcrumb: [API reference, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Config API

The Config API provides constants and functions for reading and writing Next Experience UI Framework configuration values. These values include the base URL used by the HTTP and GraphQL effects in an embeddable environment.

The Config API exposes constants for reading and setting individual configuration values. It also exposes functions for working with the configuration instance as a whole.

## setEmbeddableBaseUrl

`setEmbeddableBaseUrl(url)` is the setter for the `baseUrl` value used in an embeddable environment. Kind: global constant. Return type: `void`.

|Parameter|Type|Description|
|---------|----|-----------|
|`url`|`string`|Value to use as the base URL.|

## getEmbeddableBaseUrl

`getEmbeddableBaseUrl` is the getter for the `baseUrl` value used in an embeddable environment. The HTTP effect and GraphQL effect call this function when preparing a request `url`. Kind: global constant. Return type: `string`.

This constant takes no parameters.

## getConfigItem

`getConfigItem` is the getter for a configuration value. Kind: global constant. Returns an `Object` containing the key and value of the requested config item.

|Parameter|Type|
|---------|----|
|`path`|`String`|

## AMB\_GC

`AMB_GC` holds config values. Kind: global constant.

## getConfig

`getConfig()` returns the config instance. Kind: global function.

This function takes no parameters.

## observeConfigItem

`observeConfigItem(path, fn)` registers an observer function on a config item and returns a function that removes the observer. Kind: global function.

|Parameter|Type|
|---------|----|
|`path`|`String`|
|`fn`|`function`|

## setConfigItem

`setConfigItem(path, value)` is the setter for a Seismic configuration value. Kind: global function. Returns an `Object` containing the key and value of the config item that was set.

|Parameter|Type|
|---------|----|
|`path`|`String`|
|`value`|`*`|

