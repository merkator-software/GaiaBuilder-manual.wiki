# Introduction
GaiaBuilder is available as GaiaBuilder Content and GaiaBuilder Advanced.

## GaiaBuilder Content
What's included in GaiaBuilder Content:
* GaiaBuilder Content Add-In for ArcGIS Pro
    1. Download JSON Content from ArcGIS Enterprise
    2. Rewrite, update and publish JSON Content to ArcGIS Enterprise

### Installation and configuration
See [Content Add-In Installation and configuration](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Content-AddIn-installation-and-configuration) for instructions on installing and configuring the ArcGIS Pro GaiaBuilder Content Add-In

### Using the GaiaBuilder Content Add-In
* [Requirements](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Requirements-GaiaBuilder-ArcGIS-Pro-Content-Add-In)
* [Create New Content Project](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Create-New-Content-Project)
* [Modify Content Project](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Modify-Content-Project)
* [Update Content](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Update-Content-Project)
* [Upload Content](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Upload-Content-Project)
* [Restore Content](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Restore-Content-Project)
* [Copy Content](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Copy-Content)

### JSON project file
The Content deploy configuration is stored in a JSON file. The structure of this file can be found [here](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Content-JSON-configuration).

### ArcGIS Pro Python Toolbox
* [Add Environment](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Add-environment)
* [Delete Environment](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Delete-environment)
* [Remove Item From ItemRegistry](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Remove-item-from-item-registry)
* Publish Content. Do not use this tool from the Toolbox, use the [Upload Content](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Upload-Content-Project) function from the Add-In instead

## GaiaBuilder Advanced
What's included in GaiaBuilder Advanced:
* GaiaBuilder Content Add-In for ArcGIS Pro
    1. Download JSON Content from ArcGIS Enterprise
    2. Rewrite, update and publish JSON Content to ArcGIS Enterprise
* GaiaBuilder Map to JSON Add-in for ArcGIS Pro
    1. Export maps to JSON
    2. Import maps from JSON
    3. Secure credential management with ArcGIS Enterprise
* GaiaBuilder Python Toolbox for Build Automation
    1. Rewrite, update and publish JSON Content to ArcGIS Enterprise
    2. Deploy mapservices and featureservices with Enterprise Geodatabase
    3. Register layers and services to ArcGIS Enterprise
    4. Deploy geoprocessing services to ArcGIS Enterprise

### Installation and configuration
See [Map to JSON Add-In and configuration](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Map-to-JSON-AddIn-installation-and-configuration) for instructions on installing the ArcGIS Pro GaiaBuilder Map to JSON Add-In

See [Deploy Patterns](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Deploy-Patterns) for the different deploy patterns for GaiaBuilder Build server configurations

See [Build Server Installation and configuration](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Installation-and-configuration-jenkins) for instructions on installing and configuring GaiaBuilder on your build server

See [Azure Devops or TFS Installation and configuration](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Installation-and-configuration-azure-devops) 
for instructions on configuring GaiaBuilder with Azure Devops or Team Foundation Server

The tools use global configuration file GaiaBuilder.ini to describe the server configurations which the tools use GaiaBuilder.ini. The structure of this file can be found [here](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/GaiaBuilder.ini)

### Using the GaiaBuilder Map to JSON Add-In
* [Requirements](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Requirements-GaiaBuilder-ArcGIS-Pro-MapxJSON-Add-In)
* [Import Mapservice Wizard](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Import-Mapservice-Wizard), a streamlined way to export the active map and configure the matching mapservice in a single flow
* [Export To JSON](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Export-To-JSON)
* [Import From JSON](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Import-From-JSON)

### Using Portal Configuration
[Portal Configuration](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Portal-Configuration) lets you version the administrative configuration of Portal or ArcGIS Online, such as Groups and Organizational Settings, in Git and deploy it with your build pipeline instead of configuring every DTAP environment by hand.
* [Create New Portal Configuration](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Create-New-Portal-Configuration)
* [Modify Portal Configuration](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Modify-Portal-Configuration)
* [Update Portal Configuration](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Update-Portal-Configuration)

### Service Configuration
The Mapservice configuration is stored in a JSON file. The structure of this file can be found [here](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Mapservice-JSON-configuration).
The Geoprocessing Service configuration  can be found [here](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/GP-JSON-configuration).

### ArcGIS Pro Python Toolbox
The GaiaBuilder python toolbox consist of several tools for authoring the deploy configurations:
* [Create Mapservice JSON](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Create-Mapservice-JSON)
* [Import Mapservice to JSON From Current Portal](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Import-Mapservice-to-JSON)
* [Add Database Configuration to JSON](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Add-Database-Configuration)
* [Add Security Configuration to JSON](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Add-Security-Configuration)
* [Add Database Hints to GaiaBuilder Environment Registry](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Add-database-hint-env.md)
* [Add Database Hints to JSON](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Add-database-hint.md)


### Removing Content and Services
GaiaBuilder can remove content and services which have been published by GaiaBuilder earlier. The GaiaBuilder delete functions automates the delete process and will also remove references to these items from the GaiaBuilder Item Registry.
[More information on removing content](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Deleting-Content-and-Services)
