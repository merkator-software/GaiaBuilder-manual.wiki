This page describes the regular process for updating an existing GaiaBuilder installation: the ArcGIS Pro Add-In, the build agent, and the GaiaBuilder Geoprocessing Service.

If you're upgrading from GaiaBuilder 3.13.1 or lower to 3.14.0 or higher, follow [Upgrading from 3.13.1 to 3.14.0](Upgrading-from-3.13.1-to-3.14.0) first, since the Content and Advanced Add-ins were merged into a single package at that version.

## ArcGIS Pro Add-In
This update needs to be performed by every user.

Download the latest release of the GaiaBuilder ArcGIS Pro Add-In and save it to a central location. Each user installs the new version by double-clicking the Add-In file, this overwrites the existing installation. See [Installation and configuration](Content-AddIn-installation-and-configuration) for the install steps.

## Build Agent
This update only needs to be performed once per build agent, and the ArcGIS Pro Add-In must be updated first.

1. Create a backup of the installation directory of GaiaBuilder on the build agent
2. Open ArcGIS Pro, go to the GaiaBuilder Map Publishing Toolbox, open Admin and run Save Buildserver Tools, select a location on disk for the zip and click Run
3. Copy the zip to the build agent and unzip it to the installation directory of GaiaBuilder, overwriting any existing files. `GaiaBuilder.ini` is not part of this zip and remains untouched

See [Build Server Setup: Jenkins](Installation-and-configuration-jenkins) or [Build Server Setup: Azure DevOps / TFS](Installation-and-configuration-azure-devops) for more on the build agent installation directory and `GaiaBuilder.ini`.

When the GaiaBuilder Python Toolbox and `GaiaBuilder.ini` are [version controlled](Content-AddIn-installation-and-configuration) instead of being copied to the build agent by hand, unzip the new GaiaBuilderServerTools.zip into your repository, commit it and let your pipeline sync the change to the build agent the same way it does for every other update.

## GaiaBuilder Geoprocessing Service
When you use the GaiaBuilder Geoprocessing Service, update it for every ArcGIS Server in your DTAP that hosts one. The ArcGIS Pro Add-In must be updated first.

The ArcGIS Pro you publish the service from and the ArcGIS Server you publish it to must be on the same runtime version.

1. Open ArcGIS Pro, make the environment's Portal the active Portal and sign in
2. Open Publish GaiaBuilder Geoprocessing Service to Federated Server, from the Admin folder of the GaiaBuilder Map Publishing Toolbox
3. Fill in the Server folder, Server URL and ArcGIS Server connection file for this environment, and check Update existing GaiaBuilder Geoprocessing Service
4. Click Run
5. Repeat for every other environment in your DTAP, switching the active Portal and updating the Server URL and connection file each time
