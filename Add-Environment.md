This tools adds an environment configuration to the current logged in Portal

1. Select the ArcGIS Enterprise or ArcGIS Online Portal and Sign in to this Portal with Administative Privilege
2. Open the Geoprocessing Pane
3. Open the GaiaBuilder Content Publishing Toolbox]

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
