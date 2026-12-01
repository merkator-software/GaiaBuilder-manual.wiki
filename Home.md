# GaiaBuilder
GaiaBuilder automates deploying ArcGIS Enterprise and ArcGIS Online content, mapservices and Portal/organization configuration across a Development, Test, Acceptance and Production (DTAP) street, instead of doing it by hand on every environment. The configuration GaiaBuilder generates is stored in JSON files you commit to Git and deploy with a build pipeline (Jenkins, Azure DevOps or TFS).

Doing this through Git and a pipeline instead of manual configuration gives you:
* **Consistency**: every environment gets exactly the same configuration, there's no risk of forgetting a step that was done on one environment but not another
* **Traceability**: Git records who changed what, when and why
* **Review before deploy**: changes can be reviewed, for example in a pull request, before they reach Acceptance or Production
* **Faster, parallel publishing**: let the build server publish multiple mapservices or content items in parallel while you work on something else
* **Disaster recovery**: environments can be rebuilt from Git instead of reconstructing configuration from memory
* **Rollback**: a change that causes problems can be reverted with Git like any other code change

## What's included
GaiaBuilder is a single Add-In for ArcGIS Pro, combined with a Python Toolbox for build automation:
* Download JSON Content from ArcGIS Enterprise or ArcGIS Online, then rewrite, update and publish it
* Export maps to JSON and import maps from JSON, with secure credential management
* Version Portal and ArcGIS Online configuration (Groups, Organizational Settings) and deploy it with your pipeline
* A Python Toolbox for Build Automation: publish mapservices and featureservices with an Enterprise Geodatabase, register layers and services, deploy geoprocessing services, push content to your DTAP environments, and apply Portal configurations

## Getting started
1. Check the [Requirements](Requirements-GaiaBuilder-ArcGIS-Pro-MapxJSON-Add-In) and install the Add-In, see [Installation and configuration](Content-AddIn-installation-and-configuration)
2. Read [Deploy Patterns (DTAP)](Deploy-Patterns) to pick a DTAP layout, then register every stage with [Add Environment](Add-Environment)
3. Set up your build server so deployments run from your pipeline: [Jenkins](Installation-and-configuration-jenkins) or [Azure DevOps / TFS](Installation-and-configuration-azure-devops)
4. Pick a starting point for your first deployment:
    * Content such as Webmaps, Webapps and Dashboards: [Create New Content Project](Create-New-Content-Project)
    * Mapservices: [Import Mapservice Wizard](Import-Mapservice-Wizard)
    * Image services: [Import Imageservice Wizard](Import-Imageservice-Wizard)
    * Hosted feature services: [Import Hosted Featureservice Wizard](Import-Hosted-Featureservice-Wizard)
    * Portal or ArcGIS Online administrative settings: [Portal Configuration](Portal-Configuration)

As your DTAP grows, [Presets](Presets) let you group environments together so users don't have to pick each one by hand, and [Database Hint Options](Add-database-options-env) help GaiaBuilder tell apart multiple Enterprise Geodatabases that use the same username.

See [Updating GaiaBuilder](Updating-GaiaBuilder) when a new version is released.

Running into an issue? Check the [FAQ](GaiaBuilder-FAQ) for common errors and their fixes.

## Content Publishing
Deploy Webmaps, Webapps, Dashboards and other Portal items.
* [Create New Content Project](Create-New-Content-Project), [Modify Content Project](Modify-Content-Project), [Update Content](Update-Content-Project), [Upload Content](Upload-Content-Project), [Restore Content](Restore-Content-Project), [Copy Content](Copy-Content)
* [Bulk Publishing and Translating](Bulk-Publishing-and-Translating), [Remove Item From Item Registry](Remove-item-from-item-registry)
* The deploy configuration is stored in JSON, see the [Content JSON Configuration Reference](content-JSON-configuration)
* Content published by GaiaBuilder can also be removed again, automatically cleaning up the GaiaBuilder Item Registry, see [Deleting Content and Services](Deleting-Content-and-Services)

## Portal Configuration
Version Groups and Organizational Settings of Portal or ArcGIS Online in Git. See [Portal Configuration](Portal-Configuration) for why this is worth doing and how it fits together.
* [Create New Portal Configuration](Create-New-Portal-Configuration), [Modify Portal Configuration](Modify-Portal-Configuration), [Update Portal Configuration](Update-Portal-Configuration)
* Deploy with [ConfigurePortalTool](ConfigurePortalTool), see the [PortalConfig JSON Configuration Reference](PortalConfig-JSON-configuration)

## Service Publishing
Export maps to JSON and deploy mapservices, featureservices and geoprocessing services.
* [Import Mapservice Wizard](Import-Mapservice-Wizard), a streamlined way to export the active map and configure the matching mapservice in a single flow
* [Import Imageservice Wizard](Import-Imageservice-Wizard), a streamlined way to configure an existing image service in a single flow
* [Import Hosted Featureservice Wizard](Import-Hosted-Featureservice-Wizard), a streamlined way to export the active map and configure the matching hosted feature service in a single flow
* [Export To JSON](Export-To-JSON), [Import Map From JSON](Import-From-JSON), [Export Mapx](Export-Mapx), [Import Mapx](Import-Mapx)
* [Create Mapservice JSON](Create-Mapservice-JSON), [Import Mapservice to JSON](Import-Mapservice-to-JSON), [Add Database Configuration to JSON](Add-Database-Configuration), [Add Security Configuration to JSON](Add-Security-Configuration), [Add Database Hints to JSON](Add-database-hint)
* Reference: [Mapservice JSON](Mapservice-JSON-configuration), [Sceneservice JSON](Sceneservice-JSON-configuration), [GP JSON](GP-JSON-configuration)
* Services published by GaiaBuilder can also be removed again, automatically cleaning up the GaiaBuilder Item Registry, see [Deleting Content and Services](Deleting-Content-and-Services)

## Environments and Build Automation
* [Add Environment](Add-Environment), [Delete Environment](Delete-Environment), [Presets](Presets), [Add Database Hints to Environment Registry](Add-database-hint-env), [Add Database Options to Environment Registry](Add-database-options-env), [Add Database Rewrites to Environment Registry](Add-database-rewrites)
* Command-line build tools: [InstallContentTool](InstallContentTool), [InstallMapserviceTool](InstallMapserviceTool), [InstallGeoProcessorTool](InstallGeoProcessorTool)
* Global configuration reference: [GaiaBuilder.ini](GaiaBuilder.ini), [GaiaBuilder Add-In Settings](GaiaBuilder-Settings)
