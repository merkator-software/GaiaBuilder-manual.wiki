The Import Mapservice Wizard provides a streamlined experience to save the active map to a JSON map document and configure the matching mapservice on ArcGIS Server and Portal for ArcGIS in a single flow. It combines steps that would otherwise require the separate Export Map To Json, Import Service Configuration and Add Database Options tools.

When [presets](Presets) are configured, the wizard lets you pick a preset to select the target environments in one go. When no presets are configured, the wizard defaults to all registered environments. The wizard also tries to automatically pick the right [database hint](Add-database-options-env) for the active map, based on the Database Hint options configured for the source environment.

To import an image service, use the [Import Imageservice Wizard](Import-Imageservice-Wizard). To import a hosted feature service, use the [Import Hosted Featureservice Wizard](Import-Hosted-Featureservice-Wizard). For advanced scenarios, or when importing a configuration for another service type, [Import Service Configuration](Import-Mapservice-to-JSON) still needs to be used.

# Usage
Make sure a Map is visible, this map will be exported. If you have multiple maps in your project, open the map you wish to export from the Catalog Pane.

Click Import Mapservice Wizard in the GaiaBuilder Map to JSON group on the GaiaBuilder tab of the ribbon. The arrow under the button opens the other wizards, such as the [Import Imageservice Wizard](Import-Imageservice-Wizard) and the [Import Hosted Featureservice Wizard](Import-Hosted-Featureservice-Wizard)

![images/AddInToolbar.png](images/AddInToolbar.png)

The wizard opens and walks through the following steps:

1. **Working Directory**: Choose or create the folder where all generated files will be saved. If this folder is part of a Git repository, GaiaBuilder will fetch and pull the latest changes automatically.

![images/service-wizard-1.png](images/service-wizard-1.png)

2. **Map Service**: Items are read directly from your active Portal. Filter and select the map service to use as the input. The selected service's name will be suggested as the default file name in the next step.

![images/service-wizard-2.png](images/service-wizard-2.png)

3. **Service Name & Files**: This name is used for every file GaiaBuilder generates and is pre-filled from the selected service, edit it if needed. The files to be generated (the \*.aprx.json main configuration file, the \*.server.json and the layer data JSON) are listed below it. The exported map document is added in the next step.

![images/service-wizard-3.png](images/service-wizard-3.png)

4. **Active Map Document Type**: Shows which active map will be exported and to which file. The document type (mapxjson or aprxjson) is decided automatically, based on whether a database connection string was found in the map's data sources, and can't be changed here.

![images/service-wizard-4.png](images/service-wizard-4.png)

5. **Target Environments**: Pick a Preset from the dropdown to select its environments (only presets with Map services checked in their [filter](Presets#filter) are listed), or leave it on the default to select every registered environment. Then pick the Source Environment the active portal corresponds to, and select one or more target environments to publish to. The ItemID behavior, Import layer config and Apply layer metadata defaults in use are shown above the dropdowns, manage these in [GaiaBuilder Settings](GaiaBuilder-Settings).

![images/service-wizard-5.png](images/service-wizard-5.png)

6. **Database Hints**: The active map's connection strings are compared against the source environment's [database hint options](Add-database-options-env) to find the matching key. That same key is then applied to every target environment.

![images/service-wizard-6.png](images/service-wizard-6.png)

7. **Import Summary**: Review the working directory, map service, output document, presets in use, source and target environments and database hint before running the import. The Python toolbox will use exactly these settings.

![images/service-wizard-7.png](images/service-wizard-7.png)

Once every step is completed, click Run Import

![images/service-wizard-8.png](images/service-wizard-8.png)

The GP Messages window shows the result of the import

![images/service-wizard-9.png](images/service-wizard-9.png)

When GIT Commit local is enabled in [GaiaBuilder Settings](GaiaBuilder-Settings), the GIT Commit window is presented after the import completes so you can commit the generated files. When GIT Push to remote is also enabled, the same window also lets you push the commit to the remote.
