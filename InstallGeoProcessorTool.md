 Run the InstallGeoProcessorTool from the command line using Propy.bat from the ArcGIS Pro or ArcGIS Server installation directory:

`"C:\miniconda3\envs\gaiabuilder\python.exe" InstallGeoProcessor_lite.py -f <serviceDefinition> -s <server> -c true/false -h true/false -d  true/false -i true/false -a true/false -r true/false -t true/false -z true/false -j <BuildNumber> -g <Revision>`

### Command line parameters
The following parameters are used as input to the script:
* -f / serviceDefinition= Required, json file containing the Geoprocessing Service configuration
* -s / server= Required, server configuration to use from json and global ini file
* -u / user= Optional, Portal build in username with publisher rights
* -p / password= Optional, Portal build in user password
* -c / createSDFile= Optional default true, true/false, should a .SD service definition file be created
* -h / stopService= Optional default true, true/false, should the service be stopped
* -d / deleteService= Optional default false, true/false, should the service be deleted. Deleting the service might also remove the relatedItems from ArcGIS Enterprise; however, if delete protection is enabled on the Portal items (configured in the JSON with `"protected": "true"`), the items are kept, including their view count.
* -i / installService= Optional default true, true/false, should the .SD service definition be published to the server, requires -c option or existing .SD file in the PUB directory
* -a / configureService= Optional default true, true/false, should mapservice be configured with the settings from the json file
* -z / startService= Optional default true, true/false, should the service be started
* -j / buildnumber= Optional default empty, the build number from the buildserver
* -g / revision= Optional default empty, the git revision number if a git repository is used

### Environment variables
* USER : the Portal Build-in User username
* PASSWORD : the Portal Build-in User password
* API_KEY : API Key on ArcGIS Enterprise 11.5 or ArcGIS Online. This is an alternative to user/password sign in and no build-in user credentials have to be used

