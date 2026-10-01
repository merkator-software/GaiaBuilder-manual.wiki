Deploys a [Portal Configuration](Portal-Configuration) created with [Create New Portal Configuration](Create-New-Portal-Configuration) or [Modify Portal Configuration](Modify-Portal-Configuration) from your build pipeline.

Run the ConfigurePortalTool from the command line using Propy.bat from the ArcGIS Pro or ArcGIS Server installation directory or using a python env with ArcGIS API for Python installed:

`"C:\miniconda3\envs\gaiabuilder\python.exe" ConfigurePortal.py -f <configdefinition> -s <server> -a <import / configure>`

### Command line parameters
* -f Required, json file containing the configuration
* -s Required, server configuration to use from json and global ini file
* -a import will import the configuration from the input Portal into GIT
* -a configure will configure the Portal from GIT


### Environment variables
* USER : the Portal or ArcGIS Online  Build-in User username
* PASSWORD : the Portal or ArcGIS Online Build-in User password

