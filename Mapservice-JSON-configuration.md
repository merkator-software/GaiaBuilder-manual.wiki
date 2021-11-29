Key| Type| Values | Description
--- | --- | --- | --- 
action | string | "publishSD" | Required, must be publishSD
antialiasingMode | string | "FASTEST", "FAST", "NORMAL", "BEST", "NONE" | Optional, sets the geometry antialiasing mode
aprx | string | | Required, the filename of the ArcGIS Pro document. This file should be in the same directory when publishing from Aprx
capabilities | string | "Map,Query,Data" | Optional, the map service operations which the service should support, should contain a combination of "Map,Query,Data"
content_status| string | "authoritative" / "deprecated" | Optional, label the content in portal as authoritative or deprecated
contentUser | string |  | Optional, the user account the published content must be assigned to
cpuMin | string | | Optional, sets the minimum CPU resource allocation for the microservice (ArcGIS Enterprise on Kubernetes only)
cpuMax | string | | Optional, sets the maximum CPU resource allocation for the microservice (ArcGIS Enterprise on Kubernetes only)
credits | string | | Optional, the Copyright credits of the mapservice
dateFieldsRespectsDaylightSavingTime | bool | true / false | Optional, use daylight savings time when using  dateFieldsTimezoneID
dateFieldsTimezoneID | string | "None", "W. Europe Standard Time", etc |  Optional, set the UTC time field to follow a specific time zone
description | string | | Optional, description text of the mapservice, no (decode) HTML allowed
disableIdentifyRelates | bool | true / false | Optional, enable or disable the display of related information in identify results
enableDynamicLayers | bool | true / false | Optional, enable or disable dynamic layers
extensions | array | extensionobjects | Required, but can be an empty array, enable and configure Mapservice extensions
FeatureService | object | | Optional, can contain overrides for mapservice or featureservice specific portal configurations, allowed keywords: description, portaldescription, portalTitle, summary, tags
keepAliveInterval | integer | -1 - 3600 | Optional, sets the interval in seconds to check and repair instances. -1 disables the check
mapx | string | | Required, the filename of the ArcGIS Pro Mapx. This file should be in the same directory when publishing from Mapx and combined with the -m option
mapxjson | string | | Required, the filename of the ArcGIS Pro Mapx JSON. This file should be in the same directory when publishing from Mapxjson and combined with the -q and -m option
maxDomainCodeCount | integer |  1 - 1000000 | Optional, sets the maximum number of coded domains
maxIdleTime | integer |  1 - 86400| Optional, sets the time in seconds an idle Mapservice can be kept running
maxImageHeight | integer |  256 - 8192 | Optional, sets the maximum image height
maxImageWidth | integer |  256 - 8192 | Optional, sets the maximum image width
maxInstancesPerNode | integer |  1 - 25 | Optional, sets the maximum number of  instances of a Mapservice per server
maxRecordCount | integer |  1 - 100000 | Optional, sets the maximum number of records returned by a query operation
maxSampleSize | integer |  1 - 1000000 | Optional, sets the maximum sample size
maxStartupTime | integer |  1 - 2400 | Optional, sets the maximum startup time in seconds
maxUsageTime | integer |  1 - 2400 | Optional, sets the maximum time in seconds an instance can use to process a request before a timeout is returned
maxWaitTime | integer |  1 - 2400 | Optional, sets the maximum time in seconds an client can wait for a request to be processed before a timeout is returned
MapService | object | | Optional, can contain overrides for mapservice or feature specific portal configurations, allowed keywords: description, portaldescription, portalTitle, summary, tags
memoryMin | string | | Optional, sets the minimum memory resource allocation for the microservice (ArcGIS Enterprise on Kubernetes only)
memoryMax | string | | Optional, sets the maximum memory resource allocation for the microservice (ArcGIS Enterprise on Kubernetes only)
minInstancesPerNode | integer | 0 - 25 | Optional, sets the minimum number of instances of a Mapservice per server
name | string | | Required, the service name
outputdir| string | | Optional, the output directory a geoprocessing service deployed to this ArcGIS Server should use, overrides the default from GaiaBuilder.ini
portaldescription | string | | Optional, description text for the portal item, this discription can contain json-encoded HTML
portalFolder | string | | Optional, the Portal folder the Mapservice is published to
portalLogo| string | | Optional, configures the item logo in portal with specified file. This file should be in the same directory
portalTitle | string | | Optional, sets a different title for the portal item. 
protected | bool | true / false | Optional, protect the items in portal from accidental removal
recycleInterval | integer |  1 - 48 | Optional, sets the recycle interval of the service in hours
recycleStartTime | string | "00:00" - "23:59" | Optional, sets the recycle start time, must be a formatted time string HH:mm
replicaMin | integer | | Optional, 	sets the minimum number of replicas for the microservice (ArcGIS Enterprise on Kubernetes only)
replicaMax | integer | | Optional, 	sets the maximum number of replicas for the microservice (ArcGIS Enterprise on Kubernetes only)
schemaLockingEnabled | bool | true / false | Optional, enable or disable schema locking by the service
serverFolder | string | | Optional, the ArcGIS Server folder the Mapservice is published to
servers | array | ServerObject | Required, One or more server or environment configurations
serviceType | string | "MapServer" | Required, must be MapServer
sharedSoc | bool | true / false |  Optional, true will publish the service to a Shared Instance SOC on ArcGIS Enterprise 10.7 or higher
summary | string |  | Required, the summary of the Mapservice
tags | string |  | Required, comma separated list of tags for the service
textAntialiasingMode | string | "NORMAL", "FORCE", "NONE" | Optional, sets the label text antialiasing mode
layerDescriptionTemplate | string |  | Optional, template text for individual layer description, placeholders {layerName}, {dataset}, {definitionExpression}. Requires version 1.3
tableDescriptionTemplate | string |  | Optional, defaults to layerDescriptionTemplate when not present, template text for individual table description, placeholders {layerName}, {dataset}, {definitionExpression}. Requires version 1.3
layerTitleTemplate | string |  | Optional, template text for individual layer or table title, placeholders {layerName}. Requires version 1.3
layerSnippetTemplate | string |  | Optional, template text for individual layer or table snippet, placeholders {layerName}. Requires version 1.3
registerMapserviceLayers | bool | true / false | Optional, register the individual layers in the mapservice as Portal items. Requires version 1.3
registerMapserviceTables | bool | true / false | Optional, register the individual tables in the mapservice as Portal items. Requires version 1.3
registerFeatureserviceLayers | bool | true / false | Optional, register the individual layers in the featureservice as Portal items. Requires version 1.3
registerFeatureserviceTables | bool | true / false | Optional,  register the individual tables in the featureservice as Portal items. Requires version 1.3
 