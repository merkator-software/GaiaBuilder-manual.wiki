# Components overview
* GaiaBuilder Content Add-In
* ArcGIS Pro 2.5 or later
* ArcGIS Enterprise Base Deployment

# Installation
## ArcGIS Pro
1. Download the GaiaBuilder Content Add-In for ArcGIS Pro
2. Doubleclick the GaiaBuilder.ProAddIn.Content.esriAddinX to install the Add-In

![images/InstallContentAddIn.png](images/InstallContentAddIn.png)

Click install Add-In to confirm
3. Open ArcGIS Pro

# Configuration
## ArcGIS Pro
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
7. When your Environments are separate installations on different servers,  go to step 1 and Sign in to your next Environment and repeat steps 1 - 6 there

## ArcGIS Enterprise or ArcGIS Online
1. Open a browser, navigate to the ArcGIS Enterprise or ArcGIS Online Portal and Sign in with the same Administrative account
2. Go to Content, you will find the GaiaBuilder Environmentregistry as a hosted table
3. Go to the Item Details and click the Data tab. The environment registered before can be found here. When necessary, the environment settings can be modified here. Make sure to enter valid JSON in the json field and do not alter any of the JSON keywords

![images/EnvironmentRegistry.png](images/EnvironmentRegistry.png)

4. Go to Groups in your Portal, a new GaiaBuilder Users group can be found there. Open the new group
5. The groups gives access to read the Environment registry and allows edits on the Item registry. Invite all users to this group which will use GaiaBuilder to deploy content to your ArcGIS Enterprise



