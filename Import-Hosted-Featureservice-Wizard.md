_Available from GaiaBuilder 3.16._

The Import Hosted Featureservice Wizard provides a streamlined experience to save the active map to a JSON map document and configure the matching hosted feature service on Portal for ArcGIS in a single flow. It works like the [Import Mapservice Wizard](Import-Mapservice-Wizard), but reads a hosted feature service from your active Portal and also stores its service properties.

When [presets](Presets) are configured, the wizard lets you pick a preset to select the target environments in one go. When no presets are configured, the wizard defaults to all registered environments. The wizard also tries to automatically pick the right [database hint](Add-database-options-env) for the active map, based on the Database Hint options configured for the source environment. When the repository has a [folder configuration](Folder-Configuration), the generated files are saved in the folder configured for Hosted Featureservices.

# Usage
Make sure a Map is visible, this map will be exported. If you have multiple maps in your project, open the map you wish to export from the Catalog Pane.

Click the arrow under Import Mapservice Wizard in the GaiaBuilder Map to JSON group on the GaiaBuilder tab of the ribbon, and choose Import Hosted Featureservice Wizard

![images/AddInToolbar.png](images/AddInToolbar.png)

The wizard opens and walks through the following steps:

1. **Working Directory**: Choose or create the folder where all generated files will be saved. Select the root of a Git repository, or a folder on the configured path (for example Hostedservices), to place the files in the folder from the repository's [folder configuration](Folder-Configuration). If this folder is part of a Git repository, GaiaBuilder will fetch and pull the latest changes automatically.

![images/hosted-service-wizard-1.png](images/hosted-service-wizard-1.png)

2. **Hosted Feature Service**: Items are read directly from your active Portal. Filter and select the hosted feature service to use as the input. The service URL, item type and owner of the selected item are shown below its name, which helps to tell apart services with the same name. The selected service's name will be suggested as the default file name in the next step.

![images/hosted-service-wizard-2.png](images/hosted-service-wizard-2.png)

3. **Service Name & Files**: This name is used for every file GaiaBuilder generates and is pre-filled from the URL of the selected service, edit it if needed. When the repository has a folder configuration, the wizard shows the folder configured for Hosted Featureservices and the resulting Output Folder. The files to be generated (the \*.aprx.json main configuration file, the \*.server.json, the \*.serviceproperties.json and the layer data JSON) are listed below it. The exported map document is added in the next step.

![images/hosted-service-wizard-3.png](images/hosted-service-wizard-3.png)

4. **Active Map Document Type**: Shows which active map will be exported and to which file. The document type (mapxjson or aprxjson) is decided automatically, based on whether a database connection string was found in the map's data sources, and can't be changed here.

![images/hosted-service-wizard-4.png](images/hosted-service-wizard-4.png)

5. **Target Environments**: Pick a Preset from the dropdown to select its environments (only presets with Hosted services checked in their [filter](Presets#filter) are listed), or leave it on the default to select every registered environment. Then pick the Source Environment the active portal corresponds to, and select one or more target environments to publish to. The ItemID behavior, Import layer config and Apply layer metadata defaults in use are shown above the dropdowns, manage these in [GaiaBuilder Settings](GaiaBuilder-Settings).

![images/hosted-service-wizard-5.png](images/hosted-service-wizard-5.png)

6. **Database Hints**: The active map's connection strings are compared against the source environment's [database hint options](Add-database-options-env) to find the matching key. That same key is then applied to every target environment.

![images/hosted-service-wizard-6.png](images/hosted-service-wizard-6.png)

7. **Import Summary**: Review the working directory, hosted feature service and its number of extensions, output document, presets in use, source and target environments and database hint before running the import. The Python toolbox will use exactly these settings.

![images/hosted-service-wizard-7.png](images/hosted-service-wizard-7.png)

Once every step is completed, click Run Import. The GP Messages window shows the result of the import.

When GIT Commit local is enabled in [GaiaBuilder Settings](GaiaBuilder-Settings), the GIT Commit window is presented after the import completes so you can commit the generated files. When GIT Push to remote is also enabled, the same window also lets you push the commit to the remote.
