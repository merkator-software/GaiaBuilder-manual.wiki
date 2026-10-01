# GaiaBuilder Installation and Configuration
GaiaBuilder has two installation targets: the ArcGIS Pro Add-In, installed for every user who authors content, mapservices or Portal configurations, and the build agent, the machine where your build server runs the GaiaBuilder Python Toolbox to deploy them. See the [Requirements](Requirements-GaiaBuilder-ArcGIS-Pro-MapxJSON-Add-In) page for the prerequisites of both.

# ArcGIS Pro Add-In
## Installation
1. Download the GaiaBuilder Add-In for ArcGIS Pro
2. Double-click the GaiaBuilder .esriAddinX file to install the Add-In, confirm the installation when prompted

![images/InstallContentAddIn.png](images/InstallContentAddIn.png)

3. Open ArcGIS Pro and verify the GaiaBuilder tab is visible in the Ribbon

## Configuration
### Create the AGS connection files
An AGS connection file is required in some scenarios when publishing to an ArcGIS Server. Open ArcGIS Pro, go to the Catalog pane, choose New -> New ArcGIS Server and [generate a connection file](https://pro.arcgis.com/en/pro-app/latest/help/projects/connect-to-a-gis-server.htm) for every federated ArcGIS Server in your DTAP. Enter the URL of the federated ArcGIS Server and leave the username and password empty, unless your ArcGIS Server is a standalone machine secured with Web-tier authentication, in which case use the 6443 port and the PSA account credentials, saved to the connection file. Rename the generated files to remove any spaces from the file name, you'll need them again on the build agent.

### Add Environment
1. Select the ArcGIS Enterprise or ArcGIS Online Portal and Sign in to this Portal with Administative Privilege
2. Open the Geoprocessing Pane
3. Open the GaiaBuilder Content Publishing Toolbox

![images/ContentToolbox.png](images/ContentToolbox.png)

4. Open the Add Environment Tool
    - The Portal Url will be populated with the current Portal
    - The ArcGIS Server URL is optional, enter the public URL of a federated ArcGIS Server when using GaiaBuilder Map Publishing
    - The ArcGIS Server Admin URL is optional, enter the administrative URL of this federated ArcGIS Server when using GaiaBuilder Map Publishing
    - Select Publish offline to ArcGIS Server when the Arcpy environment used for Mapservice publishing has trouble logging in to Portal
    - The ArcGIS Server connection file this federated ArcGIS Server when using GaiaBuilder Map Publishing
    - The Environment name is the unique identifier for your environment, this name should not contain any space of special character
    - The Environment alias is will be displayed in ArcGIS Pro, this can contain spaces
    - Enter the default rewrites. For more information see rewrites
    - Enter a number to sort the Environments on. 

![images/AddEnvironmentTool.png](images/AddEnvironmentTool.png)

5. Click Run to Configure the Environment
6. Repeat step 4 and 5 for each (upstream) ArcGIS Enterprise Environment

When your Environments are separate installations on different servers rather than a [Virtual DTAP](Deploy-Patterns), see below for how to replicate this registry to every Portal.

#### Replicating the environment registry across a DTAP with separate Portals
Each GaiaBuilder Environment registry is specific to the Portal it's stored on, so when your DTAP consists of separate physical ArcGIS Enterprise installations rather than a [Virtual DTAP](Deploy-Patterns), every Portal needs to know about every environment, not only its own. Instead of filling in the Add Environment form by hand on every Portal, reuse the Geoprocessing History:
1. With your Development Portal as the active, signed in Portal, run Add Environment once for every environment in your DTAP as described above
2. Switch the active Portal in ArcGIS Pro to Test and sign in
3. Open the Geoprocessing History, double-click the oldest Add Environment run, this reopens the tool with all its parameters filled in, and click Run again
4. Repeat step 3 for the other historic runs you made from Development, so Test ends up with the same set of environments
5. Repeat steps 2-4 for Acceptance and Production, each time only replaying the historic runs that haven't been applied to that Portal yet

When you edit an environment later, rerunning Add Environment with the same Environment Name overwrites the existing configuration for that environment, repeat the replication above on every Portal to keep them in sync. Be careful when editing the registry directly as a Hosted Table instead.

### Add Database Rewrites to the Environment registry
Optional, only needed when Microsoft SQL Server is used as Enterprise Geodatabase with Operating System Authentication. Default search and replace rewrites for the workspace connection strings (source server and database, mapped to the server and database of every environment) can be stored in the Environment registry, so they're applied automatically when importing a Mapservice. See [Add Database Rewrites to Environment Registry](Add-database-rewrites) for the full walkthrough.

### Add Database Hint Options to the Environment registry
Optional, only needed when your ArcGIS Server has more than one database connection registered with the same username, for example on a Virtual DTAP. GaiaBuilder reduces a workspace connection string to just the username when saving a map to the repository, and restores the full connection string from ArcGIS Server's database connections when publishing. A hint, a text unique to one database connection, helps GaiaBuilder pick the right one when more than one matches the username. See [Add Database Options to Environment Registry](Add-database-options-env) for the full walkthrough.

### ArcGIS Enterprise or ArcGIS Online
1. Open a browser, navigate to the ArcGIS Enterprise or ArcGIS Online Portal and Sign in with the same Administrative account
2. Go to Content, you will find the GaiaBuilder Environmentregistry as a hosted table
3. Go to the Item Details and click the Data tab. The environment registered before can be found here. When necessary, the environment settings can be modified here. Make sure to enter valid JSON in the json field and do not alter any of the JSON keywords

![images/EnvironmentRegistry.png](images/EnvironmentRegistry.png)

4. Go to Groups in your Portal, a new GaiaBuilder Users group can be found there. Open the new group
5. The groups gives access to read the Environment registry and allows edits on the Item registry. Invite all users to this group which will use GaiaBuilder to deploy content to your ArcGIS Enterprise, including the user account the build agent signs in with

# Build Agent
The build agent runs the GaiaBuilder Python Toolbox from your build server to deploy content, mapservices and Portal configurations. See the [Requirements](Requirements-GaiaBuilder-ArcGIS-Pro-MapxJSON-Add-In) page for its prerequisites: GIT, Python, the ArcGIS API for Python, and the optional openpyxl and 7-Zip packages.

## Install a self-hosted agent or runner
A build agent needs a self-hosted agent or runner installed on it so your build platform can dispatch jobs to it. This part is generic infrastructure for your CI/CD platform, not specific to GaiaBuilder, refer to your platform's own documentation:
* Azure DevOps / TFS: [Self-hosted Windows agents](https://learn.microsoft.com/en-us/azure/devops/pipelines/agents/v2-windows)
* GitHub: [Self-hosted runners](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners)
* GitLab: [Install GitLab Runner](https://docs.gitlab.com/runner/install/)
* Jenkins: [Distributed builds / agents](https://www.jenkins.io/doc/book/using/using-agents/)

See [Build Server Setup: Jenkins](Installation-and-configuration-jenkins) or [Build Server Setup: Azure DevOps / TFS](Installation-and-configuration-azure-devops) for GaiaBuilder-specific setup once the agent is installed, including deploying the GaiaBuilder Python Toolbox and configuring [GaiaBuilder.ini](GaiaBuilder.ini).

## GaiaBuilder Python Toolbox
The custom Python code the build agent uses to deploy content, mapservices and Portal configurations isn't downloaded separately, it's generated from the ArcGIS Pro Add-In:
1. Open ArcGIS Pro, go to the Geoprocessing Toolboxes and open the GaiaBuilder Map Publishing Toolbox
2. Open the Admin folder and run Save Buildserver Tools
3. Enter a directory where the build server tools will be saved, this can be a local folder or a network share, and click Run. This saves a zip file named GaiaBuilderServerTools.zip
4. Copy the zip to the build agent and unzip it to a local directory
5. Create a subdirectory named `Connections` in this directory, and copy the [AGS connection files](#create-the-ags-connection-files) you created earlier into it
6. Make a copy of GaiaBuilder.ini.template, rename the copy to GaiaBuilder.ini

### Configuring GaiaBuilder.ini
GaiaBuilder.ini maps every environment keyword onto the Portal and ArcGIS Server it corresponds to. The `arcgissections` property lists all environment keywords, in upper case, separated by commas, and each keyword must also exist as its own section:
```ini
[CONFIGSECTIONS]
arcgissections = DEV,TST,ACC,PRD

[DEV]
tokenurl = https://development.machine.local/portal/sharing/generateToken
referer = https://development.machine.local/arcgis/admin
portalurl = https://development.machine.local/portal/
serverurl = https://development.machine.local:6443/arcgis/
federated = true
offline = true
publicurl = https://development.machine.local/arcgis/
agsconnectionfile = development.machine.local.ags
usegeoprocessingservice = true
verifycert = false
jobdir = C:\arcgisserver\directories\arcgisjobs
outputdir = C:\arcgisserver\directories\arcgisoutput
```
Repeat the `[DEV]` section for every environment keyword from `arcgissections`, pointing `agsconnectionfile` at the connection file you copied into `Connections` for that environment. These environment keywords must match the Environment Name configured with [Add Environment](#add-environment) above. See the [GaiaBuilder.ini Reference](GaiaBuilder.ini) for every available property.

### Version control the toolbox and configuration
Instead of copying and unzipping the GaiaBuilderServerTools.zip file on the build agent by hand every time GaiaBuilder is updated, treat the unzipped folder, including GaiaBuilder.ini, the same way as any other deploy configuration: commit it to a Git repository and add a pipeline step that syncs the repository to the installation directory of GaiaBuilder on the build agent before your deploy jobs run. Keep credentials out of GaiaBuilder.ini and out of the repository, use environment variables or your pipeline's secret store for those instead.

This gives the toolbox and its configuration the same benefits as your other deploy configurations: a history of what changed and why, a change that can be reviewed before it reaches the build agent, and an agent that can be rebuilt from the repository instead of by manually handling a zip file. See [Updating GaiaBuilder](Updating-GaiaBuilder) for when to refresh the tools in this repository.

## Python and the ArcGIS API for Python
The GaiaBuilder Python Toolbox requires the ArcGIS API for Python. Install it with Conda:
* Download and install [Conda](https://www.anaconda.com/) on the build agent
* Open the Conda command line and create a dedicated environment: `conda create -n "gaiabuilder" python=3.9.0`, pick a Python version supported by the latest [ArcGIS API for Python build](https://anaconda.org/Esri/arcgis/files)
* Activate the environment: `conda activate gaiabuilder`
* Install the ArcGIS API for Python: `conda install -c esri arcgis`
* Note the path to the python executable in this environment, your build pipeline will need it

When the build agent is in a disconnected environment or has limited internet access, installing ArcGIS Pro is an alternative: it ships with its own Conda and ArcGIS API for Python installation. You don't need to start or license ArcGIS Pro to use this, installing it is enough, unless you also run other scripts that need Arcpy, which does require a license.

## GaiaBuilder Geoprocessing Service
Optional. The GaiaBuilder Geoprocessing Service moves the Arcpy parts of publishing a service to ArcGIS Server instead of the build agent. This can save you an ArcGIS Pro license on the build agent, and no additional firewall rules need to be defined since ArcGIS Server already has access to the database. Enable it per environment by setting `usegeoprocessingservice = true` in that environment's section of GaiaBuilder.ini.

The ArcGIS Pro you publish the service from and the ArcGIS Server you publish it to must be on the same runtime version.

1. Open ArcGIS Pro, make an environment's Portal the active Portal and sign in
2. Go to Geoprocessing -> Toolboxes -> GaiaBuilder Map Publishing and open Publish GaiaBuilder Geoprocessing Service to Federated Server, from the Admin folder

![images/PublishServertoolbox.png](images/PublishServertoolbox.png)

3. Fill in the parameters:
    - Server folder: the ArcGIS Server folder the GaiaBuilder Service will be published to, default is GaiaBuilder
    - Server URL: the Url of the ArcGIS Server the service must be published to
    - ArcGIS Server connection file: required when the server is federated but doesn't have the hosting role, use the AGS connection file for this server

![images/PublishServertoolbox2.png](images/PublishServertoolbox2.png)

4. Click Run
5. Switch the active Portal in ArcGIS Pro to the next environment and sign in, update the Server URL and AGS connection file to match that environment's ArcGIS Server, and click Run again
6. Repeat step 5 for every other environment in your DTAP that should use the Geoprocessing Service
