 Run the InstallContentTool from the command line using Propy.bat from the ArcGIS Pro or ArcGIS Server installation directory:

`"C:\miniconda3\envs\gaiabuilder\python.exe" InstallContent_lite.py -f <serviceDefinition> -s <server>`

### Command line parameters
The following parameters are used as input to the script:
* -f / serviceDefinition= Required, json file containing the Mapservice configuration
* -s / server= Required, server configuration to use from json and global ini file
* -u / user= Optional, Portal build in username with publisher rights. Use the USER Environment variable to pass the username from the build server to GaiaBuilder more secure
* -p / password= Optional, Portal build in user password.  Use the PASSWORD Environment variable to pass the username from the build server to GaiaBuilder more secure

### Environment variables
* USER : the Portal or ArcGIS Online  Build-in User username
* PASSWORD : the Portal or ArcGIS Online Build-in User password
* API_KEY : API Key on ArcGIS Enterprise 11.5 or ArcGIS Online. This is an alternative to user/password sign in and no build-in user credentials have to be used
* GIS_PROXY_USER : Required when deploying a Service Proxy Item (`"action": "deployProxy"` in [content JSON configuration](content-JSON-configuration)), the username for the external service the proxy item stores credentials for. This account is independent of USER/PASSWORD above, which sign in to Portal itself
* GIS_PROXY_PASSWORD : the password for GIS_PROXY_USER. Proxy credentials must be passed through these environment variables; they are never stored in Git or in the JSON configuration files

