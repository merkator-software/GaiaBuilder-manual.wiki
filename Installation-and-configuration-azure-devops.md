# Components overview
* Windows Server 2012R2 or higher
* ArcGIS Server 10.5 or higher
* Azure devops agent

# Prerequisites
* ArcGIS Server 10.5 or higher is installed and configured on the Windows Server. The ArcGIS Server Site can be standalone or federated with ArcGIS Server. 
* Azure Devops Subscription or Team Foundation Server

# Installation
## Azure devops agent
Install and configure the Devops agent as a Windows Service. More details on this task can be found in the [Microsoft Documentation](https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/v2-windows?view=azure-devops)

# Configuration
## GaiaBuilder
Unzip the GaiaBuilder Python Toolboxes to the local harddrive (C:\GaiaBuilder)

Open GaiaBuilder.ini.template and [configure the ini file](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/GaiaBuilder.ini) . Save the file as GaiaBuilder.ini

