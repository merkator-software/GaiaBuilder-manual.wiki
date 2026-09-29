This tools adds database hints to a *.aprx.json Mapservice configuration file. Use this tool when your ArcGIS Enterprise is configured with multiple Enterprise Geodatabases, where the same users are used and GaiaBuilder Build Server Scripts need additional instructions on how the workspaceconnectionstrings must be restored. 

This tool can only be run after you've run  [Add Environment Tool](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Add-Environment) from GaiaBuilder Content Publishing Toolbox 

1. Select the ArcGIS Enterprise or ArcGIS Online Portal and Sign in to this Portal with Administative Privilege
2. Open the Geoprocessing Pane
3. Open the GaiaBuilder Map Publishing Toolbox

![images/PublishServertoolbox.png](images/PublishServertoolbox.png)

4. Open the Add Database Hint to JSON tool
    - Select the *.aprx.json or the *.server.json configuration file where your would like to add the database hints to the environments. The selected file must contain a "servers" property that contains the environments
    - Select an existing environment from the dropdown
    - Enter (part of) the database name or connectionstring in the hint field (this text should be unique for each databaseconnectionstring registered to your ArcGIS Enterprise)
    - Repeat these steps for each environment configuration in the JSON 

![images/Add-databasehint-json.png](images/Add-databasehint-json.png)

5. Click Run to Add the hints to the JSON configuration


Use [Add Database Hints to GaiaBuilder Environment Registry](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Add-database-hint-env.md) to configure default database hints in the GaiaBuilder Environment registry, which will be applied when using the [ImportMapserviceJSONTool](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Import-Mapservice-to-JSON) to generate a new configuration
