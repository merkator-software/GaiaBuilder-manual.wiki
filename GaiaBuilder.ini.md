# GaiaBuilder.ini
GaiaBuilder.ini contains the global configuration of your DTAP environment. In this file, the DTAP environments are mapped onto the physical ArcGIS Server and ArcGIS Enterprise servers. This file is used as input to the Python Toolboxes for build automation. A separate configuration for end-users working with the  ArcGIS Pro Add-In should be [configured as a Hosted Service in your Portal](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Content-AddIn-installation-and-configuration). These configuration should be kept the same

The file contains a FOLDER Section, LOGGING Section, CONFIGSECTIONS Section and one or more DTAP Environments
## FOLDER
Configuration of the work directories for GaiaBuilder. The directories are create as a subdirectory on the workdirectory.
- pubfolder: Contains service definition drafs, service definition files, ArcGIS Pro project files and rewritten ArcGIS Enterprise Content. 
- logfolder: Contains the logfiles

## LOGGING
- logging : True / False , enable or disable logging
- loglevel : 10 - 50 (DEBUG = 10, INFO = 20, WARNING  = 30, ERROR = 40, CRITICAL = 50). Loglevel of GaiaBuilder. Info is advised
- displaydebugmessages : True / False , Shows the debug messages on the console, but does not write them to the log file

## CONFIGSECTIONS
- arcgissections : Comma separated list of all DTAP Environments. Each key should be present as a config section. Rename the TEMPLATE section to your first environment, e.g.: DEV (Development)

## ARCGISSECTIONS
The first ArcGIS Section is \[TEMPLATE\]. Copy the \[TEMPLATE\] section to \[DEV\] and configure the development environment
- tokenurl: For a Federated ArcGIS Enterprise Environment: the URL token endpoint of your Portal Server, For a Standalone ArcGIS Server: the URL token endpoint of your ArcGIS Server. When the webadapter blocks administrative access or when the webadapter is secured with Web-tier authentication, then this should be on port 6443
- referer: the admin endpoint of your ArcGIS Server. When the webadapter blocks administrative access or when the webadapter is secured with Web-tier authentication, then this should be on port 6443
- portalurl: the hostname and webadaptor with trailing slash to your Portal
- serverurl: the hostname and webadaptor with trailing slash to your ArcGIS Server. When the webadapter blocks administrative access or when the webadapter is secured with Web-tier authentication, then this should be on port 6443
- federated: true / false , choose true when the ArcGIS Server is Federated with Portal for ArcGIS. Choose false if your ArcGIS Server is a standalone server
- offline: true / false ,  choose true when your Portal Webadapter is secured with Web-tier authentication and the Python Toolbox has trouble authenticating on Portal
- publicurl: the hostname and webadaptor with trailing slash to your ArcGIS Server.
- agsconnectionfile: the ArcGIS Server connection file (.ags) to this server. Create this file with ArcGIS Pro and save it to the connections subdirectory of the GaiaBuilder toolbox
- usegeoprocessingservice: true / false , choose true when using the GaiaBuilderToolbox Geoprocessing service on ArcGIS Server. The GaiaBuilderToolbox Geoprocessing must be deployed from ArcGIS Pro
- jobdir: the jobs directory a geoprocessing service deployed to this ArcGIS Server should use by default
- outputdir: the output directory a geoprocessing service deployed to this ArcGIS Server should use by default