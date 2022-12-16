This tools adds database hints to the environment configurations to the current logged in Portal. Use this tool when your ArcGIS Enterprise is configured with multiple Enterprise Geodatabases, where the same users are used and GaiaBuilder Build Server Scripts need additional instructions on how the workspaceconnectionstrings must be restored

This tool can only be run after you've run  [Add Environment Tool](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Add-Environment) from GaiaBuilder Content Publishing Toolbox 

1. Select the ArcGIS Enterprise or ArcGIS Online Portal and Sign in to this Portal with Administative Privilege
2. Open the Geoprocessing Pane
3. Open the GaiaBuilder Map Publishing Toolbox

![images/PublishServertoolbox.png](images/PublishServertoolbox.png)

4. Open the Add Database Hint to the GaiaBuilder Environmentregistry
    - Select an existing environment from the dropdown
    - Enter (part of) the database name or connectionstring in the hint field (this text should be unique for each databaseconnectionstring registered to your ArcGIS Enterprise)
    - Repeat the above steps for all registred environments in the current Portal

![images/Add-databasehint-registry.png](images/Add-databasehint-registry.png)

5. Click Run to Add the hints to the configurations
6. Repeat step 4 and 5 for each (upstream) ArcGIS Enterprise Environment

The database hints will be added by default when using the [ImportMapserviceJSONTool](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Import-Mapservice-to-JSON) tool to generate a new Mapservice configuration JSON.