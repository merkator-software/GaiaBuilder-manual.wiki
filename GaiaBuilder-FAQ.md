<a id="top"></a>
# GaiaBuilder FAQ

Oct 13, 2026

## Contents

- [Installation, upgrades and build server](#install)
  - [The pipeline fails with "The Product License has not been initialized". Why?](#install-2)
  - [After an Enterprise/Pro upgrade, publishing fails with "getaddrinfo failed" or requests go to www.arcgis.com](#install-3)
  - [After upgrading Portal and the Python modules, the pipeline fails with "maximum recursion depth exceeded"](#install-4)
  - [Publishing to ArcGIS Enterprise on Kubernetes fails](#install-5)
  - [After moving GaiaBuilder to a new build server, pipeline.ps1 fails with "AuthorizationManager check failed"](#install-6)
  - [After a Portal patch, some add-in tools show a red exclamation mark and fail](#install-7)
  - [Python toolboxes sometimes fail to load with an empty error](#install-8)
  - ["Import Map From JSON" fails under a new Windows user](#install-9)
  - [Does GaiaBuilder support a highly available ArcGIS Enterprise setup?](#install-10)
  - [The option for multiple .mapx/.pagx files is missing in the configuration form](#install-11)
- [Pipelines and deployment](#pipelines)
  - [My Azure DevOps pipelines hang and never finish](#pipelines-1)
  - [The pipeline fails with an unclear error while updating services](#pipelines-2)
  - [The pipeline creates duplicate feature layers and runs twice as long](#pipelines-3)
  - [I added a new environment and deployment fails with KeyError](#pipelines-4)
  - [The pipeline fails with 'NoneType' object has no attribute 'upper'](#pipelines-5)
  - [How do I use MANUAL_BUILD_LIST?](#pipelines-6)
  - [Can I mix a wildcard with explicit paths in the release file list?](#pipelines-7)
  - [Deploying content to ArcGIS Online from the pipeline fails](#pipelines-8)
  - [Can I develop on feature branches?](#pipelines-9)
  - [After a release, web maps or apps show a mix of old and new settings](#pipelines-10)
  - [The pipeline still calls arcpy after moving to an ArcGIS API for Python-only setup](#pipelines-11)
  - [Publishing fails with "ERROR 001369: Failed to rename service"](#pipelines-12)
  - [Deleting a service with "action": "deleteService" fails](#pipelines-13)
  - [Polling GP jobs on a standalone ArcGIS Server gives token errors](#pipelines-14)
- [Map services and aprx.json](#map-services)
  - [Since Enterprise 11.5 / Pro 3.5, publishing map services from existing configs fails](#map-services-1)
  - [Can GaiaBuilder keep advanced service properties such as javaHeapSize?](#map-services-2)
  - [Can I set min/max instances or other settings per environment?](#map-services-3)
  - [How do I control or force a service's portal item ID?](#map-services-4)
  - [How do I deploy a referenced vector tile layer?](#map-services-5)
  - [Import Service Configuration fails with 'NoneType' object is not subscriptable](#map-services-6)
  - [Referenced feature layers have the wrong layer ID or a missing REST endpoint](#map-services-7)
  - [Republishing a Parcel Fabric or Utility Network service fails](#map-services-8)
  - [Symbols look broken after publishing with GaiaBuilder](#map-services-9)
  - [Pop-up changes don't show after overwriting a map image layer](#map-services-10)
  - [Are query layers supported?](#map-services-11)
  - [A SOI policy uses portal group IDs that differ per environment](#map-services-12)
  - [Environment-specific URLs in Arcade pop-ups aren't rewritten](#map-services-13)
- [Geoprocessing services and toolboxes](#gp)
  - [The pipeline doesn't pick up my latest Python code for a GP service](#gp-1)
  - [The same GP service gets a different item ID in each portal](#gp-2)
  - [How do I deploy a Python toolbox with the ArcGIS Pro project template?](#gp-3)
- [Data sources and rewrites](#data-sources)
  - [The deployed service points to the right table in the wrong database instance](#data-sources-1)
  - [A file geodatabase has a different path in TEST and PROD](#data-sources-2)
  - [Data on a mapped drive gives broken links after publishing](#data-sources-3)
  - [A Utility Network service fails because the DirtyAreas name differs per database](#data-sources-4)
  - [The add-in can't read a configuration file that contains a database username](#data-sources-5)
  - [Deployed content still points to services in the wrong environment](#data-sources-6)
  - [References inside dashboards are not rewritten](#data-sources-7)
  - [Our production database moves to a new server. What changes in GaiaBuilder?](#data-sources-8)
  - [A layer joined to a table has broken datasources through GaiaBuilder](#data-sources-9)
  - [A service has broken datasources after deploying through GaiaBuilder. What should I check?](#data-sources-10)
- [Portal content: web maps, apps, sharing and proxy items](#portal)
  - [How do I get changes made in Git back into my DEV portal?](#portal-1)
  - [Publishing an Experience Builder app creates a second item](#portal-2)
  - [I removed a group from the sharing config, but the item is still shared with it](#portal-3)
  - [Deployed items don't appear in the configured groups](#portal-4)
  - ["Update content" doesn't pick up sharing changes in content.json](#portal-5)
  - [Web maps with a secured standalone service ask users for credentials](#portal-6)
  - [Creating a proxy item fails with "GIS_PROXY_USER is empty"](#portal-7)
  - [Deploying a Map Image Layer proxy item fails with "Unable to generate token"](#portal-8)
  - [A hosted feature service loses its relationship class when deployed](#portal-9)
  - [How do I migrate an item that references an Esri basemap VectorTileServer?](#portal-10)
  - [An Experience with a custom widget breaks after deployment](#portal-11)
  - [Can GaiaBuilder manage a VertiGIS report or Printing Engine templates?](#portal-12)
  - [How should a VertiGIS workflow read environment-specific settings?](#portal-13)
  - [Special characters break when a VertiGIS Server workflow is updated](#portal-14)
- [Other questions](#other)
  - [WMS layer pop-ups are empty in Map Viewer. Can GaiaBuilder fix this?](#other-1)


<a id="install"></a>
## Installation, upgrades and build server

<a id="install-2"></a>
### The pipeline fails with "The Product License has not been initialized". Why?

The build agent runs as a Windows user that has no ArcGIS Pro licence settings. With a Concurrent Use licence, copy the licence-manager registry settings from a working user to the agent user's SID; `wmic useraccount get name,sid` shows the SID. Alternatively, reinstall Pro silently with all-users licence settings. Named User licences cannot be used by a service account.

<a id="install-3"></a>
### After an Enterprise/Pro upgrade, publishing fails with "getaddrinfo failed" or requests go to www.arcgis.com. What now?

This is a known ArcGIS API for Python bug. Upgrade to GaiaBuilder 3.6.0 or later and set `alt_server_publish = true` for the environment in GaiaBuilder.ini ([GaiaBuilder.ini wiki](https://github.com/merkator-software/GaiaBuilder-manual/wiki/GaiaBuilder.ini)). If `GIS(url=...)` in the Pro Python window only works with `verify_cert=False`, there is also a certificate problem.

<a id="install-4"></a>
### After upgrading Portal and the Python modules, the pipeline fails with "maximum recursion depth exceeded".

The cause is SSL, from Esri BUG-000168825 in the ArcGIS API for Python. As a quick test, set `verifycert = false` in GaiaBuilder.ini. The lasting fix is to install an older version of the `requests` package on the build server.

<a id="install-5"></a>
### Publishing to ArcGIS Enterprise on Kubernetes fails.

This is Esri BUG-000174515 in ArcGIS API for Python 2.4.0; version 2.3.0 works. GaiaBuilder has its own workaround built in, so you don't need Esri's suggestion to downgrade.

<a id="install-6"></a>
### After moving GaiaBuilder to a new build server, pipeline.ps1 fails with "AuthorizationManager check failed".

The agent account on the new server is not allowed to read or run `GaiaBuilderServerTools\pipeline.ps1`. Fix the file and execution permissions for that account.

<a id="install-7"></a>
### After a Portal patch, some add-in tools show a red exclamation mark and fail.

Hover over the exclamation mark to read the error. Then open the GaiaBuilderEnvironmentRegistry item's Data tab in that Portal. If the environments don't load, the registry can't be read. In that case the relational ArcGIS Data Store had stopped validating, and restarting the Data Store service fixed it. A message about a missing PublishTools.ini is a misleading follow-on error.

<a id="install-8"></a>
### Python toolboxes sometimes fail to load with an empty error.

In 3.9.1 the workaround only covered tools whose result GaiaBuilder can check, such as Restore Content. Later releases also apply it to Import Service Configuration. Upgrade to the latest version from the GaiaBuilder group page.

<a id="install-9"></a>
### "Import Map From JSON" fails under a new Windows user because the database connection isn't created.

The user signed in to Portal in ArcGIS Pro needs administrator or publisher rights.

<a id="install-10"></a>
### Does GaiaBuilder support a highly available ArcGIS Enterprise setup?

Yes, as long as HA follows Esri's recommended architecture. GaiaBuilder sees one Portal behind the load balancer and uses the same REST APIs as the Portal web app. For timeouts, send the GaiaBuilder log plus Portal and Server logs at debug level.

<a id="install-11"></a>
### The option for multiple .mapx/.pagx files is missing in the configuration form.

Choose the template service type at the top of the form first. The option only appears under "Advanced" after that, and 3.14.1 already has it.

[Back to top](#top)

<a id="pipelines"></a>
## Pipelines and deployment

<a id="pipelines-1"></a>
### My Azure DevOps pipelines hang and never finish.

Check that the GaiaBuilder geoprocessing service (GaiaBuilderToolbox GPServer) is running on ArcGIS Server. It may not have started after a server restart. Start it in ArcGIS Server Manager and run the pipeline again.

<a id="pipelines-2"></a>
### The pipeline fails with an unclear error while updating services.

First check that you can still publish manually from ArcGIS Pro to that server. Then restart the System/PublishingTools service on ArcGIS Server.

<a id="pipelines-3"></a>
### The pipeline creates duplicate feature layers and runs twice as long.

Add `asyncserviceedit = true` to GaiaBuilder.ini on the build server.

<a id="pipelines-4"></a>
### I added a new environment and deployment fails with `KeyError: '<ENVIRONMENT>'`.

Adding the environment to GaiaBuilder.ini and the environment registry isn't enough. Every service and content JSON (`aprx.json`, `content.json`) also needs the environment under `servers`. Build Server 3.14.1 and later report this as "environment could not be found in the Service Definition File".

<a id="pipelines-5"></a>
### The pipeline fails with `'NoneType' object has no attribute 'upper'`.

Check for spaces in folder names in the repository. The PowerShell script cannot work out the target server from a path with spaces. Use underscores or hyphens instead.

<a id="pipelines-6"></a>
### How do I use MANUAL_BUILD_LIST?

It is an environment variable read by [pipeline.ps1](https://github.com/merkator-software/GaiaBuilder-manual/blob/master/Azure/pipeline.ps1), the PowerShell script that drives the build, to work out which JSON files from the Git repository it should process. Set it to a comma-separated list of paths to configuration files, relative to the Git repository root, for example `Folder\Name\Name.aprx.json`. Folders and Portal folders don't work. For web maps and other content, list the project's content JSON file.

<a id="pipelines-7"></a>
### Can I mix a wildcard with explicit paths in the release file list?

Not yet. The pipeline script accepts either `*` (everything) or a comma-separated list of files. Mixing the two is a planned feature.

<a id="pipelines-8"></a>
### Deploying content to ArcGIS Online from the pipeline fails.

The release must call the separate ArcGIS Online install (for example `D:/GaiaBuilderServerToolsAGOL/pipeline.ps1`). Its ini file needs the portal URL, a referer and the Online flag:

```
[AGOP]
portalurl = https://<org>.maps.arcgis.com/
referer = https://www.arcgis.com
ArcGISOnline = true
```

<a id="pipelines-9"></a>
### Can I develop on feature branches?

Yes. The branches that start a deploy are set by the triggers in the pipeline YAML, for example only `develop` and `main`.

<a id="pipelines-10"></a>
### After a release, web maps or apps show a mix of old and new settings.

In the case on record, the cause was one specific layer in the web map, not file size or the number of layers. Remove layers one at a time to isolate it. Clearing the item registry doesn't help.

<a id="pipelines-11"></a>
### The pipeline still calls arcpy after we moved to an ArcGIS API for Python-only setup.

Set `alt_server_publish = true` in that environment's section of GaiaBuilder.ini. GaiaBuilder then publishes through REST instead of `arcpy.UploadServiceDefinition_server`. Warnings about layer names containing "/" are harmless if the pop-up and symbology JSON files are in the repo.

<a id="pipelines-12"></a>
### Publishing fails with "ERROR 001369: Failed to rename service" and leaves duplicate portal items.

Something on the server had the service's config folder open, such as an Explorer window or RDP session, and locked it. Close it. Delete the duplicate portal items and the service in ArcGIS Server Manager, then run the pipeline again; the config in Git recreates the items. Afterwards run Update Service Configuration to bring Portal, the local repo and the remote back in sync.

<a id="pipelines-13"></a>
### Deleting a service with `"action": "deleteService"` fails.

If Portal can't delete the item (it also tries to delete the linked service), delete the Portal item by hand. Then remove the service from the old ArcGIS Server and run the step again. A `KeyError 'deleteResults'` after moving the item registry to Oracle was fixed with a patch for 3.14.1.

<a id="pipelines-14"></a>
### Polling GP jobs on a standalone ArcGIS Server gives token errors.

This is fixed in newer releases. When polling job status, GaiaBuilder now uses the normal GP token for non-admin URLs, and the log shows `Polling with gptoken`. Upgrade GaiaBuilder.

[Back to top](#top)

<a id="map-services"></a>
## Map services and aprx.json

<a id="map-services-1"></a>
### Since ArcGIS Enterprise 11.5 / Pro 3.5, publishing map services from existing configs fails.

Pro 3.5 and Enterprise 11.5 no longer accept `"tags"` as a JSON list. Change `"tags": ["a", "b"]` to `"tags": "a,b"`. Newer GaiaBuilder versions already save tags this way. Older configs may still use a list, and in the pipeline that shows up as `'list' object has no attribute '_validateParameters'` at `exportToSDDraft`. To fix a whole repository, walk all `.json` files and replace any list in `config['tags']` with `','.join(...)`. Write the files back as UTF-8 with `ensure_ascii=False`.

<a id="map-services-2"></a>
### Can GaiaBuilder keep advanced service properties such as javaHeapSize?

Yes, as framework properties. Set the property through the ArcGIS Server Admin REST interface, then run Update Service Configuration. The value appears under the framework properties in the JSON and is applied on deployment to the other environments.

<a id="map-services-3"></a>
### Can I set min/max instances or other settings per environment?

Yes. Almost every root property in `aprx.json` can be overridden inside a server environment block. GaiaBuilder uses the environment value first and otherwise falls back to the root. See the [Map.server.json example](https://github.com/merkator-software/GaiaBuilder-manual/blob/master/Configuration_examples/Publishing%20a%20map%20service/Example%20configuration/Map.server.json).

<a id="map-services-4"></a>
### How do I control or force a service's portal item ID?

It depends on the item-ID property in the service JSON:

- **Explicit ID (`targetitemid` set):** GaiaBuilder forces that ID.
- **Empty string:** GaiaBuilder uses an MD5 hash of the URL path, without protocol, domain or port.
- **Property absent:** GaiaBuilder keeps the item's existing ID. Portal assigns a random ID the first time the item is published, and the Item Registry keeps reusing that same ID on every later deploy.

Use `targetitemid` to set the target ID. `sourceitemid` is informational only by default. On physically separate DTAP environments it also forces the target ID, but only when the non-default `legacy_source_itemid = true` is set in GaiaBuilder.ini; this is a legacy fallback, not the default behaviour. Keys are case-sensitive, so `sourceitemid` must be all lowercase. Editing the GaiaBuilder Item Registry doesn't switch IDs.

<a id="map-services-5"></a>
### How do I deploy a referenced vector tile layer?

Publish the map service with the feature service extension and the related vector tile service. Then run Import Service Configuration on the map service. GaiaBuilder detects all three and stores and publishes them together. The "Publishing a Hosted Vector Tile Layer" example in the manual is for a standalone VTPK and needs a tiling scheme. Using it for a referenced layer gives "no TilingScheme found".

<a id="map-services-6"></a>
### Import Service Configuration fails with `'NoneType' object is not subscriptable` on `portalProperties`.

Check that the active portal in ArcGIS Pro is the intended one. Also check that the ArcGIS Server chosen in the tool is the server the service is published on. In the case on record, the service had been shared to the hosting server instead of the federated server.

<a id="map-services-7"></a>
### Referenced feature layers have the wrong layer ID or a missing REST endpoint.

A `.lyrx` loses the map setting "Allow assigning unique numeric IDs for sharing web layers". Load the `.lyrx` into an empty map, enable that setting and save it as a `.mapx` in the repository. Then point `aprx.json` at the `.mapx`, or run Import Service Configuration again.

<a id="map-services-8"></a>
### Republishing a Parcel Fabric or Utility Network service fails with "Topology layer is not supported on a non-federated ArcGIS Server".

This is Esri analyzer error [00351](https://pro.arcgis.com/en/pro-app/latest/help/sharing/analyzer-error-messages/00351-topology-layer-is-not-supported-on-nonfederated-server.htm). It applies to any web feature layer containing a topology, so it affects Parcel Fabric and Utility Network services alike. By default GaiaBuilder creates the service definition offline, which these datasets don't support. Add `"offline": "false"` to the service JSON and `credentialsonserver = true` to GaiaBuilder.ini — both settings make GaiaBuilder perform the mandatory sign-in to Portal for ArcGIS, and once that sign-in succeeds, `arcpy` can generate the service definition file.

<a id="map-services-9"></a>
### Symbols look broken after publishing with GaiaBuilder but are fine when published from Pro.

The symbology uses a font that isn't installed on the ArcGIS Server machine. Install the font on the server and restart; you don't need to republish.

<a id="map-services-10"></a>
### Pop-up changes don't show after overwriting a map image layer.

This is Esri BUG-000174383. It happens when the item owner was changed to another admin and the service is then overwritten. Overwrite the service with the account that owns the item in Portal.

<a id="map-services-11"></a>
### Are query layers supported?

Yes, without extra configuration; a connection warning can be ignored if ArcGIS Server can connect. Don't use `"documentType": "Mapx with DB rewrite"` when the `.mapx` contains a username and password. Regenerate `aprx.json` with the `mapxjson` document type.

<a id="map-services-12"></a>
### A Server Object Interceptor (SOI) policy uses portal group IDs that differ per environment.

The item registry can't remap these yet; it is on the roadmap. For now, copy the SOI configuration from the root `extensions` into an `extensions` property inside each environment, with that environment's group ID. The overrides appear in the log.

<a id="map-services-13"></a>
### Environment-specific URLs in Arcade pop-ups aren't rewritten.

Use `rewrite_inputs` in `aprx.json` and `rewrite_outputs` in the server/environment configuration (the `serverconfiguration` file, named `<name>.server.json` by default when created through the wizard), with matching keys. Every input is searched in the whole `.mapx` and replaced by its output, and the pipeline log shows the replacements. Recent versions also apply these rewrites to pop-ups stored in `<itemid>.data.json`. See [Mapservice JSON configuration](https://github.com/merkator-software/GaiaBuilder-manual/wiki/Mapservice-JSON-configuration).

[Back to top](#top)

<a id="gp"></a>
## Geoprocessing services and toolboxes

<a id="gp-1"></a>
### The pipeline doesn't pick up my latest Python code for a GP service.

ArcGIS Server caches the Python script. GaiaBuilder restarts its own GP service to clear that cache. If the GP service is in an error state, the restart can fail, so restart it by hand in ArcGIS Server Manager.

<a id="gp-2"></a>
### The same GP service gets a different item ID in each portal.

Add `"targetitemid": "<32-character hex id>"` to `gpservice.json` to keep a fixed item ID across portals. You can also add `"sourceitemid"` so the Item Registry column is filled. See [GP JSON configuration](https://github.com/merkator-software/GaiaBuilder-manual/wiki/GP-JSON-configuration).

<a id="gp-3"></a>
### How do I deploy a Python toolbox with the ArcGIS Pro project template?

Set `"include_toolbox": "TOOLBOXES"` in `aprx.json`. `package_type` defaults to `"PROJECT_TEMPLATE"` (a `.aptx`); set it to `"PROJECT_PACKAGE"` instead if you need a `.ppkx` package. Any `.py` modules the `.pyt` imports are packaged too, but only if they are committed to Git. See [Mapservice JSON configuration](https://github.com/merkator-software/GaiaBuilder-manual/wiki/Mapservice-JSON-configuration). Also check these:

- **`ERROR 002700 "CalculateValue (mb)" not available`:** a ModelBuilder model in a `.atbx` in the project. Remove it; GaiaBuilder on ArcGIS Server can't handle it.
- **"Create Zipfile" fails:** ArcGIS runs the toolbox code while packaging, and any raised error fails the job. Don't call `arcpy.mp.ArcGISProject("CURRENT")` at module level. Move it into each tool's `execute()`.

[Back to top](#top)

<a id="data-sources"></a>
## Data sources and rewrites

<a id="data-sources-1"></a>
### The deployed service points to the right table in the wrong database instance.

GaiaBuilder rebuilds the connection from the databases registered on ArcGIS Server. If the database user exists in several of them, a vague `databasehint` can match the wrong one; it is a case-insensitive substring match. Make the hint specific per environment, for example `"datasources": [{"databasehint": "DATABASE=gisprod;USER=gis_reader;"}]`.

<a id="data-sources-2"></a>
### A file geodatabase has a different path in TEST and PROD.

Add a datasource path rewrite to the service's `aprx.json`. GaiaBuilder changes the gdb path in the `.mapx` before importing it into Pro, so the APRX, connection files and GaiaBuilder.ini stay as they are.

<a id="data-sources-3"></a>
### Data on a mapped drive gives broken links after publishing.

The mapped drive (for example `L:`) only exists on your own machine. Use a UNC path in `workspaceConnectionString`, for example `DATABASE=\\server\share\data.gdb`. Better still, use UNC paths in your Pro projects from the start.

<a id="data-sources-4"></a>
### A Utility Network service fails with broken datasources because the DirtyAreas name differs per database.

Look up the correct `UN_<n>_DirtyAreas` name in the target database and replace it in the `mapx.json`. If the Utility Network itself is deployed through DevOps, dataset names match in every database and the problem largely goes away. A dataset-name rewrite for UN services is on the backlog.

<a id="data-sources-5"></a>
### The add-in can't read a configuration file that contains a database username.

Check whether the username is written in different cases across the JSON files, for example `GISDATA` and `gisdata`. Make them the same. A code fix for this has been released.

<a id="data-sources-6"></a>
### Deployed content still points to services in the wrong environment.

The input side of each rewrite in `content.json` must match what is actually in the source item's `<itemid>.data.json`. In the case on record, the inputs held production URLs while the source used test URLs.

<a id="data-sources-7"></a>
### References inside dashboards (embedded web maps or other dashboards) are not rewritten.

GaiaBuilder rewrites in four steps:

1. String rewrites from the item's `rewrites` keyword. These can be set globally in the environment registry.
2. Item IDs, Webmap IDs and URLs on known link keys, through the Item Registry.
3. String rewrites from the `itemIdRewrites` list, also resolved through the Item Registry.
4. The Portal base URL: the hostname and web adaptor path are rewritten from the source environment to the target environment.

For other references, list the referenced Portal items in the "Advanced" section of the add-in, and deploy the referenced content first. See [JSON rewrite](https://github.com/merkator-software/GaiaBuilder-manual/wiki/JSON-rewrite).

<a id="data-sources-8"></a>
### Our production database moves to a new server. What changes in GaiaBuilder?

With database authentication, update the registered data store in Portal or ArcGIS Server Manager with a new `.sde` file, validate and save, then restart the services. Services use the registered data stores, so the repositories don't change; do check your database hints and rewrites. With OS authentication, the database and instance are stored in every `.mapx`. Do a bulk search-and-replace, using a dummy `.mapx` made against the new database as the template.

<a id="data-sources-9"></a>
### A layer joined to a table publishes fine from Pro but has broken datasources through GaiaBuilder.

This is a bug in restoring joins when one table comes from a feature dataset. A patched 3.15.0 is available from support, and the official fix is in 3.15.1.

<a id="data-sources-10"></a>
### A service has broken datasources after deploying through GaiaBuilder. What should I check?

This is one of the most common issues, and it usually comes down to one of a few causes. Work through this checklist:

1. **Check the pipeline log for "Could not restore connection".** This means the username (and the `databasehint`, if configured) didn't match any connection registered on the ArcGIS Server. Verify that a connection string with that username (and `databasehint`) actually exists on the target server, and register a new database connection if it doesn't.
2. **Are the database drivers installed?** The server running the GaiaBuilder Geoprocessing service needs to be able to connect to the database you're targeting, which requires the right database drivers to be installed there.
3. **Does the firewall allow the connection?** Confirm the ArcGIS Server running the GaiaBuilder Geoprocessing service can actually reach the database over the network.
4. **Does the user have the right privileges, and does the data exist?** Check that the database user has access, and that the table, feature class or feature dataset is actually present in the database you're targeting. When using `rewrites` on an OSA connection string, verify that the rewritten connection string is a valid one.

See also: [the deployed service points to the right table in the wrong database instance](#data-sources-1), [a Utility Network DirtyAreas name differs per database](#data-sources-4), and [broken datasources from a joined layer](#data-sources-9) for more specific causes.

[Back to top](#top)

<a id="portal"></a>
## Portal content: web maps, apps, sharing and proxy items

<a id="portal-1"></a>
### I changed web map JSON in Git and deployed it. How do I get those changes back into my DEV portal?

Use **Restore Content** in the ArcGIS Pro add-in. It takes the Git repository as the source and overwrites the portal items in DEV.

<a id="portal-2"></a>
### Publishing an Experience Builder app creates a second item instead of overwriting the first.

This is by design: GaiaBuilder keeps a DEV input item and a separate TEST output item on the same portal. To overwrite instead, set `"overwrite_existing": true` in `content.json`. Also delete the existing old-to-new item ID row in the GaiaBuilderItemregistry. The portal folder must be set per environment.

<a id="portal-3"></a>
### I removed a group from the sharing config, but the item is still shared with it.

By default GaiaBuilder doesn't unshare, so sharing changes made by hand are kept. To force it, add `"unshare": "true"`:

```
"sharing": {"unshare": "true", "esriEveryone": "false", "groups": ["My group"], "organization": "false"}
```

The item is then unshared completely and shared again according to the config.

<a id="portal-4"></a>
### Deployed items don't appear in the configured groups.

The user the pipeline runs as must own the groups or be a member of them. If an admin pipeline user still can't share to groups owned by someone else, newer versions can add the pipeline user to the group as a manager.

<a id="portal-5"></a>
### "Update content" doesn't pick up sharing changes in content.json.

If `content.json` was created with groups set by hand, GaiaBuilder ignores group changes on the source item. Edit the `sharing` section directly. To go back to automatic behaviour, create a new `content.json` in the same location and compare old and new in VS Code before committing.

<a id="portal-6"></a>
### Web maps with a secured service on a standalone ArcGIS Server ask users for credentials.

Proxy the service through Portal. Create a service proxy item in Portal with stored credentials, then create a Content project with a **Service Proxy Item** from that item. See [Publishing a Service Proxy Item](https://github.com/merkator-software/GaiaBuilder-manual/tree/master/Configuration_examples).

<a id="portal-7"></a>
### Creating a proxy item fails with "GIS_PROXY_USER is empty".

Proxy credentials are never stored in Git or the JSON files. Set the environment variables `GIS_PROXY_USER` and `GIS_PROXY_PASSWORD` in the pipeline before InstallContent runs, for example from Azure Key Vault. Command-line parameters aren't supported for these. The proxy account can differ from the deployment account. See [InstallContentTool](https://github.com/merkator-software/GaiaBuilder-manual/wiki/InstallContentTool).

<a id="portal-8"></a>
### Deploying a Map Image Layer proxy item fails with "Unable to generate token with the credentials provided".

This was a bug with `overwrite_existing` on proxy items. It is fixed in Build Server 3.14.1, after which you no longer need to fill the item registry by hand.

<a id="portal-9"></a>
### A hosted feature service loses its relationship class when deployed.

Portal for ArcGIS can't add relationships through the REST API; ArcGIS Online can. You have two options:

- Publish it once through Service configuration as a "Hosted FeatureService" from a `.mapx` that points to an FGDB stored in the repo. Use a Content project for later schema updates.
- Publish it by hand to each environment and map the item IDs in the GaiaBuilder item registry.

<a id="portal-10"></a>
### How do I migrate an item that references an Esri basemap VectorTileServer?

Use a normal Content project with `content.json`; a custom vector tile style is captured too. If Field Maps offline areas need tile packages, store ArcGIS Online credentials on the item and use the proxy type.

<a id="portal-11"></a>
### An Experience with a custom widget (e.g. Street Smart) breaks after deployment.

Add the widget item to the GaiaBuilder item registry. Alternatively, deploy the widget configuration's portal item through GaiaBuilder too: GaiaBuilder then tries to keep its item ID the same across environments and ensures a record for it exists in the item registry.

<a id="portal-12"></a>
### Can GaiaBuilder manage a VertiGIS report or Printing Engine templates?

Printing Engine templates (`.pagx`) are supported since 2.14.0 / 3.9.0. A VertiGIS report is stored on VertiGIS Server, and the add-in's token has no rights there. Use the [VertiGIS Server pipeline example](https://github.com/merkator-software/GaiaBuilder-manual/blob/master/Configuration_examples/Vertigis%20Server/readme.md), which generates a VertiGIS token.

<a id="portal-13"></a>
### How should a VertiGIS workflow read environment-specific settings?

Don't read `web.config` from web-connected (client) workflows; it is a security risk. Use a server workflow that reads a dedicated config file on the web server, with the same path everywhere and different content per environment. GaiaBuilder can version and deploy server workflows directly: create a Content project with the **Vertigis Server items** option to manage server workflows, reports and legacy templates, alongside client workflows. See [Create New Content Project](Create-New-Content-Project).

<a id="portal-14"></a>
### Special characters break when a VertiGIS Server workflow is updated by the pipeline.

This was an encoding bug: `json.dump` in `serviceDefinitionClass.py` lacked `ensure_ascii=False`. It is fixed in later releases.

[Back to top](#top)

<a id="other"></a>
## Other questions

<a id="other-1"></a>
### WMS layer pop-ups are empty in Map Viewer. Can GaiaBuilder fix this?

No. WMS lacks the information Map Viewer needs, and classic HTML WMS pop-ups are a security risk. Use one of these instead, in order of preference: an Esri map service, an Esri feature service, OGC API Features, or WFS.

[Back to top](#top)
